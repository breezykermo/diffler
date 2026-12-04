---
id: diffler-jjx-exclude-path-prefixes-3b59e2ac
short-id: '3'
title: jjx.exclude path prefixes
created-at: 2026-12-04T12:09:06+01:00
priority: 2
labels:
- feat-diffler-jj-home
deps:
- blocked-by:diffler-secondary-jj-workspaces-a464b921
closed: true
closed-at: 2026-12-04T12:27:10+01:00
---
## Goal

In a jj repo, diffler hides files under the path prefixes listed in the repo's `jjx.exclude` jj config key from every diff it shows (working copy, commit, range, tree diffs). The operator keeps committed build output (e.g. `rookery/build`) in some repos and hides it from review this way in their other jj tools; diffler is replacing those tools.

## Background (already researched — do not re-derive)

- `jjx.exclude` is a user-invented jj config key, set per repo with e.g.
  `jj config set --repo jjx.exclude '["rookery/build", "dist"]'`.
  Verified with jj 0.47.1: `jj config get jjx.exclude` prints exactly `["rookery/build", "dist"]` — valid JSON. A plain string value prints raw without quotes, e.g. `rookery/build`. When unset, the command exits non-zero.
- The format is **repo-relative path prefixes**, not jj filesets. A file is excluded when its path equals a prefix or starts with `<prefix>/`.
- `diffler-core` already depends on `serde_json` (see `crates/diffler-core/Cargo.toml`); no new crate is needed.
- Every jj diff passes through five thin wrappers in `impl Vcs for JjVcs` in `crates/diffler-core/src/jj.rs`. Anchor: `rg -n 'fn working_tree_diff\(&self\) -> Result<DiffModel, VcsError>' crates/diffler-core/src/jj.rs` (one hit, ~line 545); the next four (`tree_to_workdir_diff`, `commit_diff`, `range_diff`, `tree_diff`) follow it, each a one-line delegation to `self.git.*`. `status()` builds on `working_tree_diff()`, so it is covered.
- `DiffModel` (`crates/diffler-core/src/model.rs`) is `pub struct DiffModel { pub files: Vec<FileDiff> }`; `FileDiff` has `pub path: String`.
- `JjVcs` struct and constructor: `pub fn open_with_settings(root: &Path, settings: &DiffSettings)` in `jj.rs` (~line 46), which builds `Self { git, root, colocated, view, base_known }`. `fn run(&self, args: &[&str])` runs a jj command from the root and returns `Err` on a non-zero exit.

## Steps

1. Add a field `exclude: Vec<String>` to `JjVcs`. In `open_with_settings`, construct `Self` with an empty list, then set `vcs.exclude = vcs.read_exclude();` before returning.
2. `fn read_exclude(&self) -> Vec<String>`: `self.run(&["config", "get", "jjx.exclude"])`; on `Err` return empty. Pass the trimmed output to a free fn `parse_exclude(raw: &str) -> Vec<String>`: if it starts with `[`, `serde_json::from_str::<Vec<String>>` (on parse failure return empty); else a single entry. In both cases trim each entry, strip trailing `/`, drop empties.
3. Free fn `excluded(path: &str, prefixes: &[String]) -> bool` (equal or `starts_with(format!("{p}/"))`), and `fn without_excluded(&self, mut model: DiffModel) -> DiffModel` that `retain`s files not excluded (early-return when `self.exclude` is empty).
4. Wrap the five diff methods: e.g. `Ok(self.without_excluded(self.git.commit_diff(oid)?))`.
5. Unit tests in `jj.rs`'s test module for `parse_exclude` (JSON array, plain string, trailing slash, garbage → empty) and `excluded` (`rookery/build/x.js` excluded; `rookery/builder.rs` NOT excluded; `rookery/build` itself excluded).
6. Integration test in `crates/diffler-core/tests/jj_backend.rs`: `fx.jj(&["config", "set", "--repo", "jjx.exclude", r#"["gen"]"#])`, write `gen/a.txt` and `src/b.txt`, open `JjVcs::open(fx.root())`, assert `working_tree_diff()` lists `src/b.txt` and not `gen/a.txt`.
7. One sentence in `docs/architecture/jj.md` describing `jjx.exclude` and its prefix format.

## Non-goals

- Do not support jj fileset syntax (`root:"x"`, `~`, globs). Prefixes only.
- Do not filter in the git backend or in a git (non-jj) repo.
- Do not add a diffler config key for this; the jj repo config is the single source.
- Do not filter the status screen's commit lists or the log — diffs only.

## VERIFY

- `just check` passes.
- `cargo nextest run -p diffler-core exclude` passes (unit + integration tests).
- `just test` passes.

Touches: crates/diffler-core/src/jj.rs, crates/diffler-core/tests/jj_backend.rs, docs/architecture/jj.md