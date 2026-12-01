# gRPC

Use VLatte to mock a gRPC service for a Go test or run the mock from the CLI for clients in any language. Find your method's shape in the proto definition.

| RPC type | Proto declaration | Exchange |
|---|---|---|
| [Unary](/grpc/unary) | `rpc GetParcel(ParcelRef) returns (ParcelStatus);` | Send one request and receive one reply or a status. |
| [Server streaming](/grpc/server-streaming) | `rpc WatchParcel(ParcelRef) returns (stream ParcelStatus);` | Send one request and read updates in order. |
| [Client streaming](/grpc/client-streaming) | `rpc UploadScans(stream Scan) returns (Receipt);` | Send a batch, finish sending, then read one receipt. |
| [Bidirectional streaming](/grpc/bidirectional-streaming) | `rpc Dispatch(stream DispatchMessage) returns (stream DispatchMessage);` | Send commands and read replies on the open stream. |

Go tests can import the generated service package for its descriptors and use `mockgrpc.Setup().InMemory()`. The standalone CLI needs a [descriptor set](/grpc/descriptors) and the [mock-file paths](/grpc/mock-files).

## Run the parcel mocks from the CLI

From the repository root, use `protoc` to build a descriptor set from the parcel proto. Start VLatte with that descriptor and the four sample fixtures. Keep `route.json` beside `serverstream.mock.yaml` if you copy the fixtures.

```sh
mkdir -p .local/grpc-examples
protoc -I examples/grpc-rpc-types/pb --include_imports \
  --descriptor_set_out=.local/grpc-examples/parcels.binpb parcels.proto
vlatte --addr=127.0.0.1:0 --admin-addr=127.0.0.1:0 \
  --workdir=.local/grpc-examples --grpc-addr=127.0.0.1:50051 \
  --grpc-descriptors=.local/grpc-examples/parcels.binpb \
  --grpc-mock-files='examples/grpc-rpc-types/testdata/*.mock.yaml'
```

With the server running, use the `grpcurl` example on your RPC's page. Stop VLatte with Ctrl-C when finished.

## Configure a mock {#in-this-section}

- [Methods](/grpc/methods) explains how short and full method names resolve.
- [Request matching](/grpc/matching) covers request messages, fields and metadata.
- [Replies](/grpc/replies) covers status codes and details, headers and trailers, and other reply strategies.
- [Streaming overview](/grpc/streaming) compares the three stream types. [Cuts](/grpc/cuts) simulates a transport failure midstream.
- [Descriptors and reflection](/grpc/descriptors) shows how to serve a proto service from a descriptor set and discover it with grpcurl.
- [TLS](/grpc/tls), [Proxying](/grpc/proxying), and [Recording](/recording/grpc) cover connections and upstream services.
- [Troubleshooting](/grpc/troubleshooting) explains no-match codes and debug trailers.

## Control a mock {#mock-features}

Use [scenarios](/scenarios/) to vary replies as a workflow progresses, [templates](/templating/#in-grpc) to derive replies from requests, and [completion events](/webhooks/#in-grpc) to send webhooks. The [mock lifecycle](/more/mock-lifecycle) covers priority, limits, and selecting a mock by ID.

## Inspect calls {#the-server}

Enable the [journal](/more/journal#in-grpc) to inspect calls, then [verify](/verify/) their count or contents. Use the [admin API](/admin-api/) to update mocks while the server runs.

## Runnable examples

The [parcel tracking example](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-rpc-types) compares unary, server-streaming, client-streaming and bidirectional calls. Each exchange runs with both Go and YAML mocks. Its README also shows how to call the files with `grpcurl`.

| Example | What you can try |
|---|---|
| [Greeter](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-greeter) | Start a Go mock server and call it with the generated client. |
| [Proxying](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-proxying) | Answer locally or forward a call and its metadata to an upstream. |
| [Recording and replay](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-recording) | Record a live exchange, then serve it after the upstream shuts down. |
| [TLS and mutual TLS](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-tls) | Test server trust and required client certificates. |
| [Scenarios](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-scenarios) | Advance and reset the state of individual parcels. |
| [Reply strategies](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-replies) | Return a sequence, repeat seeded choices, or echo a bidi stream. |
| [Faults](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-faults) | Cancel a delayed stream or cut its connection after one update. |
| [Verification](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-verification) | Count matched and unmatched calls in the journal. |
| [Admin API](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-admin) | Load and toggle a mock over HTTP while the gRPC client is running. |
| [Extensions](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-extensions) | Match a parsed request, render a reply, and observe completion. |
