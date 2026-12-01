# Mock MCP progress and reconnects {#mocking-a-remote-mcp-server}

The weather client in this walkthrough calls `get_weather` for Lisbon. It receives a progress notification with `looking up Lisbon`, followed by the tool result `Sunny, 24°C in Lisbon`. A second example drops a stream and resumes it using the last event ID.

Use these HTTP and SSE fixtures when the order and timing of protocol messages are part of what you want to test.

## How Streamable HTTP talks

An MCP client sends each JSON-RPC message as a `POST` to one endpoint, `/mcp` here. The server answers a request with JSON, or with an event stream that sends messages, such as progress, before the answer. It starts a session in its answer to `initialize`, with an `Mcp-Session-Id` header, which the client sends with every later request. The client also listens on a `GET` of the endpoint for what the server sends on its own, and ends the session with a `DELETE`.

## With MCP mocks

For JSON endpoint and tool replies, use the built-in [MCP mocks](/http/mcp). To test an agent that administers VLatte itself, see [Control VLatte with MCP](/mcp/).

## The mock files

Save the seven YAML fixtures below under `testdata/mcp/` in the Go test directory. Use a module with VLatte and the MCP Go SDK installed. Each POST fixture matches the JSON-RPC method with `jsonpath` so all messages use the same endpoint.

`initialize` answers with an event stream. Its one event is the result, a template that takes the request's `id` and agrees to the protocol version the client asked for:

```yaml
# testdata/mcp/initialize.yaml
id: mcp-initialize
request:
  method: POST
  path: /mcp
  header:
    accept: [contains, text/event-stream]
  body: [jsonpath, $.method, [equal, initialize]]
response:
  status: 200
  header:
    mcp-session-id: weather-1
  event_stream:
    events:
      - event: message
        data: >-
          {{ $r := fromJSON .Request.Body.String }}{"jsonrpc": "2.0", "id": {{ $r.id | toJSON }}, "result": {
          "protocolVersion": {{ $r.params.protocolVersion | toJSON }},
          "capabilities": {"tools": {"listChanged": true}},
          "serverInfo": {"name": "weather", "version": "1.0.0"}}}
  template:
    enabled: true
```

A notification has no answer but `202 Accepted`:

```yaml
# testdata/mcp/initialized.yaml
id: mcp-initialized
request:
  method: POST
  path: /mcp
  header:
    mcp-session-id: weather-1
  body: [jsonpath, $.method, [equal, notifications/initialized]]
response:
  status: 202
```

The Go SDK's client tries `server/discover` before `initialize`. A server built before stateless MCP doesn't know it, and answers with an error, which makes the client fall back to `initialize`:

```yaml
# testdata/mcp/discover.yaml
id: mcp-discover
request:
  method: POST
  path: /mcp
  body: [jsonpath, $.method, [equal, server/discover]]
response:
  status: 200
  header:
    content-type: application/json
  body: '{"jsonrpc": "2.0", "id": {{ (fromJSON .Request.Body.String).id | toJSON }}, "error": {"code": -32601, "message": "Method not found"}}'
  template:
    enabled: true
```

`tools/list` lists one tool, and `tools/call` streams its progress, then its result, on the answer to the call. Both match the session, and the call matches the tool's name too:

```yaml
# testdata/mcp/tools_list.yaml
id: mcp-tools-list
request:
  method: POST
  path: /mcp
  header:
    mcp-session-id: weather-1
  body: [jsonpath, $.method, [equal, tools/list]]
response:
  status: 200
  event_stream:
    events:
      - event: message
        data: >-
          {"jsonrpc": "2.0", "id": {{ (fromJSON .Request.Body.String).id | toJSON }}, "result": {"tools": [{
          "name": "get_weather", "description": "Current weather of a city",
          "inputSchema": {"type": "object", "properties": {"city": {"type": "string"}}, "required": ["city"]}}]}}
  template:
    enabled: true
```

```yaml
# testdata/mcp/tools_call.yaml
id: mcp-tools-call
request:
  method: POST
  path: /mcp
  header:
    mcp-session-id: weather-1
  body: [all, [[jsonpath, $.method, [equal, tools/call]], [jsonpath, $.params.name, [equal, get_weather]]]]
response:
  status: 200
  event_stream:
    events:
      - event: message
        data: >-
          {{ $r := fromJSON .Request.Body.String }}{"jsonrpc": "2.0", "method": "notifications/progress", "params": {
          "progressToken": {{ $r.params._meta.progressToken | toJSON }}, "progress": 1, "total": 2,
          "message": {{ printf "looking up %s" $r.params.arguments.city | toJSON }}}}
      - event: message
        data: >-
          {{ $r := fromJSON .Request.Body.String }}{"jsonrpc": "2.0", "id": {{ $r.id | toJSON }}, "result": {
          "content": [{"type": "text", "text": {{ printf "Sunny, 24°C in %s" $r.params.arguments.city | toJSON }}}]}}
  template:
    enabled: true
```

The `data` that holds a template is text, folded with `>-`: data written as a YAML object is sent as JSON, never as a template. See [Templated events](/sse/events#templated-events).

The `GET` the client listens on [keeps open](/sse/timing#keeping-open) for the session, with a heartbeat, and tells the client the tools changed. The `DELETE` ends the session:

```yaml
# testdata/mcp/listen.yaml
id: mcp-listen
request:
  method: GET
  path: /mcp
  header:
    mcp-session-id: weather-1
    last-event-id: [not, present]
response:
  status: 200
  event_stream:
    keep_open: true
    heartbeat: 15s
    events:
      - event: message
        data:
          jsonrpc: "2.0"
          method: notifications/tools/list_changed
```

```yaml
# testdata/mcp/delete.yaml
id: mcp-delete
request:
  method: DELETE
  path: /mcp
  header:
    mcp-session-id: weather-1
response:
  status: 204
```

## The test

Save this as `weather_test.go`. The [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk) sends the handshake. The progress token lets the SDK route the notification to the handler.

Run `go test -run TestCallsTheWeatherTool -v` and confirm that the progress message, tool result and single tool call all pass.

```go
package weather_test

import (
	"context"
	"path/filepath"
	"testing"
	"time"

	"github.com/modelcontextprotocol/go-sdk/mcp"

	"github.com/caffeine-projects/vlatte"
	"github.com/caffeine-projects/vlatte/mockhttp"
)

func TestCallsTheWeatherTool(t *testing.T) {
	files, err := filepath.Glob("testdata/mcp/*.yaml")
	if err != nil {
		t.Fatal(err)
	}

	builders := make([]vlatte.Builder[*mockhttp.Mock, *mockhttp.Server], len(files))
	for i, f := range files {
		builders[i] = mockhttp.FromFile(f)
	}

	m := mockhttp.MustNew(mockhttp.Setup().Silent())
	m.MustStart()
	t.Cleanup(m.Close)
	scoped := m.MustMock(builders...)

	ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
	defer cancel()

	progress := make(chan string, 1)
	client := mcp.NewClient(&mcp.Implementation{Name: "agent", Version: "v1"}, &mcp.ClientOptions{
		ProgressNotificationHandler: func(_ context.Context, req *mcp.ProgressNotificationClientRequest) {
			progress <- req.Params.Message
		},
	})

	session, err := client.Connect(ctx, &mcp.StreamableClientTransport{Endpoint: m.URL("/mcp")}, nil)
	if err != nil {
		t.Fatal(err)
	}

	tools, err := session.ListTools(ctx, nil)
	if err != nil {
		t.Fatal(err)
	}
	if len(tools.Tools) != 1 || tools.Tools[0].Name != "get_weather" {
		t.Fatalf("tools = %v, want get_weather", tools.Tools)
	}

	params := &mcp.CallToolParams{Name: "get_weather", Arguments: map[string]any{"city": "Lisbon"}}
	params.SetProgressToken("call-1")

	res, err := session.CallTool(ctx, params)
	if err != nil {
		t.Fatal(err)
	}
	if res.IsError || len(res.Content) != 1 {
		t.Fatalf("result = %+v, want one text item", res)
	}
	if content, ok := res.Content[0].(*mcp.TextContent); !ok || content.Text != "Sunny, 24°C in Lisbon" {
		t.Fatalf("content = %#v, want Sunny, 24°C in Lisbon", res.Content[0])
	}
	select {
	case msg := <-progress:
		if msg != "looking up Lisbon" {
			t.Fatalf("progress = %q", msg)
		}
	case <-ctx.Done():
		t.Fatal("context ended while waiting for progress")
	}

	if err := session.Close(); err != nil {
		t.Fatal(err)
	}
	m.Close() // waits for the requests it serves, so every call is counted

	if hits := scoped.Mock("mcp-tools-call").Hits(); hits != 1 {
		t.Fatalf("tools/call hits = %d", hits)
	}
}
```

A stream counts once it starts, but a mock that doesn't stream, such as `mcp-delete`, counts its request once it answered, which can be after the client read the answer: closing the server first waits for the requests it serves, so every count is final. The same files, served by the [CLI](/run/cli), mock the server for an agent or a client in any language.

## A call the server closes

A server may close the stream of a long call after sending an event ID. The client reconnects with a `GET` carrying that ID in `Last-Event-ID`. Use the call's JSON-RPC ID as the event ID so the resumed result can use the original call ID.

Add these two mocks after loading the weather fixtures and before connecting the client. Import `github.com/caffeine-projects/vlatte/match`.

```go
m.MustMock(
	mockhttp.Postf("/mcp").ID("forecast-call").
		Header("Mcp-Session-Id", match.Equal("weather-1")).
		Body(match.JSONPath("$.method", match.Equal("tools/call")), match.JSONPath("$.params.name", match.Equal("get_forecast"))).
		Reply(mockhttp.OK().EventStream(mockhttp.NewEventStream(
			mockhttp.NewEvent().ID(`{{ (fromJSON .Request.Body.String).id }}`).Data(""),
		).Retry(10*time.Millisecond).Template())),
	mockhttp.Getf("/mcp").ID("forecast-resume").
		Header("Mcp-Session-Id", match.Equal("weather-1")).
		Header(mockhttp.HeaderLastEventID, match.Present()).
		Reply(mockhttp.OK().EventStream(mockhttp.NewEventStream(
			mockhttp.NewEvent().Name("message").Data(`{"jsonrpc": "2.0", "id": {{ .Request.Header.Get "Last-Event-ID" }}, `+
				`"result": {"content": [{"type": "text", "text": "Rain tomorrow"}]}}`),
		).Template())),
)
```

The first stream ends after its event, and its `retry` tells the client to reconnect 10 ms later. `listen.yaml` doesn't match the reconnection, as it requires no `Last-Event-ID`. See [Reconnecting](/sse/reconnecting).

Call `get_forecast` on the session with `mcp.CallToolParams{Name: "get_forecast", Arguments: map[string]any{"city": "Porto"}}`. The resumed call returns `Rain tomorrow`. To exercise the repository's reconnection test, run `go test ./mockhttp/e2e -run TestSSE_MCPAClientResumesAToolCallTheServerClosed` from the repository root.
