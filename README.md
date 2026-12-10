# Install Nim

A composite GitHub Action that builds and installs Nim and Nimble, and caches the resulting installation. The action is extracted from [nim-libp2p](https://github.com/status-im/nim-libp2p).

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: iftech/action-install-nim@main
    with:
      os: ${{ runner.os }}
      # cpu: amd64
      # nim_ref: v2.2.6
      # shell: bash --noprofile --norc -e -o pipefail
  - run: nim --version
```

Use a commit SHA instead of `main` for a stable, pinned version. The action builds in a temporary directory, installs Nim under `nim` in the workspace, and adds its `bin` directory to the path for subsequent steps. It downloads and runs the Nim build script from the `master` branch of `status-im/nimbus-build-system`.

## Inputs

| Input | Description | Default |
| --- | --- | --- |
| `os` | Operating system to build for; pass `runner.os` (Linux, macOS, or Windows). | Required |
| `cpu` | Target CPU: `amd64` or `arm64`. | `amd64` |
| `nim_ref` | Nim version or ref to build. | `v2.2.6` |
| `shell` | Shell used to run commands. | `bash --noprofile --norc -e -o pipefail` |

On Windows amd64, the action sets up MSYS2 and its toolchain. Windows builds also download DLL dependencies into `external/dlls`. Other platforms need the build tools and utilities required by the build script available on the runner.

The Nim cache key includes the OS, CPU, Nim ref, and the optional environment variables `cache_nonce` and `NIMBLE_COMMIT`. The Windows DLL cache uses the key `dlls`. Cache saves are attempted only on push events to the **calling repository's `master` branch**; cache restores can occur on other branches subject to GitHub Actions cache access rules.

## License

Licensed under either the [Apache License 2.0](LICENSE-APACHEv2) or the [MIT License](LICENSE-MIT), consistent with the source project.
