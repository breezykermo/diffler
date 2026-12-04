---
id: diffler-jj-native-log-with-workspace-labels-0c8ed002
short-id: '0'
title: jj-native log with workspace labels
created-at: 2026-12-04T12:09:06+01:00
priority: 4
labels:
- feat-diffler-jj-home
deps: []
closed: true
closed-at: 2026-12-04T12:15:14+01:00
---
## Goal

In a jj repo, diffler's log (the `l l` / `l b` screen, and the status screen's "Recent commits" section, which reads the same method) lists the commits jj itself would show in `jj log`, plus every jj workspace's working-copy commit, with each workspace's `name@` shown as a ref label on its row. Today the jj backend walks git history from HEAD with libgit2, so other workspaces' working copies and jj's own log revset never appear.

The operator wants diffler's log to replace the jj.nvim log view as their home screen, so the rows must match what `jj log` shows.

## Background (already researched — do not re-derive)

- `JjVcs::log` delegates to a git2 revwalk. Anchor (one hit):
  `rg -n 'self.git.log_from(limit, all_branches, &tips)' crates`
  → `crates/diffler-core/src/jj.rs` ~line 611, inside `fn log(&self, limit: usize, all_branches: bool)` in `impl Vcs for JjVcs`. It then calls `self.decorated(entries)` (`fn decorated(&self, mut entries: Vec<LogEntry>)`, ~line 145) to attach change ids and fix up refs.
- `LogEntry` (`rg -n 'pub struct LogEntry' crates` → `crates/diffler-core/src/vcs.rs` ~line 46) has fields `oid`, `oid7`, `refs: Vec<String>`, `parents: Vec<String>` (full oids, first parent first), `subject`, `author`, `time_unix: i64`, `change_id: Option<String>`.
- `JjVcs` already has the helpers you need, all in `jj.rs`:
  - `fn query(&self, revset: &str, template: &str, limit: Option<usize>)` runs `jj log --no-graph --ignore-working-copy --revisions=<revset> --template=<t> [--limit=n]`.
  - `fn run(&self, args: &[&str])` runs any jj command from the repo root.
  - `fn line_template(fields: &[&str])` joins template fields with `FIELD_SEPARATOR` and ends each commit with a newline; `fn list_template(list: &str)` joins a list with `LIST_SEPARATOR`; `fn split_list(list: &str)` splits it back; `fn real_remotes(list)` drops the `@git` mirror entries. Look at `fn read_change_ids` (~line 111) and `fn parse_state` for the parsing style to copy.
  - `const NO_DESCRIPTION` is what `decorated` substitutes for an empty subject — keep doing that.
- Verified against jj 0.47.1: this template works and `working_copies` prints space-separated names such as `default@ side@` (empty string for a commit no workspace has checked out):
  `commit_id`, `change_id.short(8)`, `parents.map(|c| c.commit_id())`, `description.first_line()`, `author.name()`, `committer.timestamp().format("%s")`, `local_bookmarks.map(|b| b.name())`, `remote_bookmarks.map(|b| b.name() ++ "@" ++ b.remote())`, `working_copies`.
- `jj config get revsets.log` prints the user's log revset (the operator's own config sets it to `::`). It exits non-zero when unset. jj's built-in default is `present(@) | ancestors(immutable_heads().., 2) | present(trunk())`.
- jj's log includes the root commit (`0000…`, change id `zzzzzzzz`), which has no git commit. Exclude it with `~ root()` in the revset.
- The graph is built by `loggraph::layout(&entries, head)` (`crates/diffler-core/src/loggraph.rs`, `pub fn layout`). Its doc comment says `entries` must list a commit before its parents — `jj log` output already is in that order. A jj revset can skip commits, so an entry's parent may be absent from the list; the layout was written for a contiguous git walk.
- Callers: `App::load_log` in `crates/diffler/src/app/log.rs` (`rg -n 'self.review.vcs.log(LOG_LIMIT, all_branches)' crates`) and `commit_lists` in `crates/diffler-core/src/vcs.rs` (`rg -n 'let mut recent = vcs.log(recent_limit' crates`). Neither needs to change.

## Steps

1. In `jj.rs`, add a private `fn log_revset(&self, all_branches: bool) -> String`:
   - base = trimmed output of `self.run(&["config", "get", "revsets.log"])`, or the jj default string above if that errors or is empty;
   - `all_branches == false` → `(<base>) | working_copies()`;
   - `all_branches == true` → `(<base>) | ::(bookmarks() | remote_bookmarks() | working_copies())`;
   - wrap the whole thing as `(<that>) ~ root()`.
2. Add a `const LOG_FIELDS`-style template built with `line_template(&[...])` from the fields listed above (use `list_template(...)` for the three lists; `working_copies` is already a string — split it on whitespace when parsing).
3. Add a free fn `parse_log(out: &str) -> Vec<LogEntry>` next to `parse_state`: one entry per line; `oid7` = first 7 chars of the oid; `refs` = working-copy names (e.g. `side@`), then local bookmarks, then remote bookmarks passed through `real_remotes`; `time_unix` parsed with `unwrap_or_default()`; `change_id = Some(..)`; empty subject → `NO_DESCRIPTION`. Lines with the wrong field count are skipped (same `let ... else { continue; }` pattern as `parse_state`).
4. After parsing, drop from each entry's `parents` any oid that is not itself an entry in the result (collect the oids into a `HashSet` first). This keeps the graph from drawing lanes to commits that are not listed — the lightest way to make a gappy revset safe for `loggraph::layout`.
5. Rewrite `JjVcs::log` to: `self.ensure_base()?;` then `self.query(&self.log_revset(all_branches), LOG_TEMPLATE, Some(limit))` → `parse_log`. Do not call `self.git.log_from` or `self.decorated` from `log` any more. Leave `decorated` in place — `commits_between` and `unpushed` still use it.
6. Add a unit test for `parse_log` in `jj.rs`'s `#[cfg(test)] mod tests` covering: working-copy names land in `refs`, `@git` remote dropped, a parent not in the list is removed, empty description becomes `NO_DESCRIPTION`.
7. Add an integration test in `crates/diffler-core/tests/jj_backend.rs` (fixture: `JjStoreFixture::new()`, `fx.jj(&[...])`, `fx.root()`; see `fn worktrees_list_jj_workspaces_and_forget_one_by_name` for a test that adds a workspace): add a second workspace named `second`, open `JjVcs::open(fx.root())`, call `.log(50, false)`, and assert some entry's `refs` contains `"second@"` and some entry's `refs` contains `"default@"`. Note the fixture isolates the developer's jj config, so `revsets.log` is jj's default there.
8. Run the suite. `fn a_repo_without_git_lists_jj_bookmarks_in_branches_and_the_log` (`crates/diffler/src/app/status.rs`) and the jj status-screen snapshot tests in `crates/diffler/src/ui/status.rs` (`status_screen_in_a_jj_repo_folds_into_one_working_copy_section`) are the likeliest to change. Fix assertions that encoded the old git-walk order; if an insta snapshot changes, read the `.snap.new` and accept it (`just snap-accept`) only if the difference is the log/recent rows now carrying `default@` labels or jj ordering.
9. Update the log paragraph in `docs/architecture/jj.md` (`rg -n 'Screen::Log|log_from' docs/architecture/jj.md` — if no hit, add one sentence under the section describing jj reads) to say the jj log comes from `revsets.log | working_copies()` via `jj log`, not a git walk.

## Non-goals

- Do not change `GitVcs::log_from`, `loggraph.rs`, or the git backend.
- Do not draw jj's `~` elision marker or add any new rendering; the `name@` labels ride in the existing `refs` column.
- Do not change which commit the graph accents as HEAD (`load_log` resolves `"HEAD"`); leave it.
- Do not add squash, describe, or keybinding changes — other birds cover those.
- Do not make the revset configurable in diffler's own config; `revsets.log` is the knob.

## VERIFY

- `just check` passes.
- `cargo nextest run -p diffler-core parse_log` and the new jj_backend test pass (`cargo nextest run -p diffler-core --test jj_backend`).
- `just test` passes.

Touches: crates/diffler-core/src/jj.rs, crates/diffler-core/tests/jj_backend.rs, crates/diffler/src/app/status.rs, crates/diffler/src/ui/status.rs, docs/architecture/jj.md