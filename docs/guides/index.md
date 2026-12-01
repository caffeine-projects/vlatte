# Guides

## Test a client

| Guide | What you need | What you see |
|---|---|---|
| [Testing a frontend client](/guides/testing-a-frontend-client) | Docker, Python, curl and a browser | The page renders `ann`, the journal confirms one request, and the UI shows a 503 after the mock changes. |
| [Testing a REST client](/guides/testing-a-rest-client) | Go | Tests check the returned user, a 404 and the JSON body sent by the client. |
| [Testing a gRPC streaming client](/guides/grpc-streaming-client) | Go | A client reads all updates on success and keeps the first update if the stream fails. |
| [Testing an LLM streaming client](/guides/llm-streaming) | VLatte CLI, curl and Go | Streamed chunks assemble into `Hello, world`, and the client distinguishes an interrupted stream from a 429. |
| [Mocking a remote MCP server](/guides/mcp-server) | Go, VLatte and the MCP Go SDK | A tool call reports progress before its result, and an interrupted stream resumes from an event ID. |

## Run and reuse mocks

| Guide | What you need | What you see |
|---|---|---|
| [Mock files and the CLI](/guides/mock-files-and-the-cli) | VLatte CLI and curl, with Go for the optional test | One request returns user 7 and another identifies the path parameter that failed to match. |
| [Docker Compose](/guides/docker-compose) | Docker Compose, curl and OpenSSL, plus a Dockerfile to run your own app | A mock payment changes from authorized to declined and back after an admin override and reset. |
| [Record and replay](/guides/record-and-replay) | Go and Python | A test passes with the same response after the upstream stops. |

## Exercise service behavior

| Guide | What you need | What you see |
|---|---|---|
| [Chaos testing](/guides/chaos-testing) | Docker Compose and curl | A stock endpoint fails twice, recovers, and then triggers a client deadline in a separate run. |
| [Stateful flows](/guides/stateful-flows) | Go | One shopper can check out while another shopper's empty cart gets a 409. |
| [Testing webhooks](/guides/webhooks) | VLatte CLI and curl, or Go | A payment is accepted and the shop journal confirms one callback. |
| [HTTPS and mTLS mocks](/guides/https-mtls) | VLatte CLI, mkcert and curl, with Go for the library example | The trusted client succeeds with its certificate and gets a handshake error without it. |
