# Quick start

To run a standalone server for any client, follow [the CLI example](#the-cli). To embed a mock in Go, choose either test below. Start in an empty directory with Go 1.27 or later:

```sh
go mod init example.com/vlatte-demo
go get github.com/caffeine-projects/vlatte@v1.4.1
```

For other ways to get VLatte, see [Installation](/getting-started/installation).

## HTTP

Save this as `hello_test.go`. The request goes to the mock server's own URL. The test checks the response and verifies that the mock handled the request.

```go
package demo_test

import (
	"io"
	"net/http"
	"testing"

	"github.com/caffeine-projects/vlatte/mockhttp"
)

func TestHello(t *testing.T) {
	m := mockhttp.MustNew()
	m.MustStart()
	t.Cleanup(m.Close)

	scoped := m.MustMock(mockhttp.Getf("/hello").Reply(mockhttp.OK().PlainText("hello world")))
	resp, err := http.Get(m.URL("/hello"))
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()

	body, err := io.ReadAll(resp.Body)
	if err != nil {
		t.Fatal(err)
	}
	if resp.StatusCode != http.StatusOK || string(body) != "hello world" {
		t.Fatalf("GET /hello returned %s, body %q", resp.Status, body)
	}
	scoped.AssertCalled(t)
}
```

```sh
go mod tidy
go test -v .
```

Look for `PASS: TestHello` in the output.

## gRPC

Save this as `health_test.go`. The standard gRPC health client calls a unary method on an in-memory server. The test checks that the client receives the status configured by the mock.

```go
package demo_test

import (
	"testing"

	"github.com/caffeine-projects/vlatte/mockgrpc"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
)

func TestHealth(t *testing.T) {
	m := mockgrpc.MustNew(mockgrpc.Setup().InMemory())
	m.MustStart()
	t.Cleanup(m.Close)

	m.MustMock(mockgrpc.Method(healthpb.Health_Check_FullMethodName).
		Reply(mockgrpc.Message(&healthpb.HealthCheckResponse{Status: healthpb.HealthCheckResponse_SERVING})))

	client := healthpb.NewHealthClient(m.MustDial())
	reply, err := client.Check(t.Context(), &healthpb.HealthCheckRequest{})
	if err != nil {
		t.Fatal(err)
	}
	if reply.GetStatus() != healthpb.HealthCheckResponse_SERVING {
		t.Fatalf("health check returned %v", reply.GetStatus())
	}
}
```

```sh
go mod tidy
go test -v .
```

Look for `PASS: TestHealth` in the output.

## The CLI

Use a CLI built from the version of VLatte documented here; see [Installation](/getting-started/installation). For a complete browser workflow without Go, follow [Testing a frontend client](/guides/testing-a-frontend-client).

From an empty directory, create the fixture directory:

```sh
mkdir -p testdata/vlatte/_mocks
```

Save this as `testdata/vlatte/_mocks/hello_mock.yaml`:

```yaml
# testdata/vlatte/_mocks/hello_mock.yaml
request:
  method: GET
  path: /hello
response:
  status: 200
  body: hello world
```

Serve it:

```sh
vlatte --addr=127.0.0.1:8080
```

Leave the server running, then call it from another terminal:

```sh
curl http://127.0.0.1:8080/hello
# hello world
```

Point your app's development or test API base URL at `http://127.0.0.1:8080`. Browser apps may also need [CORS](/http/cors); a device needs an [address it can reach](/guides/testing-a-frontend-client#connect-a-mobile-app).

## Next

- [Concepts](/getting-started/concepts): mocks, matchers, replies and servers.
- [HTTP](/http/) and [gRPC](/grpc/): everything each protocol does.
- [Guides](/guides/): longer walkthroughs.
