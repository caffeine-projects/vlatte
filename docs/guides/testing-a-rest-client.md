# Testing a REST client

Use Go to test a users API client against VLatte. Start with a GET that returns user 42 (`ann`), then check a 404 and verify the name your client sends in a POST.

In a new directory, run `go mod init example.com/users` and [install the library](/getting-started/installation#the-library).

## The client

Save this as `client.go`.

```go
package users

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
)

type User struct {
	ID   int    `json:"id"`
	Name string `json:"name"`
}

type Client struct {
	BaseURL string
	Token   string
}

func (c *Client) Get(ctx context.Context, id int) (*User, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, fmt.Sprintf("%s/users/%d", c.BaseURL, id), nil)
	if err != nil {
		return nil, err
	}
	req.Header.Set("Authorization", "Bearer "+c.Token)

	res, err := http.DefaultClient.Do(req)
	if err != nil {
		return nil, err
	}
	defer res.Body.Close()

	if res.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("users: get %d: %s", id, res.Status)
	}

	var u User
	if err := json.NewDecoder(res.Body).Decode(&u); err != nil {
		return nil, err
	}
	return &u, nil
}
```

## A server per test

Each test starts its own server, so tests can run in parallel without sharing mocks. `Journal("")` keeps a journal of the requests in a temporary directory, which `Close` removes, and `Silent()` keeps the test output clean.

## The happy path

The mock matches the path and the token, and answers JSON. Save this as `client_test.go`. `AssertCalled` fails the test when the client never called it, such as when it built a wrong URL.

```go
package users

import (
	"testing"

	"github.com/caffeine-projects/vlatte/match"
	"github.com/caffeine-projects/vlatte/mockhttp"
)

func TestGetUser(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Journal("").Silent())
	m.MustStart()
	t.Cleanup(m.Close)

	scoped := m.MustMock(mockhttp.Getf("/users/42").
		Header("Authorization", match.Equal("Bearer secret")).
		Reply(mockhttp.OK().JSON(map[string]any{"id": 42, "name": "ann"})))

	client := &Client{BaseURL: m.URL(), Token: "secret"}
	u, err := client.Get(t.Context(), 42)
	if err != nil {
		t.Fatal(err)
	}
	if u.ID != 42 || u.Name != "ann" {
		t.Errorf("user = %+v, want ID 42 and name ann", u)
	}

	scoped.AssertCalled(t)
}
```

Run `go mod tidy`, then `go test -run '^TestGetUser$' -count=1`. A passing test confirms the client decoded user 42 with the name `ann` and called the expected mock.

## An error answer

`Getf` takes a glob, so `/users/*` answers any user. Append this test to `client_test.go` and run `go test -run '^TestGetUserNotFound$' -count=1`. The test checks that the client returns `users: get 7: 404 Not Found`.

```go
func TestGetUserNotFound(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Journal("").Silent())
	m.MustStart()
	t.Cleanup(m.Close)

	scoped := m.MustMock(mockhttp.Getf("/users/*").Reply(mockhttp.NotFound()))

	client := &Client{BaseURL: m.URL(), Token: "secret"}
	_, err := client.Get(t.Context(), 7)
	if err == nil || err.Error() != "users: get 7: 404 Not Found" {
		t.Fatalf("err = %v, want users: get 7: 404 Not Found", err)
	}
	scoped.AssertCalled(t)
}
```

A request no mock matches gets `418` by default with a `VLatte-Error: no-match` header and a body that lists the closest mocks. See [Troubleshooting](/http/troubleshooting).

## What the client sent

Append this method to `client.go`. Add `"bytes"` to that file's imports.

```go
func (c *Client) Create(ctx context.Context, name string) error {
	body, err := json.Marshal(map[string]string{"name": name})
	if err != nil {
		return err
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, c.BaseURL+"/users", bytes.NewReader(body))
	if err != nil {
		return err
	}
	req.Header.Set("Authorization", "Bearer "+c.Token)
	req.Header.Set("Content-Type", "application/json")

	res, err := http.DefaultClient.Do(req)
	if err != nil {
		return err
	}
	defer res.Body.Close()

	if res.StatusCode != http.StatusCreated {
		return fmt.Errorf("users: create: %s", res.Status)
	}

	return nil
}
```

Append this test to `client_test.go` and add `"github.com/caffeine-projects/vlatte/journal"` to its imports.

The journal keeps every request, whatever answered it, and `VerifyRequests` checks them after the fact. `Times` checks how many requests a selection holds, here by their method, path and a field of their JSON body, and `Never` that no request went unmatched. A failure lists the requests that came closest, with the parts they missed.

```go
func TestCreateUserSendsTheName(t *testing.T) {
	m := mockhttp.MustNew(mockhttp.Setup().Journal("").Silent())
	m.MustStart()
	t.Cleanup(m.Close)

	m.MustMock(mockhttp.Postf("/users").Reply(mockhttp.Created()))

	client := &Client{BaseURL: m.URL(), Token: "secret"}
	if err := client.Create(t.Context(), "bob"); err != nil {
		t.Fatal(err)
	}

	m.VerifyRequests().
		Method("POST").
		Path(match.Equal("/users")).
		Body(match.JSONPath("$.name", match.Equal("bob"))).
		Times(t, 1)
	m.VerifyRequests().Outcome(journal.OutcomeUnmatched).Never(t)
}
```

Run `go test -count=1`. The create test passes when the journal contains exactly one `POST /users` with `"name":"bob"` in its JSON body.

## What you used

- `mockhttp.MustNew`, `Setup().Journal`, `Setup().Silent`: [HTTP](/http/), [Request journal](/more/journal).
- `VerifyRequests`, `Times`, `Never`: [Verifying requests](/verify/).
- `Getf`, `Postf`, `Header`: [Mocks](/http/mocks), [Request matching](/http/matching).
- `OK().JSON`, `NotFound`, `Created`: [Replies](/http/replies).
- `match.Equal`, `match.JSONPath`: [Matchers](/matchers/).
