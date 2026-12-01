# Testing an LLM streaming client

Serve a mocked chat completion with VLatte and watch the response arrive in chunks. Then run a Go client that assembles `Hello, world` and distinguishes a dropped stream from HTTP 429.

## The same mock in a file

Use the [VLatte CLI](/getting-started/installation) and curl from an empty working directory. Save this fixture as `chat.mock.yaml`.

```yaml
request:
  method: POST
  path: /v1/chat/completions
  header:
    authorization: "Bearer sk-test"
  body: [jsonpath, $.stream, [equal, true]]
response:
  status: 200
  event_stream:
    event_delay: 20ms
    events:
      - data:
          object: chat.completion.chunk
          choices:
            - index: 0
              delta:
                content: "Hel"
      - data:
          object: chat.completion.chunk
          choices:
            - index: 0
              delta:
                content: "lo, "
      - data:
          object: chat.completion.chunk
          choices:
            - index: 0
              delta:
                content: "world"
      - data: "[DONE]"
```

Start VLatte.

```sh
vlatte --addr=127.0.0.1:8080 --mock-files=chat.mock.yaml
```

In a second terminal, use `curl -N` to see each event as it arrives.

```sh
curl -sS -N http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -H 'Accept: text/event-stream' \
  -H 'Authorization: Bearer sk-test' \
  -d '{"model":"gpt-test","stream":true,"messages":[{"role":"user","content":"Say hello"}]}'
```

The three JSON chunks arrive in this order, followed by the terminator.

```text
data: {"choices":[{"delta":{"content":"Hel"},"index":0}],"object":"chat.completion.chunk"}

data: {"choices":[{"delta":{"content":"lo, "},"index":0}],"object":"chat.completion.chunk"}

data: {"choices":[{"delta":{"content":"world"},"index":0}],"object":"chat.completion.chunk"}

data: [DONE]
```

## The client
`complete` asks for a completion with `"stream": true`, in the shape of OpenAI's chat completions API, and reads the answer from the `data` of each event until `[DONE]`:

```go
package stream_test

import (
	"bufio"
	"bytes"
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"
	"strings"
	"testing"
	"time"

	"github.com/caffeine-projects/vlatte"
	"github.com/caffeine-projects/vlatte/fault"
	"github.com/caffeine-projects/vlatte/match"
	"github.com/caffeine-projects/vlatte/mockhttp"
)

// complete asks for a chat completion, streamed, and returns the answer once the stream sends [DONE].
func complete(ctx context.Context, client *http.Client, url, prompt string) (string, error) {
	body, err := json.Marshal(map[string]any{
		"model":    "gpt-test",
		"stream":   true,
		"messages": []map[string]string{{"role": "user", "content": prompt}},
	})
	if err != nil {
		return "", err
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, url+"/v1/chat/completions", bytes.NewReader(body))
	if err != nil {
		return "", err
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Accept", "text/event-stream")
	req.Header.Set("Authorization", "Bearer sk-test")

	res, err := client.Do(req)
	if err != nil {
		return "", err
	}
	defer res.Body.Close()

	if res.StatusCode != http.StatusOK {
		return "", fmt.Errorf("status %d", res.StatusCode)
	}

	var answer strings.Builder
	lines := bufio.NewScanner(res.Body)
	for lines.Scan() {
		data, ok := strings.CutPrefix(lines.Text(), "data: ")
		if !ok {
			continue // a blank line between events, or another field
		}
		if data == "[DONE]" {
			return answer.String(), nil
		}

		var chunk struct {
			Choices []struct {
				Delta struct {
					Content string `json:"content"`
				} `json:"delta"`
			} `json:"choices"`
		}
		if err := json.Unmarshal([]byte(data), &chunk); err != nil {
			return "", err
		}
		for _, c := range chunk.Choices {
			answer.WriteString(c.Delta.Content)
		}
	}
	if err := lines.Err(); err != nil {
		return "", err
	}

	return "", errors.New("the stream ended before [DONE]")
}
```

## A streamed answer

The Go mock sends the same chunks as the fixture. From a Go module with VLatte installed, put the Go snippets in one `stream_test.go` and run `go test -v`. The success test expects the parser to assemble `Hello, world`.

```go
// chunk is an event of a streamed chat completion, with a piece of the answer.
func chunk(content string) *mockhttp.Event {
	return mockhttp.NewEvent().DataJSON(map[string]any{
		"object":  "chat.completion.chunk",
		"choices": []any{map[string]any{"index": 0, "delta": map[string]any{"content": content}}},
	})
}

func TestPutsTheAnswerTogether(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Silent())
	m.MustStart()
	t.Cleanup(m.Close)

	scoped := m.MustMock(mockhttp.Postf("/v1/chat/completions").
		Header("Authorization", match.Equal("Bearer sk-test")).
		Body(match.JSONPath("$.stream", match.Equal(true))).
		Reply(mockhttp.OK().EventStream(mockhttp.NewEventStream(
			chunk("Hel"), chunk("lo, "), chunk("world"),
			mockhttp.NewEvent().Data("[DONE]"),
		).EventDelay(vlatte.Latency(20 * time.Millisecond)))))

	answer, err := complete(t.Context(), http.DefaultClient, m.URL(), "Say hello")
	if err != nil {
		t.Fatal(err)
	}
	if answer != "Hello, world" {
		t.Fatalf("answer = %q", answer)
	}

	scoped.AssertCalled(t)
}
```

A request with `"stream": false` doesn't match this mock. To test a client that asks for both, add a mock that matches `false` and answers the whole completion as JSON.

## A stream that drops

A connection can drop mid-answer. `fault.LimitData(92)` sends the first complete event, then closes the connection before the second event. The test expects `io.ErrUnexpectedEOF`. If the HTTP body ends cleanly without `[DONE]`, the read loop returns `the stream ended before [DONE]`.

```go
func TestFailsWhenTheStreamDrops(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Silent())
	m.MustStart()
	t.Cleanup(m.Close)

	m.MustMock(mockhttp.Postf("/v1/chat/completions").
		Pipe(fault.LimitData(92)).
		Reply(mockhttp.OK().EventStream(mockhttp.NewEventStream(
			chunk("Hel"), chunk("lo, "), chunk("world"),
			mockhttp.NewEvent().Data("[DONE]"),
		))))

	answer, err := complete(t.Context(), http.DefaultClient, m.URL(), "Say hello")
	if !errors.Is(err, io.ErrUnexpectedEOF) {
		t.Fatalf("err = %v, answer = %q", err, answer)
	}
}
```

## A rate limit

When the server returns `429` before the stream begins, the test expects `status 429` from the HTTP status check.

```go
func TestFailsOnARateLimit(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Silent())
	m.MustStart()
	t.Cleanup(m.Close)

	m.MustMock(mockhttp.Postf("/v1/chat/completions").
		Reply(mockhttp.Status(http.StatusTooManyRequests).
			Header("Retry-After", "1").
			JSON(map[string]any{"error": map[string]any{"type": "rate_limit_error", "message": "slow down"}})))

	_, err := complete(t.Context(), http.DefaultClient, m.URL(), "Say hello")
	if err == nil || err.Error() != "status 429" {
		t.Fatalf("err = %v", err)
	}
}
```

## Named events

Anthropic's Messages API names each event after the type of its data, and sends pings between them. A client of it dispatches on the name: it builds the text from `content_block_delta` events, skips `ping`, and stops at `message_stop`. `event` names each event:

```yaml
request:
  method: POST
  path: /v1/messages
  header:
    x-api-key: test-key
    anthropic-version: "2023-06-01"
  body: [jsonpath, $.stream, [equal, true]]
response:
  status: 200
  event_stream:
    events:
      - event: message_start
        data:
          type: message_start
          message:
            id: msg_1
            role: assistant
            content: []
      - event: content_block_start
        data:
          type: content_block_start
          index: 0
          content_block:
            type: text
            text: ""
      - event: ping
        data:
          type: ping
      - event: content_block_delta
        data:
          type: content_block_delta
          index: 0
          delta:
            type: text_delta
            text: Hello
      - event: content_block_delta
        data:
          type: content_block_delta
          index: 0
          delta:
            type: text_delta
            text: ", world"
      - event: content_block_stop
        data:
          type: content_block_stop
          index: 0
      - event: message_delta
        data:
          type: message_delta
          delta:
            stop_reason: end_turn
      - event: message_stop
        data:
          type: message_stop
```

A client that splits events at blank lines, and reads both `event:` and `data:` lines, gets `Hello, world` from it.
