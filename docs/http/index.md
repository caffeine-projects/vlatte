# HTTP

Run VLatte as an HTTP server for any client, or embed `mockhttp` in a Go test.

## In this section

| What you want to do | Where to start |
|---|---|
| Match a request | Check methods, paths, headers, query parameters or bodies with [Request matching](/http/matching). Use [Forms and multipart](/http/forms-multipart) for uploads. |
| Return a reply | Set a status, headers or body in [Replies](/http/replies). Use [Pipes](/http/pipes) and [Faults](/http/faults) to change, slow or cut a reply. |
| Stream events | Send a `text/event-stream` response with [Server-sent events (SSE)](/sse/). |
| Mock a remote tool | Register an endpoint and a tool reply in [Mock an MCP server](/http/mcp). |
| Proxy or record a service | [Forward traffic](/http/proxying) to an upstream, or [record HTTP traffic](/recording/http) as mock files you can replay. |
| Generate mocks from an OpenAPI spec | [Generate HTTP mocks](/openapi/generate) from the operations in the spec. |
| Verify what the client sent | [Verify requests](/verify/) by method, path, headers or body. The [request journal](/more/journal) keeps the calls. |

Use [Mock files](/http/mock-files) to write YAML or JSON, or [Mocks](/http/mocks) to build and register them in Go. See [TLS](/http/tls) and [CORS](/http/cors) for listener behavior, and [Troubleshooting](/http/troubleshooting) for failures, near misses and debug headers.

## An HTTP mock in Go

```go
func TestHello(t *testing.T) {
	m := mockhttp.MustNew()
	m.MustStart()
	t.Cleanup(m.Close)

	scoped := m.MustMock(mockhttp.Getf("/hello").Reply(mockhttp.OK().PlainText("hello world")))

	res, err := http.Get(m.URL("/hello"))
	if err != nil {
		t.Fatal(err)
	}
	defer res.Body.Close()

	body, err := io.ReadAll(res.Body)
	if err != nil {
		t.Fatal(err)
	}
	if string(body) != "hello world" {
		t.Errorf("body = %q", body)
	}

	scoped.AssertCalled(t)
}
```

`mockhttp.New` does the same as `MustNew` but returns an error instead of panicking. Pass `mockhttp.Setup()` to either one to configure the server: its address, TLS, CORS, proxying or recording, for example.
