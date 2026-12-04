---
id: diffler-bookmark-menu-on-the-log-262d8c95
short-id: '2'
title: Bookmark menu on the log
created-at: 2026-12-04T15:34:54+01:00
priority: 3
labels:
- feat-log-bookmarks
deps:
- blocked-by:diffler-pull-and-push-from-the-log-8f86b3a2
closed: true
closed-at: 2026-12-04T15:50:01+01:00
---
## Goal

On the log screen, `b` opens a "Bookmark" transient menu acting on the commit under the log cursor:

- `a` — **Apply existing**: a fuzzy picker of existing bookmarks; choosing one moves it onto the cursor commit
  (`jj bookmark set <name> -r <rev> --allow-backwards`).
- `n` — **New**: a text input for a name; submitting creates the bookmark on the cursor commit (same
  `jj bookmark set` call, which creates when absent).
- `D` — **Delete**: the existing branch-delete picker (`Action::BranchDelete`).

Under git (repo has an index), the two new actions show the existing `JJ_ONLY` error.

## Background (already researched; paths relative to the project root)

- No core method sets a bookmark on an arbitrary revision. `create_branch` in
  `crates/diffler-core/src/jj.rs` (`rg -n 'fn create_branch' crates/diffler-core/src`) hardcodes
  `jj bookmark create -r @ -- <name>`. The trait is in `crates/diffler-core/src/vcs.rs`
  (`rg -n 'fn create_branch' crates/diffler-core/src/vcs.rs`). `JjVcs::target(rev)` (`rg -n 'fn target\(' crates/diffler-core/src/jj.rs`)
  turns a commit id into a `change_id("…")` revset and errors if it names nothing; `self.run(&[...])` runs jj.
  `JJ_ONLY` is a const in vcs.rs (`rg -n 'pub const JJ_ONLY' crates/diffler-core/src`).
- Prefixes: `const LOG_PREFIXES: &[(&str, TransientKind)] = &[("c", TransientKind::Change)];` in
  `crates/diffler/src/keymap.rs`. `TransientKind` enum + its `name()` and `default_groups()`
  (`rg -n 'fn default_groups\(self\)' crates`) live in `crates/diffler/src/transient.rs`; each transient is a
  `const *_GROUPS: &[DefaultGroup]` of `(config key, chord, action, label)` entries, e.g. `BRANCH_GROUPS`
  (`rg -n 'const BRANCH_GROUPS' crates`). Copy how `TransientKind::Change` / `CHANGE_GROUPS` is declared and wired
  (every match on `TransientKind` must get the new variant — let the compiler list them).
- Actions: `enum Action` in keymap.rs, with `name()` (snake_case config key) and a help description; the
  `ALL`-style list (`rg -n 'Self::ChangeAbandon,' crates/diffler/src/keymap.rs` shows the list entry) must include new
  variants. Follow `ChangeAbandon` through every place it appears in keymap.rs.
- Dispatch: transient leaves call the generic `dispatch` in `crates/diffler/src/app/mod.rs`; unhandled actions
  fall through to `fn dispatch_log` in `crates/diffler/src/app/log.rs`. Add the new actions there (or as a global arm
  if cleaner). `Action::BranchDelete` is handled only in `dispatch_status` as
  `self.open_branch_list(BranchAction::Delete)`; add the same call to `dispatch_log`.
- The log cursor's commit: `change_target` in `crates/diffler/src/app/change.rs` shows the pattern —
  `log.entries.get(log.cursor)` gives `entry.oid` and `entry.short_id()`.
- Picker: `Modal::BranchList { branches, list, action: BranchAction }` and `pub enum BranchAction`
  (`Checkout`, `Delete`, `Worktree`) in app/mod.rs; `fn open_branch_list` in `crates/diffler/src/app/modal.rs` fills
  it from `self.review.vcs.branches()`; selection handling is near `fn checkout_branch` in modal.rs
  (`rg -n 'fn checkout_branch' crates`), dispatching on `BranchAction`.
- Input: `fn open_input(&mut self, title, buffer, on_submit: InputOp)` in modal.rs; `pub enum InputOp` in app/mod.rs
  has `Describe { rev, label }` as the precedent for a revision-bound input; the submit handler matches
  `InputOp::CreateBranch { checkout } =>` in modal.rs and calls `self.vcs_op(|vcs| vcs.create_branch(&name, checkout))`.

## Steps

1. **Core.** In vcs.rs's Vcs trait add
   `/// Point bookmark \`name\` at \`rev\`, creating it when absent (jj only).`
   `fn set_bookmark(&self, name: &str, rev: &str) -> Result<(), VcsError>` with a default body returning
   `Err(VcsError::Rejected(JJ_ONLY.into()))` (match the return type `create_branch` uses; if it returns
   something else, mirror that). Implement it in jj.rs:
   `self.run(&["bookmark", "set", "--allow-backwards", "-r", &self.target(rev)?, "--", name])` (adapt to `run`'s
   actual signature / return mapping as `create_branch` does).
2. **Core test** in `crates/diffler-core/tests/jj_backend.rs` near `fn create_branch_labels_the_current_change`:
   make two commits, `set_bookmark("feat", <first commit id>)`, assert the bookmark resolves to that commit
   (`vcs(&fx).resolve("feat")` or however the neighbouring tests check a bookmark); then `set_bookmark("feat", <second>)`
   moves it; then setting it back to the first also works (backwards).
3. **Actions.** Add `Action::BookmarkApply` (name `bookmark_apply`, help "move an existing bookmark here") and
   `Action::BookmarkNew` (name `bookmark_new`, help "create a bookmark here") everywhere `ChangeAbandon` appears.
4. **Transient.** Add `TransientKind::Bookmark` (name `"bookmark"`, title "Bookmark") with
   `const BOOKMARK_GROUPS` one group "Bookmark on this commit":
   `("bookmark_apply", "a", Action::BookmarkApply, "Apply an existing bookmark")`,
   `("bookmark_new", "n", Action::BookmarkNew, "New bookmark")`,
   `("branch_delete", "D", Action::BranchDelete, "Delete a bookmark")` — matching the exact tuple shape of the
   existing consts. Add `("b", TransientKind::Bookmark)` to `LOG_PREFIXES`.
5. **Picker.** Add `BranchAction::SetHere { rev: String, label: String }` (or a unit variant plus storing the rev,
   whichever compiles cleanly with the derives on `BranchAction`). Its selection handler calls
   `self.vcs_op(|vcs| vcs.set_bookmark(&name, &rev))` and an info message `format!("moved {name} to {label}")`.
   Use whatever "run a vcs op then refresh" helper the `Checkout` branch uses so the log reloads.
6. **Input.** Add `InputOp::SetBookmark { rev: String, label: String }`; on submit with a non-empty trimmed name,
   call `set_bookmark(&name, &rev)` the same way. Title: `format!("New bookmark on {label}")`.
7. **Dispatch** (`dispatch_log`): `BookmarkApply` → if `self.review.vcs.has_index()` show `JJ_ONLY` error, else
   open the branch list with `BranchAction::SetHere{rev,label}` for the cursor commit; `BookmarkNew` → same guard,
   then `open_input(...)`; `BranchDelete` → `self.open_branch_list(BranchAction::Delete)`. If
   `open_branch_list` takes only `BranchAction`, passing the rev inside the variant is enough.
8. **App test** in app/mod.rs tests near `fn branch_transient_n_creates_without_checkout` (jj fixture; see how
   `jj_fixture()` and `LoadedConfig::default()` are used in `crates/diffler/src/app/change.rs` tests): open the log
   (`key('l')` twice), move the cursor to a non-`@` commit (`key('j')`), press `b`, `n`, type a name, Enter,
   settle; assert the bookmark now points at that commit (via `app.review.vcs` or the `jj` test helper
   `jj(&root, &["log", "-r", "name", "--no-graph", "-T", "commit_id"])`).

## Non-goals

- Do not change the status screen's `b` transient, `create_branch`, or push/pull.
- No bookmark rename, no tracking/untracking remote bookmarks.

## VERIFY

Prefix every cargo/just command with `CARGO_TARGET_DIR=<flight path>/target`. `cargo nextest` is not installed.
Help-popup snapshots render from the status screen and should not change; if one does, inspect it before accepting.

1. The new core test passes: `cargo test -p diffler-core --test jj_backend bookmark`.
2. The new app test passes.
3. `cargo test --workspace --all-features` passes.
4. `just check` passes.

Touches: crates/diffler-core/src/vcs.rs, crates/diffler-core/src/jj.rs, crates/diffler-core/tests/jj_backend.rs, crates/diffler/src/keymap.rs, crates/diffler/src/transient.rs, crates/diffler/src/app/mod.rs, crates/diffler/src/app/modal.rs, crates/diffler/src/app/log.rs