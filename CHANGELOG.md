# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- fish shell wrapper in the README, so fish users can `goto jump`.

### Fixed

- Bash/zsh and PowerShell wrappers now forward the original arguments so `add` and `edit` save complete paths without adding a trailing space.

## [1.2.1] - 2026-12-10

### Fixed

- Release binaries now report their tag from `gotocli --version` instead of `dev`.

## [1.2.0] - 2026-12-10

### Added

- `gotocli version` subcommand and `--version` / `-v` flags. Release binaries for this version print `dev`; fixed in the next release.
- README documents the `goto edit` and `goto rename` commands.
- MIT `LICENSE` file (the README previously claimed MIT without shipping the text)
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1), and `SECURITY.md`
- GitHub issue forms, pull request template, `CODEOWNERS`, and Dependabot configuration
- `.editorconfig`
- CI workflow that builds, vets, gofmt-checks, tests, and cross-compiles on every push and pull request

### Changed

- Release builds use the Go version pinned in `go.mod` instead of a hardcoded one.

### Fixed

- `goto list` now prints bookmarks in alphabetical order instead of random map order.
- Usage and unknown-command errors now go to stderr with exit code 1; a non-`goto` first argument is rejected instead of silently ignored.
- Removing an unknown bookmark now reports an error and exits with status 1 without rewriting or creating the store.
- README install steps name the real release assets (`gotocli-mac-arm`, `gotocli-mac-intel`, `gotocli-linux`, `gotocli.exe`).

[Unreleased]: https://github.com/CharlesChinedum/goto-cli/compare/v1.2.1...HEAD
[1.2.1]: https://github.com/CharlesChinedum/goto-cli/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/CharlesChinedum/goto-cli/compare/v1.1.0...v1.2.0
