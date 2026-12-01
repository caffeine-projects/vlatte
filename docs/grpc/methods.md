# Methods

`Method` takes a method by whole segments of its full method: `SayHello`, `Greeter/SayHello`, `greeter.Greeter/SayHello`, or the full method, such as `pb.Greeter_SayHello_FullMethodName`, where `pb` is the generated code of the Greeter service of [examples/grpc-greeter](https://github.com/caffeine-projects/vlatte/tree/main/examples/grpc-greeter). A mock fails to build, rather than wait for calls that never come, when its name names no method (`mockgrpc.ErrUnknownMethod`: a typo), or methods of different call types (`mockgrpc.ErrAmbiguousMethod`: name the service). A call of a method no descriptor describes answers `Unimplemented`.

```go
m.MustMock(mockgrpc.Method("SayHello").Reply(mockgrpc.Message(&pb.HelloReply{Message: "hi"})))
m.MustMock(mockgrpc.Method(pb.Greeter_SayHello_FullMethodName).Reply(mockgrpc.Message(&pb.HelloReply{Message: "hi"})))
```

## Call types

| Proto signature | Worked example |
|---|---|
| `rpc GetParcel(ParcelRef) returns (ParcelStatus);` | [Unary](/grpc/unary) |
| `rpc WatchParcel(ParcelRef) returns (stream ParcelStatus);` | [Server streaming](/grpc/server-streaming) |
| `rpc UploadScans(stream Scan) returns (Receipt);` | [Client streaming](/grpc/client-streaming) |
| `rpc Dispatch(stream DispatchMessage) returns (stream DispatchMessage);` | [Bidirectional streaming](/grpc/bidirectional-streaming) |

When a mock is built, VLatte checks that the reply is valid for the method. See [Replies](/grpc/replies) for message types and counts.
