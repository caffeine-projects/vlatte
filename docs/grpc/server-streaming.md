# Server streaming

```proto
rpc WatchParcel(ParcelRef) returns (stream ParcelStatus);
```

Client → server: one request for parcel `P1`. Server → client: `accepted`, `in_transit`, and `delivered` in order, then EOF. Parcel `P2` sends `accepted` before ending with `UNAVAILABLE` and trailer `x-resume: 1`.

## Mock file

Save this fixture as `testdata/serverstream.mock.yaml`. The first mock reads the ordered replies from `route.json`. Put this file beside `serverstream.mock.yaml`. The `P0` case ends successfully with an empty stream.

```yaml
request:
  method: /parcel.v1.Tracking/WatchParcel
  message:
    id: P1
response:
  body_file: route.json
---
request:
  method: /parcel.v1.Tracking/WatchParcel
  message:
    id: P0
response:
  messages: []
---
request:
  method: /parcel.v1.Tracking/WatchParcel
  message:
    id: P2
response:
  messages:
    - state: accepted
  status:
    code: UNAVAILABLE
    message: feed offline
  trailer:
    x-resume: "1"
```

`route.json`

```json
[
  {"state": "accepted"},
  {"state": "in_transit"},
  {"state": "delivered"}
]
```

In a Go test, pass the file to `mockgrpc.Setup().InMemory().MockFiles("testdata/serverstream.mock.yaml")`. See [Descriptors and reflection](/grpc/descriptors) for serving your own service from the CLI.

## Go setup

In a test that imports the generated `pb` package, register the same mocks in Go.

```go
server := mockgrpc.MustNew(mockgrpc.Setup().Silent().InMemory())
t.Cleanup(server.Close)
server.MustStart()

server.MustMock(
    mockgrpc.Method(pb.Tracking_WatchParcel_FullMethodName).
        Message(&pb.ParcelRef{Id: "P1"}).
        Reply(mockgrpc.Messages(
            &pb.ParcelStatus{State: "accepted"},
            &pb.ParcelStatus{State: "in_transit"},
            &pb.ParcelStatus{State: "delivered"},
        )),
    mockgrpc.Method(pb.Tracking_WatchParcel_FullMethodName).
        Message(&pb.ParcelRef{Id: "P0"}).
        Reply(mockgrpc.Messages()),
    mockgrpc.Method(pb.Tracking_WatchParcel_FullMethodName).
        Message(&pb.ParcelRef{Id: "P2"}).
        Reply(mockgrpc.Message(&pb.ParcelStatus{State: "accepted"}).
            Status(codes.Unavailable, "feed offline").
            Trailer("x-resume", "1")),
)
```

## Client calls

The client calls `Recv` until it sees EOF or a status error. The read loop returns all the updates it already received along with that final result.

```go
client := pb.NewTrackingClient(server.MustDial())
stream, err := client.WatchParcel(t.Context(), &pb.ParcelRef{Id: "P1"})
require.NoError(t, err)
states, err := receiveStates(stream)
require.ErrorIs(t, err, io.EOF)
require.Equal(t, []string{"accepted", "in_transit", "delivered"}, states)

partial, err := client.WatchParcel(t.Context(), &pb.ParcelRef{Id: "P2"})
require.NoError(t, err)
states, err = receiveStates(partial)
require.Equal(t, []string{"accepted"}, states)
require.Equal(t, codes.Unavailable, status.Code(err))
require.Equal(t, []string{"1"}, partial.Trailer().Get("x-resume"))
```

```go
func receiveStates(stream pb.Tracking_WatchParcelClient) ([]string, error) {
    var states []string
    for {
        update, err := stream.Recv()
        if err != nil {
            return states, err
        }
        states = append(states, update.GetState())
    }
}
```

## Run the example

From the repository root, run the [file and Go mock tests](https://github.com/caffeine-projects/vlatte/blob/main/examples/grpc-rpc-types/serverstream_test.go).

```sh
go -C examples test -v ./grpc-rpc-types -run '^TestWatchParcel(File|Programmatic)Mocks$'
```

Start the [parcel CLI server](/grpc/#run-the-parcel-mocks-from-the-cli) to try the same exchange with `grpcurl`.

```sh
grpcurl -plaintext -d '{"id":"P1"}' 127.0.0.1:50051 parcel.v1.Tracking/WatchParcel
```

Repeat with `P2` to see `accepted` before the `UNAVAILABLE` status.

`MessageDelay` can wait before each reply. To simulate a transport failure in place of a final gRPC status, see [Cuts](/grpc/cuts).
