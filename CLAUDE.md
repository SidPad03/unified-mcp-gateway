# Working on MCP Gateway

Three parts: `mcp-gateway-server` (Rust, axum, Postgres), `mcp-gateway-dashboard`
(React, Vite, Tailwind v4) and `mcp-gateway-agent` (Rust core, C ABI and a SwiftUI
macOS app). See ARCHITECTURE.md for how they fit together and CONTRIBUTING.md for
setup.

## How to work

- Read the code you are changing, and reuse existing helpers before writing new ones.
- Change only what was asked. Mention other problems you find, and fix them in a
  separate change.
- Work on a branch and open a pull request; `main` takes no direct pushes.
  v2 redesign work goes into the `v2` branch, one pull request per phase.
- Before calling a change done, run the checks below for every part you touched
  and report the results, failures included.
- Commit messages follow `feat(scope): …` / `fix(scope): …` / `docs: …`.
  Formatting sweeps and renames go in their own commit.

## Checks (what CI runs)

Run from the repo root:

```bash
cargo fmt --manifest-path mcp-gateway-server/Cargo.toml --check
cargo clippy --manifest-path mcp-gateway-server/Cargo.toml --all-targets -- -D warnings
cargo test --manifest-path mcp-gateway-server/Cargo.toml

cargo fmt --manifest-path mcp-gateway-agent/Cargo.toml --all --check
cargo clippy --manifest-path mcp-gateway-agent/Cargo.toml --workspace --all-targets -- -D warnings
cargo test --manifest-path mcp-gateway-agent/Cargo.toml --workspace

(cd mcp-gateway-dashboard && npm ci && npx tsc --noEmit && npm run build)
(cd mcp-gateway-agent && ./macos/build.sh)   # macOS only
```

Database-backed server tests skip silently unless `TEST_DATABASE_URL` is set. Set it
when you touch SQL, and point it at a throwaway Postgres: these tests wipe every
table. CONTRIBUTING.md shows how to start one.

## Server

- The server is the only authority. Every permission check lives on the server;
  the dashboard and the agent hold none. Owner-only endpoints call `require_admin`
  (`src/api/auth.rs`).
- Migrations: append a new entry to `MIGRATIONS` in `src/db/mod.rs`. Never edit,
  reorder or delete an existing entry, because a migration's version is its position.
- Backends, AI clients and agents are untrusted. Never log tool arguments, keys or
  tokens. Anything stored from a call goes through the audit redactor
  (`src/audit/redactor.rs`).
- `tools/list` and `tools/call` must reach the same allow/deny decision. Change
  both or neither.
- Add tests for new behaviour in the file's `#[cfg(test)]` module.
- A new crate must cross-compile for arm64 without a C toolchain. Check with
  `cargo tree --target x86_64-unknown-linux-gnu -i <crate>`.

## Dashboard

- Build on the shared components in `src/components/` and the colour tokens in
  `src/index.css`. No hard-coded colours and no hand-rolled overlays.
- Follow `.interface-design/system.md`.

## Mac agent

- Logic goes in the Rust core (`core/`) and is tested there. Swift is UI only.
- A wire-protocol change updates both the server and agent crates, plus the
  golden-JSON tests in `core/src/protocol.rs`.

## UI rules (both apps)

- Use the same buttons, icons, type and spacing on every page and in both apps.
  When you fix a pattern, fix it everywhere.
- Sentence case. No ALL-CAPS labels and no "·" separators.
- In pop-outs (side panels, dialogs, sheets), buttons sit on the right in one
  footer. Pop-outs animate in, with no animation under reduced motion.
- Say "API keys", never "tokens". API keys are a supported way to connect, not a
  legacy one.
- Show a setting or screen only once the server actually does it.

## Docs

- When behaviour changes, update the matching page in `docs/` and add an entry
  under `[Unreleased]` in CHANGELOG.md.
