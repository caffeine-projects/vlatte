# Install a release binary

Choose an archive from [GitHub Releases](https://github.com/caffeine-projects/vlatte/releases). Match your operating system and CPU. Intel and AMD 64-bit machines use `amd64`, and Apple Silicon and 64-bit ARM machines use `arm64`.

## Linux and macOS

Download the `.tar.gz` for `linux` or `darwin`. This example installs the Linux AMD64 release. On a Mac with Apple Silicon, use `darwin_arm64` in the archive name.

```sh
VERSION=v1.4.0
ARCHIVE="vlatte_${VERSION#v}_linux_amd64.tar.gz"
curl -fLO "https://github.com/caffeine-projects/vlatte/releases/download/$VERSION/$ARCHIVE"
tar -xzf "$ARCHIVE" vlatte
install -d "$HOME/.local/bin"
install -m 755 vlatte "$HOME/.local/bin/vlatte"
export PATH="$HOME/.local/bin:$PATH"
vlatte version
```

Keep that directory on `PATH` in your shell configuration, or run the extracted executable directly with `./vlatte version`.

## Windows

Download the `windows_amd64.zip` or `windows_arm64.zip` asset into an empty folder. In PowerShell, open that folder and run:

```powershell
Expand-Archive -Path (Get-Item .\vlatte_*_windows_*.zip) -DestinationPath .\vlatte-cli
.\vlatte-cli\vlatte.exe version
```

To use `vlatte` from other folders, add the directory containing `vlatte.exe` to your user `Path`. Open a new terminal and run `vlatte version`.

## Verifying a release

The release workflow of this repository builds every archive and image, and signs them with [cosign](https://docs.sigstore.dev/cosign/) without a key: the signature names the workflow and the tag it ran for. Each archive also has an SBOM, `<archive>.sbom.json`, and a provenance attestation.

To verify an archive before installing it, start in an empty directory. Download the archive and signed checksum list, verify the signature, then check the archive against the list.

```sh
VERSION=v1.4.0
ARCHIVE="vlatte_${VERSION#v}_linux_amd64.tar.gz"
gh release download "$VERSION" -R caffeine-projects/vlatte -p checksums.txt -p checksums.txt.sigstore.json -p "$ARCHIVE"

cosign verify-blob checksums.txt \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity "https://github.com/caffeine-projects/vlatte/.github/workflows/release.yml@refs/tags/$VERSION" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
# Linux
sha256sum --ignore-missing -c checksums.txt
```

On macOS, check the downloaded archive with `shasum -a 256 -c --ignore-missing checksums.txt`. With the GitHub CLI, you can also check the archive's provenance:

```sh
gh attestation verify "$ARCHIVE" -R caffeine-projects/vlatte
```

The image:

```sh
cosign verify "ghcr.io/caffeine-projects/vlatte:$VERSION" \
  --certificate-identity "https://github.com/caffeine-projects/vlatte/.github/workflows/release.yml@refs/tags/$VERSION" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
gh attestation verify "oci://ghcr.io/caffeine-projects/vlatte:$VERSION" -R caffeine-projects/vlatte
```

Continue with [your first mock file](/getting-started/quick-start#the-cli).
