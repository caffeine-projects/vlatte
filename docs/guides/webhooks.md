# Testing webhooks

Submit payment `p-1` to a mocked payment API and expect HTTP 202. The payment API then calls the shop with `POST /payments/p-1/status` and the JSON body `{"status": "paid"}`. The shop accepts the callback with HTTP 204.

## In a mock file

Use the [VLatte CLI](/getting-started/installation) and curl. Create separate working directories so the two servers keep separate admin mocks and journals.

```sh
mkdir -p payments shop
```

Save this fixture as `payments/payment.mock.yaml`. The URL template reads the payment ID from the incoming request.

```yaml
request:
  method: POST
  path: /payments

response:
  status: 202

on_complete:
  - name: webhook
    parameters:
      method: POST
      url_template: 'http://127.0.0.1:9000/payments/{{ (fromJSON .Request.Body.String).id }}/status'
      header:
        content-type: application/json
      body: '{"status": "paid"}'
      delay: 100ms
```

Save this fixture as `shop/callback.mock.yaml`.

```yaml
request:
  method: POST
  path: /payments/p-1/status
  body: [jsonpath, $.status, [equal, paid]]
response:
  status: 204
```

From the parent directory, start the shop in one terminal and the payment API in another.

```sh
cd shop
vlatte --addr=127.0.0.1:9000 --admin-addr=127.0.0.1:9001 --mock-files=callback.mock.yaml
```

```sh
cd payments
vlatte --addr=127.0.0.1:8080 --admin-addr=127.0.0.1:8081 --mock-files=payment.mock.yaml
```

From a third terminal, submit the payment and verify one matching callback in the **shop** journal.

```sh
curl -sS -i -H 'Content-Type: application/json' \
  -d '{"id":"p-1"}' http://127.0.0.1:8080/payments

curl -sS -X QUERY -H 'Content-Type: application/json' \
  -d '{"method":"POST","path":"/payments/p-1/status","body":["jsonpath","$.status",["equal","paid"]],"count":1}' \
  http://127.0.0.1:9001/requests/verify
```

The payment returns 202. The verification response includes `"passed": true` and `"count": 1`. See [Admin API verification](/verify/admin-api) for more checks.

## When the callback fails

Stop the shop with Ctrl-C and repeat the payment request. The payment still returns 202. Find the latest payment in the **payments** journal, then use the returned ID to read its entry.

```sh
curl -sS 'http://127.0.0.1:8081/requests?limit=1'
curl -sS http://127.0.0.1:8081/requests/REQUEST_ID
```

The entry's `message` records the delivery failure, including the callback URL and the connection error. The server also logs a warning. Stop the payment server with Ctrl-C when finished.

## Two servers

In a Go module with VLatte and Testify installed, save this test as `payment_test.go` and run `go test -v -run '^TestPayingAnOrderCallsTheShopBack$'`. A second mock server stands in for the shop so the test can inspect the callback. In your application test the real shop can receive it.

```go
package payments_test

import (
	"io"
	"net/http"
	"strings"
	"testing"
	"time"

	"github.com/stretchr/testify/require"

	"github.com/caffeine-projects/vlatte/match"
	"github.com/caffeine-projects/vlatte/mockhttp"
	"github.com/caffeine-projects/vlatte/webhook"
)

func TestPayingAnOrderCallsTheShopBack(t *testing.T) {
	// shop stands for your service: it receives the payment API's callback.
	shop := mockhttp.MustNew(mockhttp.Setup().Silent())
	shop.MustStart()
	t.Cleanup(shop.Close)

	callback := shop.MustMock(mockhttp.Postf("/payments/*/status").
		Body(match.JSONPath("$.status", match.Equal("paid"))).
		Reply(mockhttp.NoContent()))

	// payments stands for the payment API.
	wh, err := webhook.New()
	require.NoError(t, err)

	payments := mockhttp.MustNew(mockhttp.Setup().Silent().OnCompleteListener("webhook", wh))
	payments.MustStart()
	t.Cleanup(payments.Close)
	payments.SetData(map[string]any{"shop": shop.URL()})

	payments.MustMock(mockhttp.Postf("/payments").
		OnCompleteEvent(webhook.Options().
			Method(http.MethodPost).
			URLTemplate(`{{ .Data.shop }}/payments/{{ (fromJSON .Request.Body.String).id }}/status`).
			Header("Content-Type", "application/json").
			Body(`{"status": "paid"}`).
			Delay(100 * time.Millisecond).
			Build("webhook")).
		Reply(mockhttp.Accepted()))

	res, err := http.Post(payments.URL("/payments"), "application/json", strings.NewReader(`{"id": "p-1"}`))
	require.NoError(t, err)
	io.Copy(io.Discard, res.Body)
	res.Body.Close()

	require.Equal(t, http.StatusAccepted, res.StatusCode)
	callback.AssertNumberOfCalls(t, 1)
}
```

## What makes it work

- **The listener.** A mock names the listener of its `on_complete` event, here `webhook`, so the server registers a `webhook.WebHook` under that name first. The `vlatte` command registers one as `webhook` for you.
- **Server data.** `SetData` gives templates `.Data`. The callback's address is only known once the shop server started, so it goes in data, and the webhook's `URLTemplate` reads it.
- **The request.** The URL template reads the payment's id from the request body: `fromJSON` parses it, so the webhook calls `/payments/p-1/status`.
- **No waiting.** The response ends once its webhooks are sent, delay included, so the test checks the callback right after it read the body. Read the body to its end first: a large or streamed body sends its headers before the webhooks are done.
