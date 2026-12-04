---
id: diffler-log-squash-mode-6ee0d89b
short-id: '6'
title: Log squash mode
created-at: 2026-12-04T12:09:06+01:00
priority: 4
labels:
- feat-diffler-jj-home
deps:
- blocked-by:diffler-jj-native-log-with-workspace-labels-0c8ed002
closed: true
closed-at: 2026-12-04T12:19:19+01:00
---
## Goal

On diffler's log screen in a jj repo, `s` starts a squash: the commit under the cursor — or every commit in an active `V` selection — becomes the source. The user then moves the cursor to a destination commit and presses `<cr>`, which runs `jj squash --from <source> [--from <source>…] --into <destination>`. `<esc>` cancels. This reproduces jj.nvim's log `s` squash mode, which the operator uses daily and wants to keep after switching to diffler.

## Background (already researched — do not re-derive)

- Squash into the parent already exists end to end; copy its shape:
  - `ChangeOp` enum in `crates/diffler-core/src/vcs.rs` — anchor `rg -n 'Squash\(String\),' crates` (one hit). Variants: New, Edit, Describe, Squash, Abandon, Undo, Redo. The trait method is `Vcs::change(&self, op: &ChangeOp)`; the git backend refuses all of them with `JJ_ONLY`.
  - `JjVcs::change` in `crates/diffler-core/src/jj.rs` — anchor `rg -n 'ChangeOp::Squash\(rev\) => self.squash\(rev\)' crates`.
  - `fn squash(&self, rev: &str)` in `jj.rs` (~line 271): resolves with `self.target(rev)?`, reads both descriptions with `self.query(.., "description", Some(1))`, and when both are non-empty passes `--message=<dest>\n\n<src>` so jj never opens an editor (diffler forbids an editor; see `fn run`). Keep that rule for the new op: if the destination and at least one source have descriptions, pass `--message=` with the destination's description followed by each non-empty source description, separated by blank lines; otherwise pass no message.
  - `fn target(&self, rev: &str)` turns an oid into a quoted change id; use it for every source and the destination.
  - App side: `App::run_change(&ChangeOp, "<status text>")` in `crates/diffler/src/app/change.rs` (`rg -n 'pub\(super\) fn run_change' crates`) runs the op on the worker and refreshes.
- jj 0.47.1 `jj squash` accepts repeatable `-f/--from <REVSETS>` and one `-t/--into <REVSET>`, plus `-m/--message`.
- Log screen state: `LogView` in `crates/diffler/src/app/log.rs` (fields include `entries: Vec<LogEntry>`, `cursor`, `visual_anchor: Option<usize>`). The `V` selection is the `RowSelect` trait in `crates/diffler/src/app/rowsel.rs`: `selection()` returns the inclusive `(lo, hi)` row span, or `None`. Rows are newest-first; `entries[i].oid` is the commit.
- Log dispatch: `fn dispatch_log(&mut self, action: Action)` in `app/log.rs` (`rg -n 'pub\(super\) fn dispatch_log' crates`). `<cr>` is `Action::Open`, handled by `fn open_log_selection` (`rg -n 'fn open_log_selection' crates`). Unknown actions fall to the `other => { self.info(... "does nothing on this screen") }` arm.
- Log keys: `const LOG_DEFAULTS` in `crates/diffler/src/keymap.rs` (`rg -n 'const LOG_DEFAULTS' crates`). `s` is unbound there. An `Action` needs: a variant in `enum Action`, a snake_case name in `Action::name` (see `"change_describe"`), a help string (see where `ChangeDescribe` gets its help text, ~line 414), and an entry in `Action::ALL`. User config can then rebind it via `[keys.log]`.
- How `<esc>` clears the `V` selection on the log today: find it with `rg -n 'visual_anchor = None' crates/diffler/src/app/log.rs` and the global escape handling in `crates/diffler/src/app/mod.rs` (`rg -n 'Esc' crates/diffler/src/app/mod.rs`). Cancel the pending squash in the same place the selection is dropped.

## Steps

1. Core: add `ChangeOp::SquashInto { from: Vec<String>, into: String }` in `vcs.rs`. In `JjVcs::change` route it to a new `fn squash_into(&self, from: &[String], into: &str)` in `jj.rs` that builds `["squash", "--from=<t1>", "--from=<t2>", …, "--into=<dest>"]` (+ optional `--message=` per the rule above). Reject an empty `from`, and reject `into` appearing in `from`, with `VcsError::Rejected` and a one-line message.
2. Add a jj_backend integration test in `crates/diffler-core/tests/jj_backend.rs` next to `fn squash_keeps_both_descriptions`: three stacked described commits A ← B ← C; squash `from=[C]` into `A`; assert C's file content is now in A's tree (via a `jj file show -r <A> <file>` through `fx.jj`) and A's description contains both descriptions. A second test: two sources at once.
3. App: add `pub squash_from: Option<Vec<String>>` (full oids) to `LogView`, initialised to `None` in `LogView::new`, and cleared whenever the log reloads its entries (the same places `log.visual_anchor = None` is set on reload).
4. Keymap: add `Action::LogSquash` named `"log_squash"`, help text `"Squash: pick sources, then <cr> on the destination"`, add it to `Action::ALL`, and bind `("s", Action::LogSquash)` in `LOG_DEFAULTS`.
5. In `dispatch_log`, handle `Action::LogSquash`: in a non-jj repo show the same refusal the change menu uses (`rg -n 'JJ_ONLY' crates/diffler/src`); otherwise collect sources = oids of the `V` selection rows (or the cursor row), store them in `squash_from`, drop the `V` anchor, and `self.info(format!("squash {n} commit(s): move to the destination, <cr> to squash, <esc> to cancel"))`. Pressing `s` again while pending replaces the sources.
6. In `dispatch_log`, make `Action::Open` check `squash_from` first: if `Some`, take it, read the cursor entry's oid as destination, and call `self.run_change(&ChangeOp::SquashInto { from, into }, "squashed")`. Otherwise behave exactly as today.
7. `<esc>` with a pending squash clears `squash_from` and shows `"squash cancelled"`.
8. App test in `crates/diffler/src/app/change.rs` (pattern: `fn abandon_from_the_log_asks_then_drops_the_commit_under_the_cursor`): open the log in a jj fixture, press `s` on one row, move, press `<cr>`, assert the source commit is gone from the refreshed log. Plus a test that `<esc>` cancels (no commit changed).
9. Document `s` in the log key list of `README.md` if the log keys are listed there (`rg -n 'Squash' README.md`), and the `[keys.log]` block of `docs/config.example.toml` (`rg -n '\[keys.log\]' docs/config.example.toml`) as a commented `# log_squash = "s"` line.

## Non-goals

- No interactive squash (`jj squash -i`) and no "ignore immutability" variant.
- No new row highlighting for the pending sources; the status message is the indicator.
- Do not change the existing `C s` / `c s` squash-into-parent (`ChangeOp::Squash`) behaviour.
- Do not touch the git backend beyond the `JJ_ONLY` refusal it already gives every `ChangeOp`.

## VERIFY

- `just check` passes.
- `cargo nextest run -p diffler-core --test jj_backend squash` passes, including the two new tests.
- `cargo nextest run -p diffler log` and the new app tests pass.
- `just test` passes.

Touches: crates/diffler-core/src/vcs.rs, crates/diffler-core/src/jj.rs, crates/diffler-core/tests/jj_backend.rs, crates/diffler/src/keymap.rs, crates/diffler/src/app/log.rs, crates/diffler/src/app/change.rs, crates/diffler/src/app/mod.rs, README.md, docs/config.example.toml