# Testing a gRPC streaming client

Test a read loop against the parcel tracking service. A watch of `P1` returns all three updates. A watch of `P2` keeps the first update and reports `UNAVAILABLE`.

## The service

The generated `Tracking` client comes from the [parcel example](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-rpc-types). Its [WatchParcel mock](/grpc/server-streaming) sends replies for a single parcel ID.

```proto
rpc WatchParcel(ParcelRef) returns (stream ParcelStatus);
```

## The client

Call `Recv` until it returns an error. Return the states already collected alongside the final error so the caller can distinguish a completed stream from a failed one.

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

## A server per test

The file test starts an in-memory server with `mockgrpc.Setup().Silent().InMemory().MockFiles("testdata/serverstream.mock.yaml")`, then connects using `pb.NewTrackingClient(server.MustDial())`. The fixture reads the success replies from `testdata/route.json`. The programmatic test registers the same cases in Go.

From the repository's `examples/` module, run both tests.

```sh
go test -v ./grpc-rpc-types -run '^TestWatchParcel(File|Programmatic)Mocks$'
```

## Reading every event

The test sends `P1` and checks both the update list and the clean EOF.

```go
stream, err := client.WatchParcel(t.Context(), &pb.ParcelRef{Id: "P1"})
require.NoError(t, err)
states, err := receiveStates(stream)
require.ErrorIs(t, err, io.EOF)
require.Equal(t, []string{"accepted", "in_transit", "delivered"}, states)
```

## A stream that ends with an error

Use `P2` to check a stream that ends with a gRPC status. The test expects one update, `UNAVAILABLE` and the resume trailer. The error occurs during the read loop, after the first message.

```go
partial, err := client.WatchParcel(t.Context(), &pb.ParcelRef{Id: "P2"})
require.NoError(t, err)
states, err := receiveStates(partial)
require.Equal(t, []string{"accepted"}, states)
require.Equal(t, codes.Unavailable, status.Code(err))
require.Equal(t, []string{"1"}, partial.Trailer().Get("x-resume"))
```

## A server that dies midway

The [gRPC faults example](https://github.com/caffeine-projects/vlatte/blob/main/examples/grpc-faults/faults_test.go) opens a separate TCP connection for each cut. Its `Func` reply sends `accepted` and then returns `vlatte.ErrAbort` or `vlatte.ErrReset`. The client receives the update and then `UNAVAILABLE`, with the expected resume trailer absent because the transport closed. See [Cuts](/grpc/cuts).

```sh
go test -v ./grpc-faults -run '^TestProgrammaticMocks$'
```

## A bidi chat

For a client that sends and receives on the same open stream, see [Bidirectional streaming](/grpc/bidirectional-streaming). For uploads that send a batch and receive a single result, see [Client streaming](/grpc/client-streaming).

## What you used

[Server streaming](/grpc/server-streaming) shows the mock definitions, and [Replies](/grpc/replies) covers status codes and trailers.
