# Pipes

Choose a pipe based on which bytes the client or upstream should receive.

| What to change | Go builder | Mock-file key for faults |
|---|---|---|
| The response body before it reaches the client | `Pipe` | `pipes` |
| The raw HTTP/1.x response, including the status line and headers | `WirePipe` | `wire_pipes` |
| The request body that a proxy reply forwards to its target | `UpstreamPipe` | `upstream_pipes` |

Custom pipes are written in Go. Mock-file keys take [built-in faults](/http/faults#in-mock-files).

## Response body

`Pipe` can transform the body, split writes, delay them or cut the reply. This pipe sends `HELLO` to the client.

```go
upper := vlatte.PipeFunc(func(_ context.Context, b []byte, next vlatte.Stage) (int, error) {
	if _, err := next.Write(bytes.ToUpper(b)); err != nil {
		return 0, err
	}

	return len(b), nil
})

m.MustMock(mockhttp.Getf("/hello").Pipe(upper).Reply(mockhttp.OK().PlainText("hello")))
```

A pipe can change the length, so the response omits `Content-Length`. An abort stops the reply after any bytes already sent. HTTP/1.x closes the connection, and HTTP/2 resets the stream. With `vlatte.ErrReset`, HTTP/1.x resets the connection too, which a client can observe as `ECONNRESET`. The mock still counts the call and runs its callbacks and events.

## Wire pipes

`WirePipe` runs after any body pipes and can cut or corrupt the status line, headers, body framing or body. Use an HTTP/1.x client. An HTTP/2 request receives VLatte's error response because a wire pipe needs control of the connection.

The reply carries `Connection: close`. HTTP/1.1 uses chunked framing, while HTTP/1.0 marks the end by closing the connection. An abort closes the connection without the rest of the reply. Use `vlatte.ErrReset` to reset it. Recordings omit replies from mocks with wire pipes.

## Upstream pipes

`UpstreamPipe` changes or delays the request body sent to a proxy target. The upstream receives a chunked body when the length can change. The client usually finishes uploading before proxying starts, so a delay here affects the target's reads. With `NoBodyParsing` or a body past `MaxBodyParsingLimit`, upstream reads can also pace the client upload once the connection buffers fill. When wire pipes also take over the connection, the upstream pipes pace that upload before the target gets the processed body.

If an upstream stage aborts, the call to the target ends and the client receives a cut reply.

## Switched protocols

A connection that switched protocols, such as a WebSocket, goes through the pipes too. The answer ends with its head, so its pipes end there, and a stage that cuts it leaves the client without a switch. Then what the target sends the client passes the mock's pipes again, in a flow of its own, then its wire pipes, which saw the `101` too. What the client sends the target passes its upstream pipes. A stage that aborts either way, even on a timer while nothing comes, cuts both sides, or resets them with `vlatte.ErrReset`.


## Stages

To extend a pipe, implement `vlatte.Pipe.Open`. It creates one stage per flow, so the stage can keep state for that reply. The stage receives writes, flushes and the end of the flow, including an empty response body. It can emit from its own goroutine. VLatte orders those writes with the reply's writes.

A stage can return an error matching `vlatte.ErrAbort` or call `Flow.Abort` to cancel the flow, for example when a timer expires while a proxy reply is waiting. VLatte's own error responses bypass the pipes. See the [Go API for pipes](https://pkg.go.dev/github.com/caffeine-projects/vlatte#Pipe).
