---
id: diffler-abandon-a-log-selection-7d81cce7
short-id: 7d
title: Abandon a log selection
created-at: 2026-12-04T15:31:52+01:00
priority: 3
labels:
- feat-abandon-selection
deps: []
closed: true
closed-at: 2026-12-04T15:35:54+01:00
---
## Goal

On the log screen, the change-menu "abandon" verb (`Action::ChangeAbandon`, bound to `c a` by default
and often remapped to a single key) currently abandons only the commit under the cursor and ignores a
`V` visual selection. Make it abandon EVERY commit in the visual selection when one is active, with a
single confirm and a single `jj abandon` invocation. With no selection it behaves exactly as now.

## Background (already researched)

- `ChangeOp` lives in `crates/diffler-core/src/vcs.rs` (`rg -n 'pub enum ChangeOp' crates/diffler-core/src`,
  one hit). It has `Abandon(String)`.
- The jj backend dispatches it in `crates/diffler-core/src/jj.rs`, `fn change`:
  `rg -n 'ChangeOp::Abandon\(rev\) =>' crates/diffler-core/src/jj.rs` (one hit):
  `ChangeOp::Abandon(rev) => self.run(&["abandon", "--", &self.target(rev)?]),`
  `self.target(rev)` turns a commit id into a `change_id("…")` revset and errors if it names nothing.
- The log's squash mode is the model to copy for reading the selection: `fn start_log_squash` in
  `crates/diffler/src/app/log.rs` (`rg -n 'fn start_log_squash' crates/diffler/src`) does
  `let (lo, hi) = log.selection().unwrap_or((log.cursor, log.cursor));`, collects
  `log.entries.get(row).map(|entry| entry.oid.clone())` over `lo..=hi`, and clears the selection with
  `log.visual_anchor = None;`.
- The abandon verb is handled in `crates/diffler/src/app/change.rs`, `fn change_menu`, arm
  `Action::ChangeAbandon => {` (`rg -n 'Action::ChangeAbandon =>' crates/diffler/src/app/change.rs`, one hit).
  It builds a `Modal::Confirm { message, on_confirm: PendingOp::Change { op: ChangeOp::Abandon(rev), done } }`.

## Steps

1. In `vcs.rs`, add a variant directly after `Abandon(String),`:
   ```rust
   /// Every listed change, in one operation.
   AbandonAll(Vec<String>),
   ```
2. In `jj.rs` `fn change`, add an arm after the `ChangeOp::Abandon(rev)` arm that rejects an empty list with
   `VcsError::Rejected("pick a commit to abandon".into())`, maps each rev through `self.target(rev)?`, and runs
   `jj abandon -- <target1> <target2> …` via `self.run(&args)` (build a `Vec<String>` then pass
   `&args.iter().map(String::as_str).collect::<Vec<_>>()`, or whatever shape `self.run` accepts — check its
   signature with `rg -n 'fn run\(' crates/diffler-core/src/jj.rs`). If the compiler reports a non-exhaustive
   match on `ChangeOp` anywhere else (e.g. the git backend), handle `AbandonAll` the same way that site handles
   `Abandon`.
3. In `change.rs` `Action::ChangeAbandon` arm: when `self.screen() == Screen::Log` and the log has a selection
   (`self.log.as_ref().and_then(|log| log.selection())`) spanning MORE than one row, collect the selected
   rows' `oid`s (as in `start_log_squash`), clear `visual_anchor`, and open
   `Modal::Confirm { message: format!("Abandon {n} commits?"), on_confirm: PendingOp::Change { op: ChangeOp::AbandonAll(oids), done: format!("abandoned {n} commits") } }`.
   Otherwise keep the existing single-commit code path unchanged. (A one-row selection uses the single path.)
   If any selected row is the working copy `@`, add " and drop the working copy's edits" before the `?` —
   optional; skip if it is not cheap to tell (the single path checks `rev == "@"`, which is never true on the
   log, so skipping is consistent).
4. Add a backend test in `crates/diffler-core/tests/jj_backend.rs` next to
   `fn abandon_drops_a_change_and_undo_redo_walk_the_operation_log` (`rg -n 'fn abandon_drops_a_change' crates`):
   make two commits (`fx.write` + `vcs(&fx).commit("add a")`, then `"add b"`), call
   `vcs(&fx).change(&ChangeOp::AbandonAll(vec![a, b]))`, assert `subjects(fx.root()).0 == "initial"`; then one
   `ChangeOp::Undo` restores `"add b"` (proving it was ONE operation). Also assert
   `ChangeOp::AbandonAll(vec![])` is `Err(VcsError::Rejected(_))`.

## Non-goals

- Do not change `ChangeOp::Abandon(String)` or its callers.
- Do not add or change any keybinding defaults (the user remaps the key in their own config).
- Do not touch squash mode, describe, or the status screen.

## VERIFY

Prefix every cargo/just command with `CARGO_TARGET_DIR=<flight path>/target`. `cargo nextest` is not installed.

1. `cargo test -p diffler-core --test jj_backend abandon` passes, including the new test.
2. `cargo test --workspace --all-features` passes.
3. `just check` passes.

Touches: crates/diffler-core/src/vcs.rs, crates/diffler-core/src/jj.rs, crates/diffler/src/app/change.rs, crates/diffler-core/tests/jj_backend.rs