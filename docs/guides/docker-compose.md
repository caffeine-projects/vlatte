# Docker Compose

Run VLatte beside your app in Docker Compose. A test can authorize a payment, override the mock to decline it, and restore the original reply with a reset.

## Prerequisites

You need Docker Compose, curl and OpenSSL. To run both services, start in an app directory with a Dockerfile. In this example the app reads its payments API base URL from `PAYMENTS_URL`. Use the environment setting your app actually reads.

The app connects to `http://payments:8080` using the `payments` service name on the Compose network. From the host, curl connects to the published port at `http://127.0.0.1:8080`. You can verify the mock on its own by starting only the `payments` service.

## The files

```
.
├── compose.yaml
├── mocks/
│   └── payments_mock.yaml
└── secrets/
    └── admin_token
```

```yaml
# mocks/payments_mock.yaml
# yaml-language-server: $schema=https://vlatte.dev/schemas/http.schema.json
id: create-payment
request:
  method: POST
  path: /payments
response:
  status: 201
  body:
    id: pay_1
    status: authorized
```

Create the directories and generate the admin token before starting the service.

```sh
mkdir -p mocks secrets
openssl rand -hex 32 > secrets/admin_token
```

## The compose file

```yaml
# compose.yaml
services:
  payments:
    image: ghcr.io/caffeine-projects/vlatte
    command: ["--admin-dir="]
    ports:
      - "127.0.0.1:8080:8080" # mocks
      - "127.0.0.1:8081:8081" # admin API
    volumes:
      - ./mocks:/vlatte/testdata/vlatte/_mocks:ro
    environment:
      VLATTE_ADMIN_AUTH_TOKEN_FILE: /run/secrets/admin_token
      VLATTE_OUTBOUND_DENY: 169.254.0.0/16
    secrets:
      - admin_token

  app:
    build: .
    environment:
      PAYMENTS_URL: http://payments:8080
    depends_on:
      payments:
        condition: service_healthy

secrets:
  admin_token:
    file: ./secrets/admin_token
```

Run `docker compose up --build --wait` to start your app and the mock, or `docker compose up --wait payments` to run the mock alone. Compose starts the app once the image's readiness check reports that the mocks are loaded. `--admin-dir=` keeps admin overrides in memory so a reset removes them.

Send a payment to the published port on the host.

```sh
curl -i -X POST http://127.0.0.1:8080/payments
```

Expect HTTP `201 Created` with a JSON body containing `"status":"authorized"`.

## Changing mocks from a test

Send an override to the admin port using the token you created. The override has priority `-1`, so it matches before the file mock, which has the default priority `0`.

```sh
TOKEN=$(cat secrets/admin_token)

curl --fail-with-body -X POST -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"id":"declined","priority":-1,"request":{"method":"POST","path":"/payments"},"response":{"status":402,"body":{"status":"declined"}}}' \
  http://127.0.0.1:8081/mocks

curl -i -X POST http://127.0.0.1:8080/payments
```

Expect HTTP `402 Payment Required` and `"status":"declined"`. Reset and repeat the request.

```sh
curl --fail-with-body -X POST -H "Authorization: Bearer $TOKEN" http://127.0.0.1:8081/reset
curl -i -X POST http://127.0.0.1:8080/payments
```

The mock returns `201 Created` and `"status":"authorized"` again. `POST /reset` removes admin overrides, reloads the files, resets scenarios and clears the journal. Use [the request journal](/more/journal) to check what your app sent before resetting. Run `docker compose down` when finished.

The admin pages, such as `http://127.0.0.1:8081/`, ask for the token in the browser's sign-in prompt, as the password, with any username.

## Proxies in containers

The example's [outbound rule](/http/proxying#outbound-rules) blocks access to the link-local cloud metadata address. If your mocks need to forward to another Compose service, keep that service reachable. Docker can set `HTTP_PROXY` and `HTTPS_PROXY` in containers from `~/.docker/config.json`, and so send the hosts of the compose network, such as `http://app:8080`, to that proxy: add them to `NO_PROXY` in the `environment` of the service.

## What you used

- The image, its ports and its health check: [Docker](/run/docker).
- `admin.auth.token_file`, `POST /mocks`, `POST /reset`: [Admin API](/admin-api/).
- `outbound.deny`: [Outbound rules](/http/proxying#outbound-rules).
