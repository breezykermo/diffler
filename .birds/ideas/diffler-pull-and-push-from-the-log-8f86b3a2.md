---
id: diffler-pull-and-push-from-the-log-8f86b3a2
short-id: '8'
title: Pull and push from the log
created-at: 2026-12-04T15:34:54+01:00
priority: 3
labels:
- feat-log-pull-push
deps:
- blocked-by:diffler-squash-a-log-selection-directly-ec2327c9
closed: true
closed-at: 2026-12-04T15:45:06+01:00
---
## Goal

On the log screen, `p` pulls and `P` pushes, as single keys (no menu), reusing the exact same `App::pull` and
`App::push` the status screen's `p p` / `P p` transient leaves already run.

## Background (already researched)

- Status dispatches them in `crates/diffler/src/app/status.rs`, `fn dispatch_status`:
  `Action::Push => self.push()` and `Action::Pull => self.pull()` (`rg -n 'Action::Pull => self.pull\(\)' crates`).
  `App::push` / `App::pull` live in `crates/diffler/src/app/network.rs` and are not tied to Status. Under jj,
  pull fetches the nearest bookmark's remote and rebases `@`'s branch onto it; push pushes the bookmark nearest
  `@` (or has jj name the parent change). Do not change those semantics.
- The log keymap is `const LOG_DEFAULTS` in `crates/diffler/src/keymap.rs` (`rg -n 'const LOG_DEFAULTS' crates`).
  It has no `p` or `P` binding today, and `const LOG_PREFIXES` only has `c`.
- Log actions not handled globally reach `fn dispatch_log` in `crates/diffler/src/app/log.rs`
  (`rg -n 'pub\(super\) fn dispatch_log' crates`), whose catch-all arm prints "does nothing on this screen"
  (`rg -n 'does nothing on this screen' crates/diffler/src/app/log.rs`).

## Steps

1. In `LOG_DEFAULTS`, add `("p", Action::Pull),` and `("P", Action::Push),` (e.g. after `("y", Action::Yank),`).
2. In `dispatch_log`, route `Action::Pull` to `self.pull()` and `Action::Push` to `self.push()` before the
   catch-all. Look at how `dispatch_log` is structured (early `if action == ...` returns, then a `match`) and
   follow the same shape. Check the exact method names/visibility with
   `rg -n 'fn push\(|fn pull\(' crates/diffler/src/app/network.rs`.
3. Add a keymap unit test in `keymap.rs` `mod tests` asserting the Log context resolves `p` to
   `Action::Pull` and `P` to `Action::Push` (copy the shape of an existing resolve test such as
   `status_prefixes_open_transients`, but for `Context::Log` and `Resolved::Action`).

## Non-goals

- No new transient/menu for push or pull, no PushSetUpstream binding on the log.
- Do not change `network.rs`, `diffler-core`, or the status screen.

## VERIFY

Prefix every cargo/just command with `CARGO_TARGET_DIR=<flight path>/target`. `cargo nextest` is not installed.

1. The new keymap test passes: `cargo test -p diffler --lib keymap`.
2. `cargo test --workspace --all-features` passes (notably `defaults_remain_conflict_free_under_stricter_check`).
3. `just check` passes.

Touches: crates/diffler/src/keymap.rs, crates/diffler/src/app/log.rs