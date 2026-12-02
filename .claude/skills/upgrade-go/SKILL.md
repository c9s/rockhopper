---
name: upgrade-go
description: Upgrade Rockhopper's Go toolchain and dependencies, verify the project, and open a PR
disable-model-invocation: true
argument-hint: "<new_go_version>"
---

Upgrade rockhopper to Go `$ARGUMENTS` (for example, `1.28.1`). `NEW` is the requested version; `OLD` is the `go` directive in `go.mod`.

Require a version shaped like `1.28` or `1.28.1`.

## 0. Preflight and select Go

- Require a clean working tree (`git status --porcelain`), then run `git fetch origin`.
- Prefer `gvm` when `~/.gvm/scripts/gvm` is available and loads. Otherwise use `mise` when it is on `PATH`. If neither works, stop.

### gvm

If `goNEW` is not installed, run `gvm install goNEW -B`. Every Bash call that runs `go` must begin with:

```bash
source ~/.gvm/scripts/gvm && gvm use goNEW >/dev/null
```

### mise

Run:

```bash
mise use go@NEW
```

This creates or updates the project mise configuration. Run later `go` commands directly.

Preflight is complete when `go version` contains `goNEW`.

## 1. Inspect versions

- Read `OLD` from `go.mod`.
- Read `.github/workflows/release.yml`'s quoted `go-version` as `OLD_MINOR`; derive `NEW_MINOR` from `NEW`.
- Require `NEW` to be newer than `OLD`.
- Skip `release.yml` when the minor versions match. The other workflows use `go-version-file: go.mod`.

## 2. Upgrade

```bash
git switch -c upgrade-to-goNEW origin/main
go mod edit -go=NEW
sed -i '' 's/"OLD_MINOR"/"NEW_MINOR"/' .github/workflows/release.yml   # skip if OLD_MINOR == NEW_MINOR
go fix ./...
go get -u ./...
go mod tidy
```

Update `CLAUDE.md` from `(Go OLD+)` to `(Go NEW+)`. If the branch exists, ask whether to reuse or delete it.

## 3. Verify

Run every check with the selected Go toolchain. A failure blocks the PR; fix it only when the cause is clear and in scope.

1. **No stale version references**
   ```bash
   grep -rnF 'OLD' .github/ go.mod CLAUDE.md
   grep -rnF '"OLD_MINOR"' .github/        # skip for patch-only upgrades
   ```
   Ignore matching dependency versions, and report those as false positives.
2. **Build**: `go build ./...` succeeds.
3. **SQLite migrations**: `go run ./cmd/rockhopper --config rockhopper_sqlite.yaml up --debug` runs without error.
4. **Compile + embedded migration tests**:
   ```bash
   go run ./cmd/rockhopper --config rockhopper_mysql.yaml compile --output pkg/testing/migrations && go test ./pkg/testing/migrations
   ```
5. **Full test suite with race detector**: `go test -race ./...`

## 4. Open and report the PR

- Review `git status` and `git diff --stat`. Expected changes are `go.mod`, `go.sum`, `CLAUDE.md`, the mise config when selected, `release.yml` for minor upgrades, `go fix` rewrites, and regenerated files under `pkg/testing/migrations`.
- Exclude build artifacts such as `rockhopper` and `*.sqlite3`.
- Commit:
  ```
  CHORE: upgrade to go NEW
  ```
- Push `upgrade-to-goNEW` and open a PR against `main`.
- The PR body lists:
  - the version change `OLD` → `NEW` (and `OLD_MINOR` → `NEW_MINOR` for release.yml, if it changed)
  - notable dependency bumps from the `go.mod` diff
  - any `go fix` rewrites
  - the result of each of the 5 checks

Finish with the PR URL, or the failed check and attempted fix.
