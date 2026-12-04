---
id: diffler-squash-a-log-selection-directly-ec2327c9
short-id: ec
title: Squash a log selection directly
created-at: 2026-12-04T15:33:34+01:00
priority: 3
labels:
- feat-direct-squash
deps:
- blocked-by:diffler-abandon-a-log-selection-7d81cce7
closed: true
closed-at: 2026-12-04T15:40:55+01:00
---
## Goal

On the log screen, `s` (`Action::LogSquash`) must squash IMMEDIATELY, with no destination-picking step:

- **No visual selection, or a one-row selection:** squash the commit under the cursor into its parent
  (`ChangeOp::Squash(oid)`, the same op the change menu's `c s` runs).
- **A visual selection spanning two or more rows:** squash every selected commit except the oldest into the
  oldest selected commit (the "base"). Log rows are newest-first, so for `(lo, hi) = log.selection()` the base
  is row `hi` and the sources are rows `lo..hi` (exclusive of `hi`). Run
  `ChangeOp::SquashInto { from: <source oids, in row order>, into: <base oid> }`. Clear the selection
  (`log.visual_anchor = None`) before running it.

This REPLACES the current two-step squash mode (pick sources with `s`, then `<cr>` on a destination, `<esc>`
to cancel). That mode and all its state are deleted.

## Sites (all found with rg from the project root; line numbers are as of filing)

- `crates/diffler/src/app/log.rs`:
  - `pub squash_from: Option<Vec<String>>,` (field on the log view, ~line 38) and `squash_from: None,` in its
    constructor (~line 58) — delete both.
  - Two reset lines `log.squash_from = None;` (~lines 161 and 211, next to `log.visual_anchor = None;`) — delete.
  - `fn dispatch_log`: the `if action == Action::LogSquash { self.start_log_squash(); return; }` block stays, and
    the `if action == Action::Open { if self.log...is_some_and(|log| log.squash_from.is_some()) { self.finish_log_squash(); return; } self.open_log_selection(); return; }`
    block becomes simply `if action == Action::Open { self.open_log_selection(); return; }`.
  - `fn start_log_squash` (`rg -n 'fn start_log_squash' crates`): rewrite its body per Goal. Keep the leading
    `if self.review.vcs.has_index() { self.error(diffler_core::vcs::JJ_ONLY); return; }` guard. Read the
    selection the way it does now: `log.selection()` returns `Option<(usize, usize)>` (top, bottom). Look up oids with
    `log.entries.get(row).map(|entry| entry.oid.clone())`. Run the op with
    `self.run_change(&op, done_message)` (same helper `finish_log_squash` uses); done messages:
    `format!("squashed {} into its parent", entry.short_id())` for one commit, `format!("squashed {n} commits into {}", base_short_id)` for a range.
    Mind the borrow: collect what you need from `self.log` into locals before calling `self.run_change`.
  - `fn finish_log_squash` and `pub(super) fn cancel_log_squash` — delete both.
- `crates/diffler/src/app/mod.rs`, `fn handle_key`: delete the line
  `if key.code == KeyCode::Esc && self.screen() == Screen::Log && self.cancel_log_squash() { return Flow::Continue; }`
  (`rg -n 'cancel_log_squash' crates`).
- `crates/diffler/src/keymap.rs`: the help text `Self::LogSquash => "Squash: pick sources, then <cr> on the destination",`
  becomes `Self::LogSquash => "squash into the parent, or a selection into its oldest commit",`.
  Keep `("s", Action::LogSquash)` and the action name `log_squash`.
- `crates/diffler/src/app/change.rs` `mod tests`: tests
  `squash_mode_in_the_log_squashes_the_source_into_the_destination` and
  `esc_cancels_a_pending_squash_and_changes_nothing` exercise the deleted mode. Replace them with:
  1. `s_squashes_the_log_cursor_into_its_parent`: fixture with commits `first`, `second` (same setup as the
     existing test: `jj_fixture()`, write+`jj commit` twice, `App::new(fixture.review(), LoadedConfig::default())`,
     `key('l')` twice to open the log). Rows are `@, second, first`. Press `j` (cursor on `second`), `s`,
     `app.settle_refresh()`. Assert `second` is gone from `log_subjects(&app)` and `first` is still there.
  2. `s_squashes_a_selection_into_its_oldest_commit`: commits `first`, `second`, `third`. Rows
     `@, third, second, first`. Press `j` (third), `V` (start selection), `j`, `j` (to first), `s`,
     `settle_refresh()`. Assert neither `third` nor `second` remains as a subject, and the oldest commit survives
     — its subject may now be the joined description (`SquashInto` joins descriptions as
     "first\n\nthird\n\nsecond" or similar), so assert some subject `starts_with("first")`. Also assert
     `app.log.as_ref().unwrap().visual_anchor.is_none()`.
  If `visual_anchor` is not accessible from that test module, assert via whatever accessor the other log tests
  use, or drop that one assertion.
- Any snapshot of the help screen or keymap listing that contains the old LogSquash text will change; accept
  only that text change (`INSTA_UPDATE=always` rerun, then check the `.snap` diff touches only that line).

## Non-goals

- Do not change `ChangeOp`, `crates/diffler-core`, or `squash_into` in jj.rs.
- Do not touch the change menu's abandon arm (another change edits it).
- Do not change key defaults other than the help text.

## VERIFY

Prefix every cargo/just command with `CARGO_TARGET_DIR=<flight path>/target`. `cargo nextest` is not installed.

1. `cargo test -p diffler --lib s_squashes` passes (both new tests).
2. `rg -n 'squash_from|cancel_log_squash|finish_log_squash' crates` prints nothing.
3. `cargo test --workspace --all-features` passes.
4. `just check` passes.

Touches: crates/diffler/src/app/log.rs, crates/diffler/src/app/mod.rs, crates/diffler/src/keymap.rs, crates/diffler/src/app/change.rs