# Docker

`ghcr.io/caffeine-projects/vlatte` is an image of the [CLI](/run/cli) for `linux/amd64` and `linux/arm64`, run by a non-root user (`65532`). Release images are signed: see [Verifying a release](/getting-started/release-binaries#verifying-a-release).

To try a mock, [create the hello fixture](/getting-started/quick-start#the-cli) and run the command below from the directory containing `testdata/`. In another terminal, `curl http://127.0.0.1:8080/hello` returns `hello world`.

Omitting the tag uses Docker's default `latest` tag, which stable releases update. For repeatable builds, pin a published release tag or image digest.

```sh
docker run --rm -p 127.0.0.1:8080:8080 -p 127.0.0.1:8081:8081 -v "$PWD/testdata/vlatte/_mocks:/vlatte/testdata/vlatte/_mocks:ro" ghcr.io/caffeine-projects/vlatte
```

The image sets `VLATTE_DOCKER_HOST`, so it listens on every interface, on fixed ports: mocks on `8080`, or `8443` with `--https`, the admin API on `8081`, and gRPC mocks on `50051`, with their admin API on `8082`. Its working directory is `/vlatte`, so the CLI's defaults apply below it: mock files in `/vlatte/testdata/vlatte/_mocks`, and a `.vlatterc` file in `/vlatte` or `/vlatte/testdata`. Arguments go to `vlatte`, and `VLATTE_*` variables set the same [settings](/run/configuration):

```sh
docker run --rm -p 8080:8080 -e VLATTE_LOG_LEVEL=debug ghcr.io/caffeine-projects/vlatte --proxy-all-target=https://api.example.com
docker run --rm ghcr.io/caffeine-projects/vlatte version
```

The CLI writes its journal and the mocks the admin API adds to `/vlatte/testdata/vlatte`, which the image's user owns. To keep them, or recordings, on the host, mount a `testdata` directory over `/vlatte/testdata` and run as its owner: `--user "$(id -u):$(id -g)" -v "$PWD/testdata:/vlatte/testdata"`. With a read-only root file system, give both of its writable paths a `tmpfs`:

```sh
docker run --rm --read-only --cap-drop ALL --security-opt no-new-privileges \
  --tmpfs /tmp --tmpfs /vlatte/testdata/vlatte:uid=65532,gid=65532 \
  -v "$PWD/testdata/vlatte/_mocks:/vlatte/testdata/vlatte/_mocks:ro" \
  -p 127.0.0.1:8080:8080 -p 127.0.0.1:8081:8081 ghcr.io/caffeine-projects/vlatte
```

Its `HEALTHCHECK` runs `vlatte health`, which asks the admin API's readiness probe, `GET /readyz` on `8081`, and exits with 0 when it answers 200. With the admin API off or on another address, it checks that the mock server accepts connections on `8080` or `8443` instead, so it needs no settings of its own. Kubernetes can probe `GET /livez` and `GET /readyz` with `httpGet` too.

## Building the image

The `Dockerfile` builds the image from a checkout, for the platforms of its distroless base. Docker builds the Go binary inside the image, so the host needs Docker and Git, but no Go installation:

```sh
git clone https://github.com/caffeine-projects/vlatte.git
cd vlatte
docker build --build-arg VERSION="$(git describe --tags --always --dirty)" -t vlatte:dev .
docker run --rm vlatte:dev version
```

Run the mock-file examples from your app's directory, using `vlatte:dev` to test your source build.
