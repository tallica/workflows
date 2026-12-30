# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
adheres to [Semantic Versioning](https://semver.org/). Commits follow
[Conventional Commits](https://www.conventionalcommits.org/): `feat` goes under
Added, `fix` under Fixed, a breaking `!` change is marked **Breaking**.

Entries are curated, not a dump of the git log: one line each, leading with what
the user sees or does differently, under 25 words. Internals and refactors don't
get an entry.

## [Unreleased]

## [1.8.0] - 2026-12-30

### Added

- `govulncheck.yml`: `use-node` and `node-version` set up Node, for a
  `make audit` that builds a web UI first.

## [1.7.0] - 2026-12-29

### Added

- `release-macos.yml`: builds a macOS app with a make target on `v*` tags and
  uploads it to the release, creating the release when there is none.
- `check.yml`: `runs-on` picks the runner and `go-directory` sets up Go, for
  checks that need macOS or a Go toolchain.

## [1.6.1] - 2026-12-19

### Fixed

- `go.yml`: the notices job sets up `use-node` and runs `setup` too, so a
  `make notices-check` that builds a web UI with pnpm works.

## [1.6.0] - 2026-12-14

### Added

- `go.yml` and `govulncheck.yml`: `runs-on` picks the runner, such as
  `macos-latest` for a cgo module that builds only on macOS.

## [1.5.0] - 2026-12-14

### Added

- `check.yml`: `target` runs another make target than `check`, for a repo that
  checks parts of itself in separate jobs.
- `go.yml`: `setup` and `use-node` prepare the test and release jobs, for tests
  or GoReleaser hooks that need tools the runner lacks.
- `release-ghcr.yml`: a GoReleaser release on `v*` tags that also pushes
  container images to ghcr.io.

## [1.4.0] - 2026-11-08

### Added

- `check.yml`: `setup` takes a Bash script run before `make check`, for
  installing tools the calling repo's Makefile needs.
- `check.yml`: `use-node: true` runs `make check` on `node-version` instead of
  the runner's default Node.

## [1.3.0] - 2026-11-05

### Added

- `go.yml`: `notices: true` runs `make notices-check`, failing CI when the
  repo's THIRD_PARTY_NOTICES.md no longer matches its linked modules.

## [1.2.0] - 2026-11-04

### Changed

- `go.yml`'s format job runs with `format: false` too and passes without running
  Prettier, instead of showing as skipped.
- `pr.yml`'s CHANGELOG guard runs on every pull request and passes when the PR
  isn't labelled, instead of showing as skipped.

### Fixed

- `go.yml` releases only when every check job succeeded; a skipped check no
  longer lets a release through.

## [1.1.1] - 2026-11-04

### Fixed

- `go.yml` no longer releases when a check job was cancelled (a timeout, say)
  while the run carried on; only skipped `format` is let through.

## [1.1.0] - 2026-11-04

### Added

- `pr.yml` lints with a default Conventional Commits config when the calling
  repo has no commitlint config; `commitlint: false` skips commitlint.
- `pr.yml` takes a `working-directory` for the commitlint job.

## [1.0.0] - 2026-11-04

### Added

- Reusable workflows `check.yml`, `pr.yml`, `go.yml` and `govulncheck.yml`,
  called as `tallica/workflows/.github/workflows/<name>@v1`.
- `format: false` on `check.yml` and `go.yml` skips the Prettier job, for repos
  without Prettier; a Go release still waits for every other job.

[Unreleased]: https://github.com/tallica/workflows/compare/v1.8.0...master
[1.8.0]: https://github.com/tallica/workflows/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/tallica/workflows/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/tallica/workflows/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/tallica/workflows/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/tallica/workflows/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/tallica/workflows/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/tallica/workflows/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/tallica/workflows/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/tallica/workflows/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/tallica/workflows/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/tallica/workflows/tree/v1.0.0
