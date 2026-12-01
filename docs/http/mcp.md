# Mock an MCP server

Use an HTTP mock to test an MCP client that lists and calls remote tools over Streamable HTTP. An endpoint mock handles the protocol and lists the tools. A tool mock matches the call and returns its result.

## Run a mocked tool

Save these two YAML documents together as `github.mock.yaml`. They register the endpoint at `/mcp/` and one tool named `issue_read`.

```yaml [github.mock.yaml]
id: github
mcp:
  endpoint: /mcp/
  server:
    name: github-mcp-server
    version: mock
---
id: github-issue-read
request:
  header:
    authorization:
      - hasprefix
      - "Bearer "
mcp:
  endpoint: /mcp/
  tool:
    name: issue_read
    description: Get issue details
    input_schema:
      type: object
      properties:
        method:
          type: string
          enum:
            - get
            - get_comments
            - get_sub_issues
            - get_parent
            - get_labels
          description: The read operation to perform on a single issue
        owner:
          type: string
          description: The owner of the repository
        repo:
          type: string
          description: The name of the repository
        issue_number:
          type: number
          description: The number of the issue
        page:
          type: number
          description: Page number for pagination (min 1)
        perPage:
          type: number
          description: "Results per page for pagination (min 1, max 100)"
      required:
        - method
        - owner
        - repo
        - issue_number
    arguments:
      method:
        - equal
        - get
      owner:
        - equal
        - octocat
      repo:
        - equal
        - hello-world
      issue_number:
        - equal
        - 42
mcp_result:
  json:
    number: 42
    title: Found a bug
    state: open
    user:
      login: octocat
    html_url: "https://github.com/octocat/hello-world/issues/42"
```

Start VLatte from the directory containing the file.

```sh
vlatte --addr=127.0.0.1:8080 --mock-files=github.mock.yaml
```

From another terminal, list the tools. Keep the trailing slash in the URL so the request reaches this endpoint.

```sh
curl -sS http://127.0.0.1:8080/mcp/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Authorization: Bearer test-token' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

The response has one entry in `result.tools`, named `issue_read`, with the declared input schema.

## Call the tool

```sh
curl -sS http://127.0.0.1:8080/mcp/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Authorization: Bearer test-token' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"issue_read","arguments":{"method":"get","owner":"octocat","repo":"hello-world","issue_number":42}}}'
```

The first item in `result.content` has type `text`. Its text holds the issue as JSON, with `number: 42` and `title: "Found a bug"`.

Send the same call for issue 43 to see how the mock responds when arguments miss.

```sh
curl -i -sS http://127.0.0.1:8080/mcp/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Authorization: Bearer test-token' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"issue_read","arguments":{"method":"get","owner":"octocat","repo":"hello-world","issue_number":43}}}'
```

The default response is HTTP 200 with JSON-RPC error `-32602`. The error's near-miss data shows which argument differed. See [MCP server mock keys](/http/mock-files#mcp-server-mocks) for matcher, reply and status options.

## Use a Go client

The equivalent Go builder uses `MCPServerInfo`, `MCPTool`, `MCPArgument` and `MCPJSON`. Here `issueReadSchema` is the schema in the fixture's `input_schema`, and `issue` is the value under `mcp_result.json`.

```go
m.MustMock(
	mockhttp.MCP("/mcp/").ID("github").MCPServerInfo("github-mcp-server", "mock"),
	mockhttp.MCP("/mcp/").ID("github-issue-read").MCPTool("issue_read", "Get issue details").
		MCPInputSchema(issueReadSchema).
		MCPArgument("method", match.Equal("get")).
		MCPArgument("owner", match.Equal("octocat")).
		MCPArgument("repo", match.Equal("hello-world")).
		MCPArgument("issue_number", match.Equal(42)).
		Header("Authorization", match.HasPrefix("Bearer ")).
		Reply(mockhttp.MCPJSON(issue)),
)
```

The Go MCP SDK handles the handshake when `client.Connect` opens a session using `mcp.StreamableClientTransport`. Set its endpoint to `m.URL("/mcp/")` and use an HTTP client that adds the bearer header. The full example registers `get_me` and `issue_read`, then lists and calls both tools through the SDK. From a repository checkout, run `cd examples` and `go test ./mcp-github`. [Go test and client setup](https://github.com/caffeine-projects/vlatte/blob/main/examples/mcp-github/github_test.go)

For progress notifications or reconnection, see [Mock MCP progress and reconnects](/guides/mcp-server). To connect an agent to VLatte's own admin tools, see [Control VLatte with MCP](/mcp/).
