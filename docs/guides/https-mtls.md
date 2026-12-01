# HTTPS and mTLS mocks

Use an mTLS listener to check both sides of a secure inventory request. A client that trusts the server and presents a valid client certificate gets `{"available": 7}`. A client that trusts the server but sends no certificate fails the TLS handshake.

## Certificates

Use [mkcert](https://github.com/FiloSottile/mkcert), the [VLatte CLI](/getting-started/installation), and curl. Start in a new working directory.

| File | Role |
|---|---|
| `ca.pem` | The client uses this CA to verify the server. With mTLS the server also trusts this CA when it verifies the client. |
| `localhost.pem` and `localhost-key.pem` | The server presents this certificate and keeps the private key. The certificate covers the host in the request URL. |
| `client.pem` and `client-key.pem` | The client presents its own certificate for mTLS and keeps the private key. |

```sh
mkdir -p testdata/vlatte/_mocks
mkcert -cert-file testdata/localhost.pem -key-file testdata/localhost-key.pem localhost 127.0.0.1
mkcert -client -cert-file testdata/client.pem -key-file testdata/client-key.pem client
cp "$(mkcert -CAROOT)/rootCA.pem" testdata/ca.pem
```

## The same mock from the CLI

Save the stock response in this file.

```yaml
# testdata/vlatte/_mocks/stock.mock.yaml
request:
  method: GET
  path: /stock/sku-1
response:
  status: 200
  header:
    content-type: application/json
  body: '{"available": 7}'
```

Run VLatte in one terminal from the working directory. Run the two curl checks in a second terminal. The first returns HTTP 200. The second fails before the server sees an HTTP request.

```sh
vlatte --https --addr=127.0.0.1:8443 \
  --tls-cert=testdata/localhost.pem --tls-key=testdata/localhost-key.pem --tls-ca=testdata/ca.pem

curl --cacert testdata/ca.pem --cert testdata/client.pem --key testdata/client-key.pem \
  https://127.0.0.1:8443/stock/sku-1
# {"available": 7}

curl --cacert testdata/ca.pem https://127.0.0.1:8443/stock/sku-1
# TLS handshake fails because the client did not present a certificate.
```

In [Docker](/run/docker), mount `testdata` and set `VLATTE_HTTPS=true`, `VLATTE_TLS_CERT`, `VLATTE_TLS_KEY` and `VLATTE_TLS_CA`: the image serves HTTPS on port `8443`.

## The client

From a Go module with VLatte and Testify installed, place the Go snippets in one `stock_test.go` beside the same `testdata/` directory. Run `go test -v -run '^TestStock_'` to check HTTPS and mTLS.

```go
package stock_test

import (
	"context"
	"crypto/tls"
	"crypto/x509"
	"encoding/json"
	"fmt"
	"net/http"
	"os"
	"testing"

	"github.com/stretchr/testify/require"

	"github.com/caffeine-projects/vlatte/mockhttp"
)

// Client calls the inventory API, which serves HTTPS only.
type Client struct {
	BaseURL string
	HTTP    *http.Client
}

func (c *Client) Stock(ctx context.Context, sku string) (int, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, c.BaseURL+"/stock/"+sku, nil)
	if err != nil {
		return 0, err
	}

	res, err := c.HTTP.Do(req)
	if err != nil {
		return 0, err
	}
	defer res.Body.Close()

	if res.StatusCode != http.StatusOK {
		return 0, fmt.Errorf("inventory: stock of %s: %s", sku, res.Status)
	}

	var body struct {
		Available int `json:"available"`
	}

	if err := json.NewDecoder(res.Body).Decode(&body); err != nil {
		return 0, err
	}

	return body.Available, nil
}
```

## The HTTP client

`clientTLS` makes an HTTP client that trusts the test CA, with the client certificate or without it. Each test creates its mock server where its TLS settings are used.

```go
// clientTLS trusts the test CA, and presents the client certificate when asked to.
func clientTLS(t *testing.T, withCert bool) *http.Client {
	t.Helper()

	ca, err := os.ReadFile("testdata/ca.pem")
	require.NoError(t, err)

	pool := x509.NewCertPool()
	require.True(t, pool.AppendCertsFromPEM(ca))

	conf := &tls.Config{RootCAs: pool}

	if withCert {
		cert, err := tls.LoadX509KeyPair("testdata/client.pem", "testdata/client-key.pem")
		require.NoError(t, err)

		conf.Certificates = []tls.Certificate{cert}
	}

	return &http.Client{Transport: &http.Transport{TLSClientConfig: conf}}
}
```

## Over HTTPS

`TLSCertKeyPair` serves the server certificate, which the client verifies against the CA:

```go
func TestStock_OverHTTPS(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Silent().
		TLSCertKeyPair("testdata/localhost.pem", "testdata/localhost-key.pem"))
	m.MustStartTLS()
	t.Cleanup(m.Close)
	m.MustMock(mockhttp.Getf("/stock/sku-1").Reply(mockhttp.OK().JSON(map[string]any{"available": 7})))

	client := &Client{BaseURL: m.URL(), HTTP: clientTLS(t, false)}

	n, err := client.Stock(t.Context(), "sku-1")

	require.NoError(t, err)
	require.Equal(t, 7, n)
}
```

## With mutual TLS

`TLSMutual` serves the same certificate, and asks the client for one the CA signed. The client with a certificate gets the stock; the one without is refused before any request is sent, so no mock sees it:

```go
func TestStock_WithMutualTLS(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Silent().
		TLSMutual("testdata/localhost.pem", "testdata/localhost-key.pem", "testdata/ca.pem"))
	m.MustStartTLS()
	t.Cleanup(m.Close)
	m.MustMock(mockhttp.Getf("/stock/sku-1").Reply(mockhttp.OK().JSON(map[string]any{"available": 7})))

	t.Run("a client with a certificate gets the stock", func(t *testing.T) {
		client := &Client{BaseURL: m.URL(), HTTP: clientTLS(t, true)}

		n, err := client.Stock(t.Context(), "sku-1")

		require.NoError(t, err)
		require.Equal(t, 7, n)
	})

	t.Run("a client without one is refused", func(t *testing.T) {
		client := &Client{BaseURL: m.URL(), HTTP: clientTLS(t, false)}

		_, err := client.Stock(t.Context(), "sku-1")

		require.ErrorContains(t, err, "certificate required")
	})
}
```

See the [TLS reference](/tls/) for the HTTPS and mTLS settings.
