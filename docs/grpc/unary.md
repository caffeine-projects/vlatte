# Unary

```proto
rpc GetParcel(ParcelRef) returns (ParcelStatus);
```

Client → server: parcel `P1` with metadata `x-tenant: demo`. Server → client: one reply with state `in_transit`, header `x-depot: north`, and trailer `x-source: tracker`. Asking for `P404` with the same tenant returns `NOT_FOUND` with a `ResourceInfo` detail.

## Mock file

Save this fixture as `testdata/unary.mock.yaml`. The `header` and `fields` conditions in each mock both have to match. A scalar such as `P1` means equality. In a [matcher list](/matchers/#mock-file-syntax) the first item names the matcher and the remaining items are its arguments.

```yaml
request:
  method: /parcel.v1.Tracking/GetParcel
  header:
    x-tenant: demo
  fields:
    id: P1
response:
  message:
    state: in_transit
  header:
    x-depot: north
  trailer:
    x-source: tracker
---
request:
  method: /parcel.v1.Tracking/GetParcel
  header:
    x-tenant: demo
  fields:
    id: P404
response:
  status:
    code: NOT_FOUND
    message: parcel missing
    details:
      - "@type": type.googleapis.com/google.rpc.ResourceInfo
        resourceType: parcel
        resourceName: P404
```

In a Go test, pass the file to `mockgrpc.Setup().InMemory().MockFiles("testdata/unary.mock.yaml")`. See [Descriptors and reflection](/grpc/descriptors) for serving your own service from the CLI.

## Go setup

In a test that imports the generated `pb` package, register the same mocks in Go.

```go
server := mockgrpc.MustNew(mockgrpc.Setup().Silent().InMemory())
t.Cleanup(server.Close)
server.MustStart()

server.MustMock(
    mockgrpc.Method(pb.Tracking_GetParcel_FullMethodName).
        Header("x-tenant", match.Equal("demo")).
        Field("id", match.Equal("P1")).
        Reply(mockgrpc.Message(&pb.ParcelStatus{State: "in_transit"}).
            Header("x-depot", "north").
            Trailer("x-source", "tracker")),
    mockgrpc.Method(pb.Tracking_GetParcel_FullMethodName).
        Header("x-tenant", match.Equal("demo")).
        Field("id", match.Equal("P404")).
        Reply(mockgrpc.Status(codes.NotFound, "parcel missing").Details(
            &errdetails.ResourceInfo{ResourceType: "parcel", ResourceName: "P404"},
        )),
)
```

## Client calls

Attach the tenant to the outgoing context. The generated client can capture response headers and trailers through call options.

```go
client := pb.NewTrackingClient(server.MustDial())
ctx := metadata.AppendToOutgoingContext(t.Context(), "x-tenant", "demo")
var header, trailer metadata.MD
parcel, err := client.GetParcel(ctx, &pb.ParcelRef{Id: "P1"}, grpc.Header(&header), grpc.Trailer(&trailer))
require.NoError(t, err)
require.Equal(t, "in_transit", parcel.GetState())
require.Equal(t, []string{"north"}, header.Get("x-depot"))
require.Equal(t, []string{"tracker"}, trailer.Get("x-source"))

_, err = client.GetParcel(ctx, &pb.ParcelRef{Id: "P404"})
require.Equal(t, codes.NotFound, status.Code(err))
```

## Run the example

From the repository root, run the [file and Go mock tests](https://github.com/caffeine-projects/vlatte/blob/main/examples/grpc-rpc-types/unary_test.go).

```sh
go -C examples test -v ./grpc-rpc-types -run '^TestGetParcel(File|Programmatic)Mocks$'
```

Start the [parcel CLI server](/grpc/#run-the-parcel-mocks-from-the-cli) to try the same exchange with `grpcurl`.

```sh
grpcurl -plaintext -H 'x-tenant: demo' -d '{"id":"P1"}' \
  127.0.0.1:50051 parcel.v1.Tracking/GetParcel
```

Repeat with `P404` to see `NOT_FOUND`. Use `grpcurl -v` to print metadata.
