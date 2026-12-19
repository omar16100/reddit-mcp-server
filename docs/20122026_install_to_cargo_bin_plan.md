# Plan: install the MCP binary to ~/.cargo/bin (20 Dec 2026)

Status: done. PR #5.

## Problem
- The MCP config started `target/release/reddit-mcp-server`.
- A `cargo clean` or a delete of `target/` deletes that binary. The MCP client then fails with `ENOENT`.

## Decision
- Install the binary with `cargo install --path . --locked` to `$HOME/.cargo/bin/reddit-mcp-server`.
- Register that path in the MCP config.
- Reason: `cargo install --path` builds in the project `target/`, then copies the binary to `$HOME/.cargo/bin` (see `cargo help install`, `--target-dir`). A later `cargo clean` or delete of `target/` does not delete that copy.

## Steps
1. [x] Update `README.md`, `docs/index.md`, `docs/c4model.md`, `todo.md`.
2. [x] Run `cargo test --locked`: 13 unit tests and the handshake test pass.
3. [x] Run `cargo install --path . --locked`, then register the installed path at user scope.
4. [x] Verify: `claude mcp list` shows `reddit` as `✔ Connected`. The `live` and `call` tests (`--ignored`, real Reddit) pass.
