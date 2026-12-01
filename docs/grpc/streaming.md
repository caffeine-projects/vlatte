# Streaming overview

Find the `stream` keyword in your method's proto declaration to choose an example.

## Server streaming

`rpc WatchParcel(ParcelRef) returns (stream ParcelStatus);`

The client sends one request and reads updates until EOF or an error. See [Server streaming](/grpc/server-streaming) for an ordered reply and a status after an update.

## Client streaming

`rpc UploadScans(stream Scan) returns (Receipt);`

The server matches the complete ordered batch when the client closes its sending side. See [Client streaming](/grpc/client-streaming) for a receipt and a rejected batch.

## Bidi streaming

`rpc Dispatch(stream DispatchMessage) returns (stream DispatchMessage);`

The client can send messages and receive replies while the stream is open. See [Bidirectional streaming](/grpc/bidirectional-streaming) for per-message rules and a final reply after `CloseSend`.

## Cutting a stream

For a connection that goes away after the replies already sent, use a `Func` reply that returns `vlatte.ErrAbort` or `vlatte.ErrReset`. See [Cuts](/grpc/cuts).
