# Contributing to WebDAV Client WSA

Thank you for contributing to this native WebDAV/FUSE client and its WSA boot-time reconciler.

## Start Here

- Read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).
- Check existing issues and pull requests before starting substantial work.
- Review the [architecture](docs/architecture.md), [reconciler](docs/reconciler.md), [registry contract](docs/registry-contract.md), and [build guide](docs/building.md).

## Development and Testing

The canonical native builds run in GitHub Actions for x86_64 and aarch64. Local builds are intended for iteration; the documented TLS-less local build is not a shippable release artifact.

Follow `docs/building.md` for the exact build and smoke-test commands. Include the architecture, WSA build, host Windows version, and test results in reports involving mount behavior or binary compatibility.

## Pull Requests

1. Fork the repository and branch from `main`.
2. Keep changes focused and explain their impact on the FUSE client, launcher, or reconciler.
3. Add or update tests for parser, protocol, mount, and recovery behavior as appropriate.
4. Run the relevant local smoke tests and ensure CI passes.
5. Document compatibility changes and update relevant architecture or contract documentation.
6. Open a pull request with a concise summary, test evidence, and any known limitations.

Never include credentials, private host details, user files, or security-sensitive logs. Contributions remain subject to the repository's MIT license and any applicable third-party notices.