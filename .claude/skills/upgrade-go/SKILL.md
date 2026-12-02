---
name: upgrade-go
description: Upgrade the Go toolchain version used by rockhopper (go.mod, CI workflows, CLAUDE.md), update dependencies, verify build/migrations/tests, and open a PR
disable-model-invocation: true
argument-hint: "<new_go_version>"
---

Upgrade rockhopper to Go `$ARGUMENTS` (e.g. `1.28.1`). Below, `NEW` is that version and `OLD` is the version currently in `go.mod`.

If `$ARGUMENTS` is empty or not a version like `1.28` / `1.28.1`, stop and ask for it.

## 0. Preflight: gvm or mise must be available

Do this before touching anything. Select either `gvm` or `mise`; do not fall back to an unselected `go` on `PATH`. Prefer `gvm` when it is usable, otherwise try `mise`.

1. If `~/.gvm/scripts/gvm` exists, try to select `gvm`.
   - Check that `gvm version` works after loading `~/.gvm/scripts/gvm`.
   - `gvm list` shows the installed versions. If `goNEW` is missing, install it with `gvm install goNEW -B` (binary install). If that fails, stop and report.
   - `gvm` is a shell function, and shell state does not carry over between Bash calls, so **every** Bash call that runs `go` must start with:
     ```bash
     source ~/.gvm/scripts/gvm && gvm use goNEW >/dev/null && go version
     ```
2. If `gvm` cannot be loaded and `mise` is on `PATH`, select `mise`.
   - Check that `mise --version` works.
   - Switch the Go version and install it if needed with:
     ```bash
     mise use go@NEW
     ```
     This updates the nearest project mise configuration, or creates `mise.toml` in the repo if none exists.
   - Confirm the selected version with:
     ```bash
     mise exec go@NEW -- go version
     ```
   - Prefix each `go` command with `mise exec go@NEW --`, for example `mise exec go@NEW -- go build ./...`. For multiple Go commands, use `mise exec go@NEW -c 'go ... && go ...'`.
3. If neither manager is available, stop and tell the user. Don't use whatever `go` happens to be on `PATH`.

Confirm the selected manager's `go version` output contains `goNEW` before going on.

Also make sure the working tree is clean (`git status --porcelain` is empty) and run `git fetch origin`. If the tree is dirty, stop and ask the user; don't stash or discard their work.

## 1. Find the old versions

- `OLD`: read it from the `go` directive in `go.mod` (e.g. `1.27.3`).
- `.github/workflows/release.yml` pins `go-version` as **major.minor** in quotes (e.g. `"1.27"`). Call these `OLD_MINOR` and `NEW_MINOR`. If they are equal (a patch-only bump), leave release.yml alone.
- The other workflows use `go-version-file: go.mod` and pick up the change automatically.

If `NEW` is not newer than `OLD`, stop and ask.

## 2. Apply the upgrade

Run these from the repo root in one Bash call. With `gvm`, start the call with the preamble from step 0. With `mise`, run the Go commands through `mise exec go@NEW -c '...'` after the `mise use go@NEW` selection from step 0.

```bash
git switch -c upgrade-to-goNEW origin/main
go mod edit -go=NEW
sed -i '' 's/"OLD_MINOR"/"NEW_MINOR"/' .github/workflows/release.yml   # skip if OLD_MINOR == NEW_MINOR
go fix ./...
go get -u ./...
go mod tidy
```

Then update the version mention in `CLAUDE.md` (`(Go OLD+)` becomes `(Go NEW+)`) with the Edit tool.

If the branch already exists, ask the user whether to reuse it or delete it. Don't force-overwrite it.

## 3. Checks

Run each check with the selected manager's preamble from step 0. Record pass/fail and the relevant output. If a check fails, try to fix it if the fix is clear and in scope (for example, a `go fix` leftover or a dependency API change). Otherwise stop and report; don't open a PR.

1. **No stale version references**
   ```bash
   grep -rnF 'OLD' .github/ go.mod CLAUDE.md
   grep -rnF '"OLD_MINOR"' .github/        # only if the minor version changed
   ```
   There should be no Go-version hits. A dependency that happens to share the number (e.g. `v1.27.3` of some module in go.mod) is a false positive. Mention it, but it doesn't fail the check.
2. **Build**: `go build ./...` succeeds.
3. **SQLite migrations**: `go run ./cmd/rockhopper --config rockhopper_sqlite.yaml up --debug` runs without error.
4. **Compile + embedded migration tests**:
   ```bash
   go run ./cmd/rockhopper --config rockhopper_mysql.yaml compile --output pkg/testing/migrations && go test ./pkg/testing/migrations
   ```
5. **Full test suite with race detector**: `go test -race ./...`

## 4. Open the PR (only if every check passed)

- Look at `git status` and `git diff --stat`. Expected changes: `go.mod`, `go.sum`, `.github/workflows/release.yml`, `CLAUDE.md`, the selected `mise` configuration file when `mise` was used, any `go fix` rewrites, and possibly regenerated files under `pkg/testing/migrations`. Commit those. Don't commit build artifacts like a `rockhopper` binary or `*.sqlite3` files.
- Commit message, following the repo's uppercase-prefix style:
  ```
  CHORE: upgrade to go NEW
  ```
- `git push -u origin upgrade-to-goNEW`
- `gh pr create --base main --title "CHORE: upgrade to go NEW"` with a body that lists:
  - the version change `OLD` → `NEW` (and `OLD_MINOR` → `NEW_MINOR` for release.yml, if it changed)
  - notable dependency bumps from the `go.mod` diff
  - any `go fix` rewrites
  - the result of each of the 5 checks

If a check failed, don't create the PR. Leave the branch in place and give a short report: which check failed, the error output, and what you tried.

## 5. Report

Finish with the PR URL (or the failure report) and a one-line pass/fail summary for each check.
