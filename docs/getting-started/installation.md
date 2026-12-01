# Installation

Run VLatte as a standalone mock server for an app in any language, or [embed it in a Go test](#the-library). For the standalone server, choose Homebrew, a release binary, the Go toolchain, or Docker.

## The CLI

### Homebrew

On macOS or Linux, install the latest stable CLI and check the installed version:

```sh
brew install caffeine-projects/tap/vlatte
vlatte version
```

[Serve your first mock file](/getting-started/quick-start#the-cli) or [upgrade with Homebrew](/run/cli#homebrew).

### An archive

Choose a [release binary](https://github.com/caffeine-projects/vlatte/releases) for your OS and CPU. Extract the tarball on Linux or macOS and run `./vlatte version`. On Windows, extract the ZIP and run `.\vlatte.exe version` in PowerShell. [Download, verify and install a release binary](/getting-started/release-binaries).

### Go

With Go 1.27 or later, install a specific CLI version:

```sh
go install github.com/caffeine-projects/vlatte/cmd/vlatte@v1.4.0
vlatte version
```

[Find the installed command on your PATH](/run/cli#installed-with-go).

### Docker

Run the CLI from the image on Linux AMD64 or ARM64, including through Docker Desktop:

```sh
docker run --rm ghcr.io/caffeine-projects/vlatte version
```

[Mount your mock files and start the container](/run/docker).

## The library

To start a server inside a Go test, use Go 1.27 or later. From your module directory, add VLatte:

```sh
go get github.com/caffeine-projects/vlatte@v1.4.0
```

Write your first [HTTP test](/getting-started/quick-start#http) or [gRPC test](/getting-started/quick-start#grpc) and run `go test -v .`. Explore the [Go API on pkg.go.dev](https://pkg.go.dev/github.com/caffeine-projects/vlatte).

## Verifying a release

[Verify an archive checksum, signature or Docker image](/getting-started/release-binaries#verifying-a-release).

## Versions

Homebrew and Docker's `latest` tag follow stable releases. For repeatable tests and CI, use a tagged archive, Go module version, or Docker image tag or digest. [Release notes](https://github.com/caffeine-projects/vlatte/releases).

## Editor support for mock files

Use the [mock file schemas](/reference/schemas) for completion and validation in your editor.
