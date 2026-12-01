# Stateful flows

Run two shoppers against one mock server. The first adds an item and pays. The second gets HTTP 409 at checkout and stays in `started`.

## The flow

| Current state | Request | Resulting state |
|---|---|---|
| `started` | `POST /cart/items` → 201 | `has-items` |
| `has-items` | `POST /checkout` → 200 | `paid` |
| `started` or `paid` | `POST /checkout` → 409 | Unchanged |

`GET /orders/1` returns the state for the caller's `X-Test-Id`. The two shoppers use different header values, so each gets its own instance of the `checkout` [scenario](/scenarios/). A key that renders empty uses the shared instance.

## The tests

From a Go module with VLatte installed, save this as `checkout_test.go` and run `go test -v -run '^TestCheckout$'`. The request helper uses each parallel subtest's name as its `X-Test-Id`. The parent test starts one server and registers the flow.

```go
package checkout_test

import (
	"io"
	"net/http"
	"strings"
	"testing"

	"github.com/caffeine-projects/vlatte/mockhttp"
)

func call(t *testing.T, m *mockhttp.Server, method, path string) (int, string) {
	t.Helper()

	req, err := http.NewRequestWithContext(t.Context(), method, m.URL(path), nil)
	if err != nil {
		t.Fatal(err)
	}
	req.Header.Set("X-Test-Id", t.Name())

	res, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	defer res.Body.Close()

	body, err := io.ReadAll(res.Body)
	if err != nil {
		t.Fatal(err)
	}

	return res.StatusCode, strings.TrimSpace(string(body))
}

func TestCheckout(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Silent())
	m.MustStart()
	t.Cleanup(m.Close)

	const key = `{{ .Request.Header.Get "X-Test-Id" }}`

	m.MustMock(
		mockhttp.Postf("/cart/items").
			StartScenario("checkout").ScenarioKey(key).ScenarioStateWillBe("has-items").
			Reply(mockhttp.Created()),
		mockhttp.Postf("/checkout").
			ScenarioIs("checkout").ScenarioKey(key).ScenarioStateIs("has-items").ScenarioStateWillBe("paid").
			Reply(mockhttp.OK().JSON(map[string]any{"order": 1})),
		mockhttp.Postf("/checkout").Priority(1).
			Reply(mockhttp.Status(http.StatusConflict).PlainText("the cart is empty")),
		mockhttp.Getf("/orders/1").
			Reply(mockhttp.OK().BodyTemplate(`{"status": "{{ .Scenarios.StateOf "checkout" (.Request.Header.Get "X-Test-Id") }}"}`)),
	)

	t.Run("pays a cart with items", func(t *testing.T) {
		t.Parallel()

		if status, _ := call(t, m, http.MethodPost, "/cart/items"); status != http.StatusCreated {
			t.Fatalf("add item = %d", status)
		}
		if status, _ := call(t, m, http.MethodPost, "/checkout"); status != http.StatusOK {
			t.Fatalf("checkout = %d", status)
		}
		if _, body := call(t, m, http.MethodGet, "/orders/1"); body != `{"status": "paid"}` {
			t.Errorf("order = %s", body)
		}
	})

	t.Run("refuses an empty cart", func(t *testing.T) {
		t.Parallel()

		if status, _ := call(t, m, http.MethodPost, "/checkout"); status != http.StatusConflict {
			t.Fatalf("checkout = %d", status)
		}
		if _, body := call(t, m, http.MethodGet, "/orders/1"); body != `{"status": "started"}` {
			t.Errorf("order = %s", body)
		}
	})
}
```

## Watching it move

The admin API's `/scenario-board` page shows where each scenario and each of its keys is, and moves them with a click. In Go, `m.Scenarios(ctx)` lists them, `m.SetScenario(ctx, "checkout", "has-items", matchscenario.Key("t1"))` moves one, and `m.ResetScenarios()` starts every one over.

## The same in mock files

The successful checkout maps to this fixture. A complete flow also needs the add-item, fallback and order status mocks above.

```yaml
id: checkout
scenario:
  name: checkout
  required_state: has-items
  new_state: paid
  key: '{{ .Request.Header.Get "X-Test-Id" }}'
request:
  method: POST
  path: /checkout
response:
  status: 200
  body:
    order: 1
```

## What you used

- `StartScenario`, `ScenarioIs`, `ScenarioStateIs`, `ScenarioStateWillBe`, `ScenarioKey`: [Scenarios](/scenarios/).
- `Priority`: [Mock lifecycle](/more/mock-lifecycle).
- `BodyTemplate`, `.Scenarios.StateOf`: [Templates](/templating/).
