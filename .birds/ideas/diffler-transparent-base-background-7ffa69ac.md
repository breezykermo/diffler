---
id: diffler-transparent-base-background-7ffa69ac
short-id: '7'
title: Transparent base background
created-at: 2026-12-04T15:08:43+01:00
priority: 3
labels:
- feat-transparent-bg
deps: []
closed: true
closed-at: 2026-12-04T15:12:28+01:00
---
## Goal

Add a config flag `ui.transparent_bg` (default `false`). When it is `true`, every
cell diffler draws with the theme's base background (`theme.bg`) is emitted with
`Color::Reset` instead, so a translucent terminal (ghostty with background
opacity) shows through. Diff tints, the cursor line, panels, popups and chips keep
their solid colours, because their backgrounds are not equal to `theme.bg`.

## Why this approach (already decided, do not revisit)

diffler paints `theme.bg` as an explicit `Color::Rgb` at ~200 call sites, and
`theme.bg` is also used as a blend base (`crate::theme::blend(theme.bg, ...)`,
`readable_on(..., theme.bg)`, `golden_color(..., theme.bg)`), so `theme.bg`
itself must stay a real RGB colour. Do NOT change `Theme`, theme parsing, or any
of those call sites. Instead, post-process the frame buffer once, at the end of
the top-level draw function.

## Steps

1. **Config field.** In `crates/diffler/src/config.rs`:
   - Find `pub struct UiConfig` (`rg -n 'pub struct UiConfig' crates/diffler/src`, one hit). Add a field
     after `pub avatars: bool,`:
     `/// Let a translucent terminal show through the base background.` then
     `pub transparent_bg: bool,`
   - In `impl Default for UiConfig` (same file, just below), add `transparent_bg: false,` after `avatars: true,`.
   - Find `struct PartialUi` (`rg -n 'struct PartialUi' crates/diffler/src`). Add `transparent_bg: Option<bool>,`
     after `avatars: Option<bool>,`.
   - Find the `set(` call for avatars (`rg -n '"ui.avatars",' crates/diffler/src/config.rs` — two hits: the
     `set(` call and the `SCALAR_KEYS` array). Copy the avatars `set(...)` block directly below it for
     `layer.ui.transparent_bg`, `&mut config.ui.transparent_bg`, `"ui.transparent_bg"`.
   - In `const SCALAR_KEYS: [&str; 23]`, add `"ui.transparent_bg",` after `"ui.avatars",` and change
     the length `23` to `24`.
   - If a config test enumerates every UI key or snapshots `--dump` output, update it to include the new key
     (run the tests in VERIFY; a failing snapshot that only differs by the new `ui.transparent_bg` line is
     expected — accept it with `INSTA_UPDATE=always` rerun, then inspect the `.snap` diff contains only that line).

2. **Buffer pass.** In `crates/diffler/src/ui/mod.rs`, find `pub fn draw(frame: &mut Frame<'_>, app: &mut App)`
   (`rg -n 'pub fn draw\(frame: &mut Frame' crates/diffler/src/ui/mod.rs`, one hit). At the very END of that
   function body (after the which-key panel `if` block, so modals and popups are included), add:

   ```rust
   if app.config.ui.transparent_bg {
       clear_base_background(frame.buffer_mut(), app.theme.bg);
   }
   ```

   and add this function next to `draw`:

   ```rust
   /// A translucent terminal only shows through cells left at the default
   /// background, so cells painted with the theme's base colour hand it back.
   fn clear_base_background(buffer: &mut ratatui::buffer::Buffer, base: Color) {
       for cell in &mut buffer.content {
           if cell.bg == base {
               cell.bg = Color::Reset;
           }
       }
   }
   ```

   Import `Color` if `ui/mod.rs` does not already have it in scope (`rg -n 'use ratatui::style' crates/diffler/src/ui/mod.rs`).
   `app.config` is the field `app/avatar.rs` already reads as `self.config.ui.avatars`, so `app.config.ui.transparent_bg` is the right path.

3. **Test.** In the `mod tests` of `crates/diffler/src/ui/mod.rs` add a unit test for `clear_base_background`
   alone: build a `ratatui::buffer::Buffer::empty(Rect::new(0, 0, 3, 1))`, set cell 0's bg to `Color::Rgb(1,2,3)`
   (the base), cell 1's bg to `Color::Rgb(9,9,9)`, leave cell 2; call `clear_base_background(&mut buf, Color::Rgb(1,2,3))`;
   assert cell 0 bg is `Color::Reset` and cell 1 bg is still `Color::Rgb(9,9,9)`. Add `clear_base_background`
   to the `use super::{...}` list.

4. **Docs.** In `docs/config.example.toml`, after the commented `# avatars = true` line in `[ui]`, add:

   ```toml
   # Let a translucent terminal background show through wherever diffler would
   # paint the theme's base colour. Diff tints, the cursor line and popups stay solid.
   # transparent_bg = false
   ```

## Non-goals

- Do not touch `crates/diffler/src/theme.rs` or theme files, and do not add a "none" colour value.
- Do not make `panel`, `cursor_line` or diff backgrounds transparent.
- Do not add a CLI flag or a keybinding to toggle it.
- Do not change existing snapshots other than an unavoidable `--dump` key-list line.

## VERIFY

Prefix every cargo command with `CARGO_TARGET_DIR=<flight path>/target` (a shared target dir has
caused cross-flight false failures). `cargo nextest` is not installed.

1. `cargo test -p diffler --lib clear_base_background` passes.
2. `cargo test --workspace --all-features` passes.
3. `just check` passes (clippy + fmt).
4. `rg -n 'transparent_bg' crates/diffler/src/config.rs docs/config.example.toml` shows the field, the
   partial field, the `set` call, the `SCALAR_KEYS` entry and the docs line.

Touches: crates/diffler/src/config.rs, crates/diffler/src/ui/mod.rs, docs/config.example.toml