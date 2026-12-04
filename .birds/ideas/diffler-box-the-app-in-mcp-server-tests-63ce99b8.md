---
id: diffler-box-the-app-in-mcp-server-tests-63ce99b8
short-id: '63'
title: Box the App in mcp_server tests
created-at: 2026-12-04T12:24:00+01:00
priority: 3
labels:
- feat-diffler-jj-home
deps: []
closed: true
closed-at: 2026-12-04T12:26:30+01:00
---
## Goal

`just check` passes again. It currently fails with 12 clippy `large_futures` errors, all in `crates/diffler/tests/mcp_server.rs`, at call sites like `let harness = start(|_| {}).await;`. `App` recently grew (the log screen gained new state), which pushed the future returned by the test helper `start` over clippy's size threshold. `just check` runs clippy with `-D warnings`, so these are hard errors.

## Background (already researched — do not re-derive)

- The helper is `async fn start(seed: impl FnOnce(&mut App)) -> Harness` in `crates/diffler/tests/mcp_server.rs`. Anchor: `rg -n 'async fn start\(seed: impl FnOnce\(&mut App\)\) -> Harness' crates` (one hit, ~line 45).
- Inside it, `let mut app = App::new(review, LoadedConfig::default());` builds the `App` **by value** as a local of the async fn. It is then moved into a `tokio::spawn(async move { ... app.handle(event) ... })`. Holding a large `App` by value in the async fn's state is what makes every `start(..)` future large.
- The binary already handles the same lint by boxing: `rg -n "clippy's large_futures wants it on the heap" crates` (one hit, `crates/diffler/src/main.rs`).

## Steps

1. In `start`, change the construction to `let mut app = Box::new(App::new(review, LoadedConfig::default()));`. The following uses keep working via auto-deref: `"human".clone_into(&mut app.author);`, `seed(&mut app);` (deref coercion turns `&mut Box<App>` into `&mut App`; if the compiler objects, write `seed(&mut *app)`), `app.feedback_tx.subscribe()`, and `app.handle(event)` inside the spawned task.
2. Run `just check` (with the CARGO_TARGET_DIR prefix from your prompt). If any `large_futures` error remains in `mcp_server.rs`, wrap only those remaining call sites as `Box::pin(start(...)).await` — do not touch call sites clippy no longer flags.
3. If `just check` reports errors in any OTHER file, do not fix them; list them verbatim in your report.

## Non-goals

- Do not add `#[allow(clippy::large_futures)]` anywhere, and do not edit `clippy.toml` or the `just check` recipe.
- Do not change `App`, the MCP server, or any non-test source file.
- Do not reorder or rewrite the tests themselves.

## VERIFY

- `just check` passes.
- `cargo test -p diffler --all-features --test mcp_server` passes.

Touches: crates/diffler/tests/mcp_server.rs