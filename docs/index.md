# Documentation index: reddit-mcp-server

Read-only Reddit MCP server (Rust, stdio) giving Claude Code first-class Reddit read tools
via app-only OAuth (`client_credentials`). No posting/commenting/voting.

## Conventions
- Dated docs: `DDMMYYYY_topic.md`. Evergreen: `topic.md`.
- `c4model.md` is the architecture source of truth; update it for any architecture change.

## Index
| Doc | Type | Description |
|---|---|---|
| [c4model.md](c4model.md) | evergreen | C4 context/container/component for the server and its data flow to the Reddit API. |
| [27092026_rmcp2_security_deps_plan.md](27092026_rmcp2_security_deps_plan.md) | dated plan | rmcp 1.8 -> 2.1 plus h2/rustls lockfile bumps to clear Dependabot and RustSec advisories; verification and behaviour deltas. |
| [20122026_install_to_cargo_bin_plan.md](20122026_install_to_cargo_bin_plan.md) | dated plan | Install the MCP binary to `~/.cargo/bin`, so a clean of `target/` does not break the MCP config. |

## Quick reference
- Install: `cargo install --path . --locked` (binary: `$HOME/.cargo/bin/reddit-mcp-server`). Run it again after each source change.
- Test: `cargo test` (units + MCP handshake); `cargo test --test live -- --ignored` (real Reddit, needs creds).
- Register: `claude mcp add -s user reddit -e REDDIT_CLIENT_ID=… -e REDDIT_CLIENT_SECRET=… -e "REDDIT_USER_AGENT=…" -- "$HOME/.cargo/bin/reddit-mcp-server"`
- Do not register `target/release/reddit-mcp-server`. A clean of `target/` deletes it, and the server then fails with `ENOENT`.
- Env: `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET` (required), `REDDIT_USER_AGENT` (optional).
- Tools: `reddit_listing`, `reddit_search`, `reddit_comments`, `reddit_subreddit_about`.
