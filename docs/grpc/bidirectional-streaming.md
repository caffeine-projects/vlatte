# Bidirectional streaming

```proto
rpc Dispatch(stream DispatchMessage) returns (stream DispatchMessage);
```

Client → server: send `route`. Server → client: read `north` and `south` before closing the send side. Send `?` and read `unknown`. Close the send side and read `bye`, then EOF.

## Mock file

Save this fixture as `testdata/bidi.mock.yaml`. VLatte selects the mock when the call starts, based on method and metadata. The reply tries its `on` [matcher lists](/matchers/#mock-file-syntax) in order for each incoming message. `otherwise` handles a message with no matching rule, and `on_end` runs when the client finishes sending. A `stop` command ends the stream with `FAILED_PRECONDITION`.

```yaml
request:
  method: /parcel.v1.Tracking/Dispatch
bidi:
  on:
    - when:
        - field
        - text
        -
          - eq
          - route
      response:
        messages:
          - text: north
          - text: south
    - when:
        - field
        - text
        -
          - eq
          - stop
      response:
        status:
          code: FAILED_PRECONDITION
          message: dispatch closed
  otherwise:
    message:
      text: unknown
  on_end:
    message:
      text: bye
  trailer:
    x-dispatch: complete
```

In a Go test, pass the file to `mockgrpc.Setup().InMemory().MockFiles("testdata/bidi.mock.yaml")`. See [Descriptors and reflection](/grpc/descriptors) for serving your own service from the CLI.

## Go setup

In a test that imports the generated `pb` package, register the same mocks in Go.

```go
server := mockgrpc.MustNew(mockgrpc.Setup().Silent().InMemory())
t.Cleanup(server.Close)
server.MustStart()

server.MustMock(mockgrpc.Method(pb.Tracking_Dispatch_FullMethodName).Reply(mockgrpc.Bidi().
    On(match.Field("text", match.Equal("route")), mockgrpc.Messages(
        &pb.DispatchMessage{Text: "north"},
        &pb.DispatchMessage{Text: "south"},
    )).
    On(match.Field("text", match.Equal("stop")), mockgrpc.Status(codes.FailedPrecondition, "dispatch closed")).
    Otherwise(mockgrpc.Message(&pb.DispatchMessage{Text: "unknown"})).
    OnEnd(mockgrpc.Message(&pb.DispatchMessage{Text: "bye"})).
    Trailer("x-dispatch", "complete")))
```

## Client calls

Read the replies to each command while the sending side is still open. After `CloseSend`, keep reading to receive the final message and trailers.

```go
client := pb.NewTrackingClient(server.MustDial())
ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
defer cancel()

stream, err := client.Dispatch(ctx)
require.NoError(t, err)
require.NoError(t, stream.Send(&pb.DispatchMessage{Text: "route"}))
requireDispatchText(t, stream, "north")
requireDispatchText(t, stream, "south")

require.NoError(t, stream.Send(&pb.DispatchMessage{Text: "?"}))
requireDispatchText(t, stream, "unknown")

require.NoError(t, stream.CloseSend())
requireDispatchText(t, stream, "bye")
_, err = stream.Recv()
require.ErrorIs(t, err, io.EOF)
require.Equal(t, []string{"complete"}, stream.Trailer().Get("x-dispatch"))
```

```go
func requireDispatchText(t *testing.T, stream pb.Tracking_DispatchClient, want string) {
    t.Helper()

    reply, err := stream.Recv()
    require.NoError(t, err)
    require.Equal(t, want, reply.GetText())
}
```

## Run the example

From the repository root, run the [file and Go mock tests](https://github.com/caffeine-projects/vlatte/blob/main/examples/grpc-rpc-types/bidi_test.go).

```sh
go -C examples test -v ./grpc-rpc-types -run '^TestDispatch(File|Programmatic)Mocks$'
```

Start the [parcel CLI server](/grpc/#run-the-parcel-mocks-from-the-cli) to try the same exchange with `grpcurl`.

```sh
grpcurl -plaintext -d @ 127.0.0.1:50051 parcel.v1.Tracking/Dispatch
```

Enter `{"text":"route"}` and read `north` and `south`. Enter `{"text":"?"}` to receive `unknown`, then press Ctrl-D on an empty line to close the send side and read `bye`.

With [request parsers](/grpc/matching#parsed-requests), VLatte parses each message before choosing its rule. To echo each message as it arrives, use `Echo()` as the reply.
