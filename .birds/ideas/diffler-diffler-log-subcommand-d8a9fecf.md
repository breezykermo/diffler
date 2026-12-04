---
id: diffler-diffler-log-subcommand-d8a9fecf
short-id: d8
title: diffler log subcommand
created-at: 2026-12-04T12:09:06+01:00
priority: 3
labels:
- feat-diffler-jj-home
deps: []
closed: true
closed-at: 2026-12-04T12:15:07+01:00
---
## Goal

`diffler log` starts the TUI already on the log screen (the screen `l l` opens), so the operator's shell alias can make the commit log their home view. `q` from there falls back to the status screen exactly as it does today after `l l`.

## Background (already researched — do not re-derive)

- CLI lives in `crates/diffler/src/main.rs`. Subcommands are the `enum Command` (`rg -n 'enum Command \{' crates` — one hit): `Config`, `Pr`, `Open`, `Stats`, `Comments`.
- In `fn main`, after `let mut app = App::new(review, loaded);` (`rg -n 'let mut app = App::new\(review, loaded\);' crates` — one hit) the code handles `Command::Comments`, then calls `launch_target(&app, command, &root)` and `app.focus_at_launch(target)`, then `ratatui::init()`.
- `async fn launch_target(...)` has an exhaustive `match command? { ... }`; its last arm is `Command::Config { .. } | Command::Stats | Command::Comments => None,` — the new variant must be added there.
- `App::open_log(&mut self, all_branches: bool)` in `crates/diffler/src/app/log.rs` (`rg -n 'pub\(crate\) fn open_log' crates`) is exactly what `l l` (false) and `l b` (true) call.
- CLI parse tests live at the bottom of `main.rs` (`rg -n 'Some\(Command::Stats\)' crates/diffler/src/main.rs` shows one in a test asserting `cli.command`).

## Steps

1. Add to `enum Command`:
   ```rust
   /// Open on the commit log instead of the status screen
   Log {
       /// Walk every branch (bookmark), like `l b`
       #[arg(long)]
       all: bool,
   },
   ```
2. In `launch_target`'s final arm, add `Command::Log { .. }` to the `=> None` alternatives.
3. In `main`, keep `command` available for this check (it is moved into `launch_target`; take a `let open_log = match &command { Some(Command::Log { all }) => Some(*all), _ => None };` before that call), and after the `focus_at_launch` block and before `ratatui::init()` call `if let Some(all) = open_log { app.open_log(all); }`.
4. Add a parse test beside the existing `Command::Stats` one asserting `diffler log` parses to `Command::Log { all: false }` and `diffler log --all` to `Command::Log { all: true }`.

## Non-goals

- Do not change what `q` does on the log or make the log the default with no subcommand.
- Do not add a config key for the start screen.
- Do not touch `app/log.rs` beyond calling `open_log`.
- Do not edit `README.md` (another bird is editing it concurrently); clap's `--help` documents the subcommand.

## VERIFY

- `just check` passes.
- `cargo nextest run -p diffler main` (the new parse test) passes.
- `just test` passes.
- Manual, optional: `cargo run -p diffler -- log` inside this repo opens on the log screen.

Touches: crates/diffler/src/main.rs