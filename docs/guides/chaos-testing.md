# Chaos testing

A checkout app reads stock from an inventory API. After two temporary failures of a read-only stock request, a client configured for up to three attempts should return the stock result on the third attempt. Use Docker Compose and curl to simulate the failures and verify recovery. VLatte stands in for inventory. Your checkout app owns the retry policy.

## A server that recovers

In a new directory, save these two files. Create the `mocks` directory for the stock fixture. The optional `checkout` service shows where your own image belongs. Its Compose profile lets you run the inventory service by itself.

```yaml
# compose.yaml
services:
  inventory:
    image: ghcr.io/caffeine-projects/vlatte:v1.4.0
    ports:
      - "127.0.0.1:18080:8080"
    volumes:
      - ./mocks:/vlatte/testdata/vlatte/_mocks:ro

  checkout:
    profiles: [app]
    image: checkout:local
    environment:
      INVENTORY_URL: http://inventory:8080
    depends_on:
      inventory:
        condition: service_healthy
```

```yaml
# mocks/stock.mock.yaml
request:
  method: GET
  path: /stock/42
response_sequence:
  responses:
    - status: 200
      body: available
    - status: 503
      body: unavailable
    - status: 503
      body: unavailable
  after_ended:
    status: 200
    body: available
```

Start inventory. The image's readiness probe leaves the stock sequence untouched.

```sh
docker compose up -d --wait inventory
```

Run this command four times from the host.

```sh
curl -sS -w ' HTTP %{http_code}\n' http://127.0.0.1:18080/stock/42
```

```text
available HTTP 200
unavailable HTTP 503
unavailable HTTP 503
available HTTP 200
```

These four requests verify the dependency fixture. Exercise your checkout app separately to see whether it retries.

## Test your checkout client {#the-client}

With your checkout image available locally, replace `checkout:local` with its tag. Set `http://inventory:8080` using the configuration your app reads. `inventory` is the service name on the Compose network. The curl probes run on the host and use the published port `18080`.

Restart inventory from fresh sequence state and consume the healthy baseline once.

```sh
docker compose down
docker compose up -d --wait inventory
curl -sS -w ' HTTP %{http_code}\n' http://127.0.0.1:18080/stock/42
docker compose --profile app up -d checkout
```

Trigger one operation in your app that reads stock for item 42. Keep other clients and startup checks from consuming that path. Check the app result, then run `docker compose logs inventory`. After the baseline, expect three stock attempts with statuses 503, 503 and 200, and a successful stock read in your app.

## A slow server

Replace `mocks/stock.mock.yaml` with a two-second delay and a single successful [reply](/http/replies):

```yaml
request:
  method: GET
  path: /stock/42
delay: 2s
response:
  status: 200
  body: available
```

Recreate inventory so it loads the new file, then call it with a short deadline.

```sh
docker compose up -d --force-recreate --wait inventory
curl --max-time 0.3 http://127.0.0.1:18080/stock/42
```

Curl exits with code `28` because the request exceeded its deadline. With a five-second deadline you get `available HTTP 200`.

```sh
curl --max-time 5 -w ' HTTP %{http_code}\n' http://127.0.0.1:18080/stock/42
```

Remove the services when finished, including the optional checkout if you started it.

```sh
docker compose --profile app down
```

## A reset connection

To exercise recovery from a transport error, use [a connection reset](/http/faults#fault-pipes). A wire fault requires HTTP/1.x and can interrupt the connection before the client receives the status line. Pair a one-use reset mock with a lower-priority successful reply so the next attempt can recover. See [Mock lifecycle](/more/mock-lifecycle) for call limits and priority.

## The same in mock files

A `wire_pipes` latency fault delays writes of the response, including its headers. Use a body [pipe](/http/pipes) to delay only the body.

```yaml
request:
  method: GET
  path: /stock/42
response:
  status: 200
  body: available
wire_pipes:
  - type: latency
    delay: 500ms
```

## What you used

- [Response sequences](/http/replies#sequences) for a dependency that recovers.
- [Faults](/http/faults) and [pipes](/http/pipes) to exercise client timeouts and transport errors.
