# Mock files and the CLI

Serve a YAML mock with the [VLatte CLI](/getting-started/installation) and request a user with curl. `/users/7` returns a user, and `/users/abc` produces a diagnostic that points to the failed matcher.

## Write the files

Start in an empty directory and run `mkdir -p testdata/vlatte/_mocks`. The CLI discovers files ending in `mock.yaml` or `mock.yml` there. The schema comment enables validation and completion in editors with YAML language server support.

Save the file below. `[regex, '^[0-9]+$']` is a [matcher expression](/matchers/#mock-file-syntax). The first item names the matcher and the remaining items are its arguments. Here, the argument is the pattern that the captured `id` must match.

```yaml
# yaml-language-server: $schema=https://vlatte.dev/schemas/http.schema.json
# testdata/vlatte/_mocks/get-user_mock.yaml
id: get-user
name: get a user
request:
  method: GET
  path_template: /users/{id}
  path_params:
    id: [regex, '^[0-9]+$']
response:
  status: 200
  header:
    content-type: application/json
  body: '{"id": {{ .Request.PathParams.id }}, "name": "user {{ .Request.PathParams.id }}"}'
  template:
    enabled: true
```

`path_template` captures `7` from `/users/7`. The response template reads it as `.Request.PathParams.id`.

## Serve them

From the working directory, start the CLI.

```sh
vlatte --addr=127.0.0.1:8080 --admin-addr=127.0.0.1:8081
```

From another terminal, send a matching request.

```sh
curl -i http://127.0.0.1:8080/users/7
```

You get HTTP `200 OK` and the body `{"id": 7, "name": "user 7"}`.

## Diagnose a near miss

```sh
curl -i http://127.0.0.1:8080/users/abc
```

The path shape matches, but `abc` fails the regex. With the default settings the server answers HTTP `418` and the response body includes this [near-miss diagnostic](/http/troubleshooting#near-misses).

```md
1. `get-user` (`get a user`): 2 of 3 parts matched; differs in `path_params id`
```

## Add a POST mock

Save this second file. The `jsonpath` matcher selects `$.name` and applies the nested `[present]` matcher to it.

```yaml
# yaml-language-server: $schema=https://vlatte.dev/schemas/http.schema.json
# testdata/vlatte/_mocks/create-user_mock.yaml
id: create-user
request:
  method: POST
  path: /users
  header:
    content-type: application/json
  body: [jsonpath, $.name, [present]]
response:
  status: 201
  header:
    content-type: application/json
  header_template:
    location: '/users/{{ randomInt 100 999 }}'
  body: '{"name": {{ (fromJSON .Request.Body.String).name | toJSON }}}'
  template:
    enabled: true
```

The response template reads the name using `fromJSON` and formats it as a JSON string using `toJSON`. Reload the mock files and try the new route.

```sh
curl --fail-with-body -X POST http://127.0.0.1:8081/mocks/reload
curl -i -H 'Content-Type: application/json' -d '{"name":"ann"}' http://127.0.0.1:8080/users
```

You get HTTP `201 Created`, a generated `Location` such as `/users/124`, and `{"name": "ann"}`.

## Change mocks while it runs

The admin API takes mocks in the same format, as JSON or YAML. The new route returns HTTP 204.

```sh
curl -X POST -H 'Content-Type: application/json' \
  -d '{"request": {"method": "GET", "path": "/health-check"}, "response": {"status": 204}}' \
  http://127.0.0.1:8081/mocks
curl -i http://127.0.0.1:8080/health-check
```

The command keeps the mocks it adds across restarts, in `testdata/vlatte/_admin`. `POST /mocks/save` writes them as mock files into `_mocks`, to commit with the others. After editing a file, `POST /mocks/reload` loads the files again, or restart the command.

Query the journal to count the requests to create users. If you sent the POST above once, the response reports `"count": 1`.

```sh
curl -X QUERY -H 'Content-Type: application/json' \
  -d '{"method":"POST","path":"/users","limit":0}' \
  http://127.0.0.1:8081/requests
```

## Use the same files in Go tests

A Go server loads the same folder relative to the test's package directory. Initialize a Go module in the working directory, [install the library](/getting-started/installation#the-library), and save this as `users_test.go` beside `testdata`.

```go
package users_test

import (
	"io"
	"net/http"
	"testing"

	"github.com/caffeine-projects/vlatte/mockhttp"
)

func TestWithMockFiles(t *testing.T) {
	m := mockhttp.MustNew()
	m.MustStart()
	t.Cleanup(m.Close)

	req, err := http.NewRequestWithContext(t.Context(), http.MethodGet, m.URL("/users/7"), nil)
	if err != nil {
		t.Fatal(err)
	}

	res, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	defer res.Body.Close()

	body, err := io.ReadAll(res.Body)
	if err != nil {
		t.Fatal(err)
	}
	if res.StatusCode != http.StatusOK || string(body) != `{"id": 7, "name": "user 7"}` {
		t.Fatalf("status = %d, body = %s", res.StatusCode, body)
	}
}
```

Run `go mod tidy`, then `go test -run '^TestWithMockFiles$' -count=1`. The test gets the same user from the file.

`Setup().MockFilePatterns(...)` loads other files, `m.MustMock(mockhttp.FromFile(path))` loads one, and `m.Reload()` loads them again.

## What you used

- [Mock files](/http/mock-files) and their [schemas](/reference/schemas).
- [Path templates](/http/matching#path-templates) and [templates](/templating/).
- The [CLI](/run/cli) and the [admin API](/admin-api/).
