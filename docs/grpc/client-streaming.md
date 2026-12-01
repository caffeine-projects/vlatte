# Client streaming

```proto
rpc UploadScans(stream Scan) returns (Receipt);
```

Client → server: a scan for `north`, then one for `south`, then the end of the send side. Server → client: one receipt with `accepted: 2`. Reversing the scans returns `INVALID_ARGUMENT`.

## Mock file

Save this fixture as `testdata/clientstream.mock.yaml`. VLatte matches after the client closes its send side. `request.messages` matches the complete ordered sequence. The priority 10 mock handles other sequences, including an empty stream. The response template counts the received messages.

```yaml
request:
  method: /parcel.v1.Tracking/UploadScans
  messages:
    - site: north
    - site: south
response:
  template: true
  message: '{"accepted":{{ len .Request.Message }}}'
---
priority: 10
request:
  method: /parcel.v1.Tracking/UploadScans
response:
  status:
    code: INVALID_ARGUMENT
    message: expected north then south
```

In a Go test, pass the file to `mockgrpc.Setup().InMemory().MockFiles("testdata/clientstream.mock.yaml")`. See [Descriptors and reflection](/grpc/descriptors) for serving your own service from the CLI.

## Go setup

In a test that imports the generated `pb` package, register the same mocks in Go.

```go
server := mockgrpc.MustNew(mockgrpc.Setup().Silent().InMemory())
t.Cleanup(server.Close)
server.MustStart()

server.MustMock(
    mockgrpc.Method(pb.Tracking_UploadScans_FullMethodName).
        Messages(&pb.Scan{Site: "north"}, &pb.Scan{Site: "south"}).
        Reply(mockgrpc.Template(`{"accepted":{{ len .Request.Message }}}`)),
    mockgrpc.Method(pb.Tracking_UploadScans_FullMethodName).
        Priority(10).
        Reply(mockgrpc.Status(codes.InvalidArgument, "expected north then south")),
)
```

## Client calls

Call `CloseAndRecv` when the batch is complete. It closes the sending side and reads the single reply or status.

```go
client := pb.NewTrackingClient(server.MustDial())
stream, err := client.UploadScans(t.Context())
require.NoError(t, err)
require.NoError(t, stream.Send(&pb.Scan{Site: "north"}))
require.NoError(t, stream.Send(&pb.Scan{Site: "south"}))
receipt, err := stream.CloseAndRecv()
require.NoError(t, err)
require.Equal(t, uint32(2), receipt.GetAccepted())

reversed, err := client.UploadScans(t.Context())
require.NoError(t, err)
require.NoError(t, reversed.Send(&pb.Scan{Site: "south"}))
require.NoError(t, reversed.Send(&pb.Scan{Site: "north"}))
_, err = reversed.CloseAndRecv()
require.Equal(t, codes.InvalidArgument, status.Code(err))
```

## Run the example

From the repository root, run the [file and Go mock tests](https://github.com/caffeine-projects/vlatte/blob/main/examples/grpc-rpc-types/clientstream_test.go).

```sh
go -C examples test -v ./grpc-rpc-types -run '^TestUploadScans(File|Programmatic)Mocks$'
```

Start the [parcel CLI server](/grpc/#run-the-parcel-mocks-from-the-cli) to try the same exchange with `grpcurl`.

```sh
printf '%s\n' '{"site":"north"}' '{"site":"south"}' |
  grpcurl -plaintext -d @ 127.0.0.1:50051 parcel.v1.Tracking/UploadScans
```

Reverse the two JSON objects to see `INVALID_ARGUMENT`. The pipe reaching EOF closes the sending side.

To match just the first scan instead, use `Field("$[0].site", matcher)`. `Echo()` answers with the last scan, interpreted as the method’s output type by field number.
