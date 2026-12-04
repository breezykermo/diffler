---
id: diffler-secondary-jj-workspaces-a464b921
short-id: a
title: Secondary jj workspaces
created-at: 2026-12-04T12:09:06+01:00
priority: 3
labels:
- feat-diffler-jj-home
deps:
- blocked-by:diffler-log-squash-mode-6ee0d89b
closed: true
closed-at: 2026-12-04T12:23:25+01:00
---
## Goal

diffler opens in a secondary jj workspace (one made by `jj workspace add`) instead of refusing, and its live refresh notices jj operations there. The operator runs many concurrent agent checkouts as secondary jj workspaces and wants diffler to work in all of them.

## Background (already researched — do not re-derive)

- The refusal is in `fn store_git_dir(root: &Path)` in `crates/diffler-core/src/jj.rs`. Anchor: `rg -n 'secondary workspaces aren.t supported yet' crates` (one hit, ~line 329; this text is what you delete). The function then does `root.join(".jj/repo/store")`, reads `git_target` there, and returns `store.join(target.trim())`.
- Verified with jj 0.47.1: in a secondary workspace `.jj/repo` is a **file** whose content is a path to the main repo's `.jj/repo` directory, written **relative to the secondary workspace's `.jj/` directory** — e.g. `../../main/.jj/repo`. An absolute path must also work (`Path::join` with an absolute path replaces, so `root.join(".jj").join(content.trim())` covers both).
- Only the non-colocated branch reaches `store_git_dir`: `JjVcs::open_with_settings` uses git directly when `root.join(".git").exists()`. A secondary workspace never has its own `.git`, so it always takes the store branch — including secondaries of a colocated repo, whose store `git_target` points back at the main checkout's `.git`. That resolves correctly once the repo dir is followed.
- All jj CLI calls run with the workspace root as cwd (`fn run`), so `@` already means this workspace's working copy. Repo discovery in `crates/diffler-core/src/repo.rs` checks `.jj` is a dir, which holds in a secondary workspace.
- Watcher: `crates/diffler/src/watch.rs`. `fn relevant(path, repo_root, git_dir)` treats `<root>/.jj/repo/op_heads` as the jj signal (anchor `rg -n 'rel.starts_with\(".jj/repo/op_heads"\)' crates`). The watcher watches `repo_root` recursively, plus `git_dir` when it lies outside the root. In a secondary workspace `op_heads` lives in the main repo, outside both, so external jj operations (e.g. `jj describe` from another terminal) are missed unless they also touch the git store.
- Existing test to invert: `fn a_secondary_workspace_names_the_main_one` in `crates/diffler-core/tests/jj_backend.rs` (`rg -n 'fn a_secondary_workspace_names_the_main_one' crates`). It adds a workspace with `fx.jj(&["workspace","add","--name=second", <path>])` and asserts `JjVcs::open` returns `VcsError::Rejected`.

## Steps

1. In `jj.rs` add `pub fn jj_repo_dir(root: &Path) -> Result<PathBuf, VcsError>`: if `root/.jj/repo` is a file, read it, trim, return `root.join(".jj").join(content)`; otherwise return `root.join(".jj/repo")`. Export it the way other public items of `jj.rs` are exported from `diffler-core` (check `crates/diffler-core/src/lib.rs`).
2. Rewrite `store_git_dir` to use `jj_repo_dir(root)?.join("store")` and delete the refusal.
3. Replace the test `a_secondary_workspace_names_the_main_one` with `a_secondary_workspace_opens_on_its_own_working_copy`: add the `second` workspace, write a file only in it (`std::fs::write(workspace.join("only-here.txt"), ...)`), open `JjVcs::open(&workspace)`, assert it is `Ok`, and assert `working_tree_diff()` lists `only-here.txt` (and does not list files only written in the main workspace).
4. Watcher: where the watcher is spawned (`rg -n 'fn spawn_watcher' crates/diffler/src/watch.rs`), if `diffler_core::jj::jj_repo_dir(repo_root)` resolves to a directory outside `repo_root`, also watch `<that>/op_heads` recursively, and make `relevant` return true for any path under it. Thread the extra path through as an `Option<PathBuf>` parameter; update the existing `relevant_in` test helper to pass `None`.
5. Unit test in `watch.rs`'s tests: with an external op_heads dir supplied, a path under it is relevant and a path under its sibling `op_store` is not.
6. In `docs/architecture/jj.md`, replace the sentence that says a secondary workspace is refused (`rg -n 'is refused with a message naming the main one' docs`) with one saying diffler follows the `.jj/repo` pointer and watches the main repo's `op_heads`.

## Non-goals

- Do not change the colocated (`.git` present) branch of `open_with_settings`.
- Do not change the debounce, the fallback poll, or what else the watcher filters.
- Do not add workspace switching UI.

## VERIFY

- `just check` passes.
- `cargo nextest run -p diffler-core --test jj_backend secondary_workspace` passes.
- `cargo nextest run -p diffler watch` passes.
- `just test` passes.

Touches: crates/diffler-core/src/jj.rs, crates/diffler-core/src/lib.rs, crates/diffler-core/tests/jj_backend.rs, crates/diffler/src/watch.rs, crates/diffler/src/workspace.rs, docs/architecture/jj.md