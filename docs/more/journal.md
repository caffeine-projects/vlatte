# Request journal

The journal records which requests arrived, their outcomes and the status sent to the client. Use it to check a call after exercising a mock.

## Check a call

The CLI enables the journal by default. Save this mock as `orders.mock.yaml` in the current directory.

```yaml
request:
  method: POST
  path: /orders
response:
  status: 201
```

Serve the file and give the admin API a fixed local address. The empty journal directory argument uses temporary storage.

```sh
vlatte --addr=127.0.0.1:8080 --admin-addr=127.0.0.1:8081 --journal-dir='' --mock-files=orders.mock.yaml
```

From another terminal, send one request and check the journal through the admin API.

```sh
curl -i -X POST http://127.0.0.1:8080/orders
curl -sS -X QUERY http://127.0.0.1:8081/requests/verify \
  -H 'Content-Type: application/json' \
  -d '{"method":"POST","path":"/orders","count":1,"within":"2s"}'
```

The mock returns HTTP 201. The verification returns `passed: true` and `count: 1`. See [admin API verification](/verify/admin-api) for credentials, marks and waits.

In a Go test, enable the journal with `Setup().Journal("")`. The empty directory argument uses temporary storage that `Close` removes. Call `VerifyRequests` before test cleanup.

```go
m := mockhttp.MustNew(mockhttp.Setup().Journal(""))
m.MustStart()
t.Cleanup(m.Close)

// The code under test sends its requests here.
// journal is github.com/caffeine-projects/vlatte/journal.

m.VerifyRequests().Method("POST").Path(match.Equal("/orders")).Times(t, 1)
m.VerifyRequests().Header("Authorization", match.HasPrefix("Bearer ")).AtLeast(t, 2)
m.VerifyRequests().Outcome(journal.OutcomeUnmatched).Never(t)

// The request part of a mock selects as a mock matches: query parameters, forms, files, the parsed body.
m.VerifyRequests().Matching(mockhttp.Request().Query("page", match.Equal("2"))).Times(t, 1)
```

## What an entry records

A mock served the request (`matched`), no mock matched (`unmatched`), a proxy served it (`proxied`), the reply failed (`failed`), or the client left first (`abandoned`). The recorded status is what the client received. A handler that writes no status defaults to 200. A failure before any status is sent uses `error_status_code`. Middleware or a handler decorator can set the status sent to the client.

An entry's `Message` tells what failed: the request, or else the on_complete events of a request a mock answered, one line each, such as a [webhook](/webhooks/) whose target answered `500`, so a test checks a webhook failed without reading the logs. A request is journaled as the server ends its answer, as hits count: a client gets a small answer only then, while it may read the start of a large one a moment before, so a check of a request sent in the background [waits](/verify/waiting).

Use `m.Journal().Find(ctx, journal.Query{Path: match.GlobMatch("/users/*"), Limit: 10})` to retrieve entries from Go. Results are newest first. Use `Limit` and `Before` to page through them. `After` starts after a mark. In the admin API, supply top-level method and path criteria to narrow the requests before applying a request pattern.

Patterns are the request part of a mock builder, such as `mockhttp.Request()`, which `Matching` takes: the server rebuilds each request from the journal and matches it, through its body parsers. A pattern has no `Times` or `Once`, which count served requests, nor scenario, which moves when its mock is picked, rather than match one, and no `ClientIP`: a rebuilt request has no `RemoteAddr`, nor TLS state for a `RequestMatches` predicate.

## Files

The journal stores one JSON record per line in `journal-NNNNNN.log` and writes `.idx` files alongside the logs. Text bodies are stored as text. Other bodies use `body_base64`. Use `DELETE /requests` or `Clear` to remove entries.

## Persistence

A named directory keeps the requests across restarts: a server that starts again finds the requests it served before, and a check without a mark counts them too, so tests use `Journal("")`, and admin API clients a mark or a reset first. One server at a time keeps a journal in a directory: another fails to start. An HTTP server's relative directory starts at `root_dir`, and `{workdir}` at its [work directory](/run/configuration#work-directory), as in `{workdir}/_journal`. Close closes the journal: verify the requests before it, as `t.Cleanup(m.Close)` leaves a test to.

## Limits

- The journal keeps the newest 10 000 requests (`journal.max_entries`, `0` for all), and 1 MiB of each body (`journal.max_body_size`, `0` for whole bodies).
- A body the journal cut, or that the server didn't read, has `body_truncated`: the server reads no body of a `GET` or `HEAD`, nor under `no_body_parsing`, nor past `MaxBodyParsingLimit`. A request pattern that reads the body, such as `Body`, `FormFile`, `RequestMatches`, which gets the whole request, or an MCP tool pattern (`MCPTool`, `MCPArgument`), fails on such a request, when the rest of the pattern matches it, rather than miss it: `Never` can't pass for a request the server got. An MCP endpoint pattern (`MCPServerInfo`) reads the body of a `POST` to its path only, to tell a tool call apart: such a `POST` with `body_truncated` fails the same way, even one the server answered as no tool call, and a request to another path stays a miss.
- The headers the server redacts in its logs (`RedactHeader`) are redacted in the journal. gRPC metadata is kept as it came.
- Requests the server answers before its mocks get them, such as CORS preflights, or that a middleware answers, aren't journaled: `Never` passes for them.
- A named directory gets a `.gitignore` of its files, so committing `testdata` leaves the journal out.

The settings `journal` (`--journal`, `VLATTE_JOURNAL`), `journal.dir`, `journal.max_entries` and `journal.max_body_size` configure it.

Through the [admin API](/admin-api/), `QUERY /requests` takes a query in the body, with the matchers of mock files, and answers the requests, newest first, their `count`, and `mark`, the number of the newest request of the journal. `"limit": 0` answers the count alone. [`QUERY /requests/verify`](/verify/admin-api) checks them, as a Go test does. `request` is the request part of a mock file:

```sh
curl -X QUERY -H 'Content-Type: application/json' \
  -d '{"method": "POST", "path": "/orders", "request": {"query": {"page": "2"}}, "limit": 0}' \
  http://127.0.0.1:8081/requests
# {"count": 1, "requests": [], "mark": 41}
```

| Key | Selects |
|---|---|
| `kind`, `outcome` | The protocol, such as `http`, and the outcome, exactly. |
| `mock_id`, `method`, `path`, `target`, `status`, `body` | By a matcher: text matches equal text, a number or a bool an equal value, and a list is a matcher, such as `["glob", "/users/*"]` or `["jsonpath", "$.id", ["equal", 7]]`. |
| `header` | Headers, or metadata, by name in any case, each by a matcher. |
| `since`, `until` | The time of the requests, in RFC 3339. |
| `request` | The request part of an HTTP or gRPC mock file. Send `path` on its own too, and `method` for HTTP: the index narrows the requests before `request` reads them. |
| `limit`, `before` | The page: 100 requests by default, 1000 at most, and the `next` of the page before. |
| `after` | The requests after a `mark`. |

## In gRPC

gRPC servers keep the same journal with `mockgrpc.Setup().Journal(dir)`, and [verify](/verify/selecting#grpc-calls) it the same way: a call's path is its full method, such as `/pkg.Service/Method`, its headers its metadata, its body its request message as JSON, which `match.Field` and `match.JSONPath` read, and its status its code, the one the client got, after every interceptor of `ServerOptions`. Its answer's `vlatte-request-id` header names its entry. A client or bidi stream's body is the JSON array of the messages its client sent. Patterns are gRPC mock builders, such as `mockgrpc.Method("Greetings").Field("message", match.Equal("hi"))`, and the admin API's `request` key takes the request part of a gRPC mock file.

For example, query the gRPC server's admin API for calls with a particular request field. Set `GRPC_ADMIN_URL` to the address the command prints for that admin API, or `m.AdminURL()` in Go:

```sh
curl -X QUERY -H 'Content-Type: application/json' \
  -d '{"path":"/helloworld.Greeter/SayHello","request":{"method":"helloworld.Greeter/SayHello","fields":{"name":"ann"}}}' \
  "$GRPC_ADMIN_URL/requests"
```

`request.method` is required and names the gRPC method, as in a mock file. The top-level `path` selects its full method through the journal's index. A gRPC call has no HTTP method: don't send a top-level `method` criterion.

- A call answered directly by an interceptor, or before interceptors run, is absent from the journal. A call to a method with no descriptor is recorded as unmatched.
- A unary reply can fail after the interceptors return, for example when it exceeds `grpc.MaxSendMsgSize`. The journal keeps the code the interceptors returned.

## Advanced gRPC setup

With the journal enabled, pass stream interceptors via `grpc.ChainStreamInterceptor`. Using `grpc.StreamInterceptor` in `ServerOptions` makes `New` return `mockgrpc.ErrStreamInterceptorSlot`. Either unary interceptor option works.

Register services with `RegisterService` or `pb.RegisterGreeterServer(m, ...)` to record the code the client receives. Registering directly with `GRPCServer()` records unary mock codes before all interceptors have finished. `Start` warns about this case.
