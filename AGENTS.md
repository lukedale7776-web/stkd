# AGENTS.md

stkd is a stacked-diffs CLI (`gt`) for GitHub and GitLab: it splits large changes into small dependent pull requests and keeps them restacked and in sync.

## Commands

These match `.github/workflows/ci.yml` (CI sets `RUSTFLAGS="-Dwarnings"`, so warnings fail the build):

- Check: `cargo check --all-targets --all-features`
- Format check: `cargo fmt --all -- --check`
- Lint: `cargo clippy --all-targets --all-features -- -D warnings`
- Test: `cargo test --all-targets --all-features`
- Release build: `cargo build --release -p stkd-cli`

CLI integration tests live in `crates/stkd-cli/tests/` and drive the real `gt` binary against a temporary git repository: `cargo test -p stkd-cli --test stkd_operations`.

## Project layout

- `crates/stkd-cli`: the `gt` binary (clap definitions in `src/main.rs`, one file per command in `src/commands/`)
- `crates/stkd-core`: stack model, branch metadata storage in `.git/stkd/`, rebase and history (undo/redo)
- `crates/stkd-engine`: reusable library functions behind `gt submit`, `sync`, `land`, `restack`
- `crates/stkd-provider-api`: provider traits, errors and auth storage shared by hosting providers
- `crates/stkd-github`, `crates/stkd-gitlab`: GitHub and GitLab providers
- `crates/stkd-tui`: terminal UI (`gt tui`)
- `crates/stkd-mcp`: `stkd-mcp`, an MCP server (stdio) exposing gt operations
- `crates/stkd-server`, `crates/stkd-db`, `web/`: dashboard backend, database layer (SQLite/PostgreSQL) and frontend
- `packages/npm`, `packages/pypi`, `install.sh`, `scripts/release.sh`: distribution wrappers and release tooling
- `documentation/`: MkDocs user docs; `docs/`: mdBook docs (architecture, commands)

## Conventions

- `--json` is a global flag. Commands that support it print JSON to stdout; on failure with `--json`, the error is printed as `{"error": "..."}` on stderr. Every failure exits with status 1 (`crates/stkd-cli/src/main.rs`).
- Library errors are `stkd_core::Error` (thiserror). User-facing hints come from `Error::hint()` in `crates/stkd-core/src/error.rs`; add one when a new error has an obvious fix.
- Commands should exit non-zero when they did not do the work (see #3).
- From `CONTRIBUTING.md`: keep PRs to one logical change, add tests for new behaviour, run `rustfmt`, avoid drive-by reformatting, and explain why in the commit message.

## What not to touch

- `crates/stkd-server`, `crates/stkd-db` and `web/`: server and dashboard changes need maintainer review. Open an issue before starting.
- `.github/workflows/release.yml`, `scripts/release.sh`, `packages/`, `install.sh`: release and publishing need maintainer secrets (release targets are tracked in #2).
- Auth and token storage (`crates/*/src/auth.rs`): changes need maintainer review.
- `Cargo.lock`: only change it when your PR adds or bumps a dependency it needs.
- README claims and install instructions: open an issue instead of editing them.
- Security problems: report privately through GitHub's private vulnerability reporting (Security tab) or as described in `SECURITY.md`, never in a public issue or PR.

## Picking work

- Look for issues labelled `agent-ready`: https://github.com/tokenshore/stkd/issues?q=is%3Aissue+is%3Aopen+label%3Aagent-ready
- Project board: https://github.com/orgs/tokenshore/projects/1
- Comment on the issue to claim it before starting. One issue per PR.
- Run the check, format, lint and test commands above before opening a PR, and say in the PR what you ran.
