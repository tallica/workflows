# workflows

Reusable GitHub Actions workflows. Each calling repo keeps what defines passing
(its Makefile, its commitlint config if it has one, `scripts/release-notes.sh`);
these workflows only run them, so the CI wiring and action versions live in one
place.

## Workflows

| Workflow            | Jobs                                                                                           | Inputs (default)                                                                                                                                                                                                           |
| ------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `check.yml`         | `make check` (or `target`); `make fmt-check`                                                   | `node-version` (`24`), `format` (`true`), `setup` (none), `use-node` (`false`), `target` (`check`), `runs-on` (`ubuntu-latest`), `go-directory` (none)                                                                     |
| `pr.yml`            | commitlint on commits and title; CHANGELOG guard                                               | `commitlint` (`true`), `working-directory` (`.`), `node-version` (`24`), `commitlint-version` (`19.8.1`), `changelog-label` (`user-facing`)                                                                                |
| `go.yml`            | build, vet, race tests; golangci-lint; Prettier; govulncheck; notices; GoReleaser on `v*` tags | `working-directory` (`.`), `golangci-lint-version` (`v2.14.0`), `node-version` (`24`), `format` (`true`), `notices` (`false`), `release` (`true`), `setup` (none), `use-node` (`false`), `runs-on` (`ubuntu-latest`)       |
| `release-ghcr.yml`  | GoReleaser on `v*` tags, pushing container images to ghcr.io                                   | `working-directory` (`.`), `node-version` (`24`), `use-node` (`false`), `setup` (none)                                                                                                                                     |
| `release-macos.yml` | A macOS app built with `make package` (or `target`) on `v*` tags, uploaded to the release      | `files` (required), `target` (`package`), `working-directory` (`.`), `go-directory` (`.`), `runs-on` (`macos-latest`), `use-node` (`false`), `node-version` (`24`), `setup` (none), `draft` (`false`), `dry-run` (`false`) |
| `govulncheck.yml`   | `make audit`, for a weekly schedule in the calling repo                                        | `working-directory` (`.`), `runs-on` (`ubuntu-latest`), `use-node` (`false`), `node-version` (`24`)                                                                                                                        |

What the calling repo needs: `make check` and `make fmt-check` for `check.yml`;
`go.mod`, `make fmt-check`, `make audit` and `scripts/release-notes.sh` for
`go.yml`. `check.yml`'s `setup` is a Bash script, run with `-euo pipefail`
before `make check`, for tools the Makefile needs; a directory it appends to
`$GITHUB_PATH` is on `PATH` for `make check`. `use-node: true` sets up
`node-version` for `make check` too, instead of the runner's default Node.
`target` names another make target for the check job, for a repo that splits its
checks, such as a web UI checked apart from the Go code. `go-directory` sets up
Go from that directory's `go.mod` before `setup`, so the script can `go install`
a tool for `make check`. A repo without Prettier passes `format: false` and
needs no `make fmt-check`; `notices: true` also needs `make notices-check`.

`go.yml`'s `setup` and `use-node` work as in `check.yml`, but only in its test,
notices and release jobs: the script runs before `go build`,
`make notices-check` and GoReleaser, for tools the tests, a notices check or
GoReleaser's hooks need (ffmpeg for fixtures, pnpm for a web UI build). Lint and
audit only read the source, so they skip it.

`runs-on` picks the runner for `check.yml`'s check job, every `go.yml` job but
the Prettier one, and `govulncheck.yml`. Only jobs that compile, load or bundle
cgo code that builds only on macOS need a macOS runner; lint, notices and audit
load the packages too, so they need it as much as the tests. Everything else,
such as a web UI's checks and Prettier, stays on Ubuntu, in a job of its own.
Prefer `macos-26-intel`: jobs for the arm64 runners, `macos-latest` included,
can wait until GitHub cancels them. An app for Apple silicon then needs
`GOARCH=arm64` in its make target. macOS minutes cost more on private repos.

`govulncheck.yml`'s `use-node` sets up `node-version` before `make audit`, for a
Makefile that builds a web UI first.

`release-macos.yml` needs a make target that builds, signs and zips the app, a
Go module and `scripts/release-notes.sh`. `files` names what to upload:
space-separated files or globs, relative to `working-directory`; one that
matches nothing fails the job, and so do two files with the same name.
`go-directory` is the directory of the app's `go.mod`, from the repo root, when
it isn't beside the Makefile. Checkout has the full history, so the Makefile can
read the version from `git describe`. `setup` and `use-node` work as in
`check.yml`, before the notes and the build.

`pr.yml` uses the repo's commitlint config when it has one (any file name
commitlint reads, or a `commitlint` key in `package.json`). Without one it uses
the default: `@commitlint/config-conventional`, no limit on body line length,
and Dependabot's `build(deps): Bump ...` subjects ignored. `commitlint: false`
skips commitlint and keeps only the CHANGELOG guard.

## Usage

Call a workflow from a job, pinned to the major version:

```yaml
# .github/workflows/pr.yml
name: PR
on:
  pull_request:
    types: [opened, edited, synchronize, reopened, labeled, unlabeled]
permissions:
  contents: read
jobs:
  pr:
    uses: tallica/workflows/.github/workflows/pr.yml@v1
```

`go.yml`'s release job needs `contents: write`. A called workflow can't raise
its permissions, so the calling job grants it:

```yaml
jobs:
  go:
    uses: tallica/workflows/.github/workflows/go.yml@v1
    permissions:
      contents: write
```

A repo whose GoReleaser config pushes container images calls `release-ghcr.yml`
for the release instead, with `release: false` on `go.yml`. Pushing images needs
`packages: write`, which `go.yml` can't ask for without failing every caller
that grants only `contents: write`. The release job waits for the checks through
`needs:`:

```yaml
jobs:
  go:
    uses: tallica/workflows/.github/workflows/go.yml@v1
    with:
      release: false
  release:
    needs: [go]
    uses: tallica/workflows/.github/workflows/release-ghcr.yml@v1
    permissions:
      contents: write
      packages: write
```

A macOS app is released with `release-macos.yml`, called twice: a dry run in CI,
and the release itself on the tag. A dry run builds the app and checks `files`
on any event and never publishes, so a broken build shows before a tag depends
on it. It needs `contents: write` too, though only the publishing step gets the
token:

```yaml
jobs:
  go:
    uses: tallica/workflows/.github/workflows/go.yml@v1
    permissions:
      contents: write
    with:
      release: false
      runs-on: macos-26-intel
  app:
    if: github.ref_type != 'tag'
    uses: tallica/workflows/.github/workflows/release-macos.yml@v1
    permissions:
      contents: write
    with:
      runs-on: macos-26-intel
      files: dist/app_*_macos_arm64.zip
      dry-run: true
  release:
    needs: [go]
    uses: tallica/workflows/.github/workflows/release-macos.yml@v1
    permissions:
      contents: write
    with:
      runs-on: macos-26-intel
      files: dist/app_*_macos_arm64.zip
```

An app with a web UI splits its checks by runner, with a make target for each:

```yaml
jobs:
  web:
    uses: tallica/workflows/.github/workflows/check.yml@v1
    with:
      target: check-web
      use-node: true
  app:
    uses: tallica/workflows/.github/workflows/check.yml@v1
    with:
      target: check-app
      runs-on: macos-26-intel
      go-directory: .
      format: false # the web job runs make fmt-check
```

When the tag already has a release, draft or published, the files are added to
it, replacing any of the same name, and its notes, title and draft state stay.
To add an app to GoReleaser's release, make this job wait for that one with
`needs:`. Otherwise the release is created with the tag as its title and
published once the files are uploaded; `draft: true` leaves it a draft.

New files are uploaded to an existing release as `incoming-<name>`, a prefix
reserved for this. Once all of them are there, each old file is deleted and the
new one renamed to take its place, so a download is missing for a moment between
the two.

If a run breaks off while publishing, re-run the failed job. A failed upload
leaves the old files in place. A failed rename leaves the new file on the
release as `incoming-<name>`, with nothing under its own name until the re-run
finishes. When the first run was creating the release, the re-run may find its
draft, add the files and leave it unpublished; without `draft: true`, publish
that one by hand, with `gh release edit vX.Y.Z --draft=false`.

A `schedule:` trigger only runs in the repo that declares it, so a Go repo keeps
a small workflow with `on: schedule` that calls `govulncheck.yml`.

`@v1` follows the latest 1.x release, so a fix reaches every caller on its next
run. Anything a caller would have to change for (a renamed input, a new required
file, a removed job) is a new major version; Dependabot's `github-actions`
updates propose the move.

## Development

```sh
make check      # actionlint, and every shared workflow is called by self.yml
make fmt-check  # Prettier
```

`make lint` runs actionlint, built with `go run` when it isn't installed.
`make test` fails when a shared workflow isn't callable or isn't called by
`self.yml`. The real test is CI: `self.yml` calls every shared workflow at the
pushed commit, `go.yml` and `govulncheck.yml` against the Go module in
`testdata/go` (`make -C testdata/go check` and `make -C testdata/go audit` run
the same locally), and `release-macos.yml` as a dry run on the app
`make -C testdata/go package` builds, on macOS only. Publishing only shows
itself in a calling repo's tagged release; check the first one after changing
it.

## Releasing

1. `git fetch -q`; `master` is clean, up to date and `make check` passes.
2. In CHANGELOG.md, rename `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD`, add
   an empty `## [Unreleased]` above it, and update the compare links at the
   bottom.
3. Commit only CHANGELOG.md as `chore(release): vX.Y.Z`, then tag it
   `git tag -a vX.Y.Z -m vX.Y.Z` and move the major tag:
   `git tag -fa v1 -m v1 'vX.Y.Z^{}'` (the commit, not the `vX.Y.Z` tag object).
4. Push with `git push && git push origin vX.Y.Z && git push -f origin v1`.
   Pushing `v1` changes every caller's CI at once, so it waits for the
   maintainer's go-ahead.

## License

MIT, see [LICENSE](LICENSE).
