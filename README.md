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
      # nimble_ref: a399f502dec7ffcd905c1cf54b13274ad990bada
      # shell: bash --noprofile --norc -e -o pipefail
  - run: nim --version
```

Use a commit SHA instead of `main` for a stable, pinned version. The action builds in a temporary directory, installs Nim under `nim` in the workspace, and adds its `bin` directory to the path for subsequent steps. It downloads and runs the Nim build script from the `master` branch of `status-im/nimbus-build-system`.

## Inputs

| Input | Description | Default |
| --- | --- | --- |
| `os` | Operating system to build for; pass `runner.os` (Linux, macOS, or Windows). | Required |
| `cpu` | Target CPU: `amd64` or `arm64`. | `amd64` |
| `nim_ref` | Version, branch, tag, or commit in `nim-lang/Nim`, or a `./` path to a pinned Nim submodule. | `v2.2.6` |
| `nimble_ref` | Nimble commit or ref to build. | Build script default |
| `shell` | Shell used to run commands. | `bash --noprofile --norc -e -o pipefail` |

On Windows amd64, the action sets up MSYS2 and its toolchain. Windows builds also download DLL dependencies into `external/dlls`. Other platforms need the build tools and utilities required by the build script available on the runner.

The action resolves `nim_ref` to a commit before checking the cache, and builds that exact commit. This keeps cached builds current when a branch moves. A `./` path such as `./vendor/nim` resolves to the commit pinned by the parent repository's `HEAD`, including for nested submodules. Check out parent submodules first (for example, with `submodules: recursive` in `actions/checkout`). The build script fetches the resolved commit from `nim-lang/Nim`, so that commit must exist there.

If `nimble_ref` is omitted, the build script chooses the Nimble version. The Nim cache key includes the OS, CPU, resolved Nim commit, Nimble ref, and optional `cache_nonce` environment variable. The Windows DLL cache uses the key `dlls`. Cache saves are attempted only on push events to the **calling repository's `master` branch**; cache restores can occur on other branches subject to GitHub Actions cache access rules.

## License

Licensed under either the [Apache License 2.0](LICENSE-APACHEv2) or the [MIT License](LICENSE-MIT), consistent with the source project.
