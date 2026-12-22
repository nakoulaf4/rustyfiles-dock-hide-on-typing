# RustyFiles: hide the Dock while typing

Add-on for [RustyFiles](https://github.com/gelenmedya/rustyfiles) **1.3.3** (Windows x64): when you start typing on the keyboard in any app, the Dock smoothly tucks away off the edge of the screen. It comes back when the pointer reaches the screen edge or a Dock panel opens (Start, menus, search, etc.).

This is a source patch against `v1.3.3` plus `rustyfiles.exe` built from it. MIT licence (see `LICENSE`).

## What it does

- New setting `dock_hide_on_typing` (**on by default**; applies while the Dock is on): **Settings → Dock → General → Hide the Dock while typing / Yazarken Dock'u gizle**. The label and description are translated into all 47 RustyFiles locales, plus the Turkish and English sources.
- Typing in any app (letters, digits, punctuation, numpad, Space, Tab, Enter, Backspace, Delete, Insert) hides the Dock in the Dock process. Works globally while the Dock is on.
- Keys are never intercepted or blocked: typed text reaches the focused window as usual.
- Shift is allowed (capitals and symbols count as typing). Ctrl/Alt/Win shortcuts and key auto-repeat are not typing. Injected input (On-Screen Keyboard, macros) is ignored.
- While a Dock panel, menu or preview is open, typing does not hide the Dock.
- Bringing it back: the pointer touches the screen edge (respecting the `dock_reveal_delay` delay) or a Dock panel opens. Hovering over the Dock strip, windows or the clock alone does not bring it back. If the pointer was already at the edge when typing started, move it away from the edge first.
- Does not require auto-hide; works together with it when auto-hide is on.
- Completely disabled when the setting is off, and adds no keyboard hook if no other key feature is enabled.

## Installing the prebuilt build

1. Download `rustyfiles.exe` from **Releases** (tag `v1.3.3-dock-hide-on-typing`) and optionally verify its SHA-256 against `SHA256SUMS.txt`.
2. Turn off automatic updates first, or RustyFiles will download an official update and replace the patched `rustyfiles.exe` on a later start: switch off **"Download updates automatically"** in Settings (this writes `auto_update = false` in `settings.toml`), or set `auto_update = false` in `settings.toml` directly.
3. Close RustyFiles — both the regular process and `rustyfiles-shellguard.exe` if you use shell replacement mode (Dock instead of the taskbar). Make sure no `rustyfiles.exe` processes remain.
4. In the install folder, save the current `current\rustyfiles.exe` as `current\rustyfiles.orig.exe`, then put the downloaded `rustyfiles.exe` in its place.
5. Start RustyFiles (in shell mode, start with `--shell --mode shell` again or via `rustyfiles-shellguard.exe`). The setting is already on by default — just start typing in any window. To turn it off, use **Settings → Dock → General → Hide the Dock while typing** (or set `dock_hide_on_typing = false` in `settings.toml`).

The build is unsigned, so SmartScreen may warn: "More info → Run anyway". Replace `rustyfiles.exe` only in a **1.3.3** install — the binary may not work with another version.

## Uninstall

Restore the saved `rustyfiles.orig.exe` as `rustyfiles.exe` and restart RustyFiles (and turn automatic updates back on if you want them). You can remove the `dock_hide_on_typing` line from `settings.toml`.

## Building from source

```powershell
git clone --branch v1.3.3 https://github.com/gelenmedya/rustyfiles.git
cd rustyfiles
git apply ..\dock-hide-on-typing.patch
cargo build --release -p rf-app --locked --bin rustyfiles
```

Resulting file: `target\release\rustyfiles.exe`.

Verification:

```powershell
cargo test -p rf-i18n --locked
cargo test -p rf-settings --locked
cargo test -p rf-win --locked --lib winkey::
cargo test -p rf-app --locked --lib shell::keylayer
cargo test -p rf-app --locked --lib dock::host
cargo test -p rf-app --locked --lib dock::
cargo test -p rf-app --locked --lib dock_page
cargo test -p rf-app --locked --lib settings_reset
cargo test -p rf-app --locked --lib settings::tests
```

## What was checked — and what was not

- Tests on the add-on branch (1.3.3): `rf-i18n` 5 passed; `rf-settings` 24 passed; `rf-win --lib -- winkey::` 201 passed; `rf-app` — `shell::keylayer` 32 passed, `dock::host` 31 passed, `dock::` 523 passed (2 ignored), `dock_page` 18 passed, `settings_reset` 4 passed, `settings::tests` 30 passed — all with 0 failed.
- Translations: `python scripts/i18n_check.py` — all 47 locales `ok`.
- Release build: `cargo build --release -p rf-app --locked --bin rustyfiles` on the add-on branch finished and produced the `rustyfiles.exe` in Releases.
- Live install: on this machine the new `rustyfiles.exe` replaced the stock 1.3.3 binary (`rustyfiles.orig.exe` kept as backup) and was started in shell mode. The log shows `keys: layer on (windows key: on, switcher: on, typing: on, log only: off)`, `keys: hook installed` and `keys: ready - ... typing hides the Dock`.
- **Not verified automatically:** actual physical key presses by a person (the low-level hook ignores synthetic input by design). Please test after installing; if anything misbehaves, open an issue.
- Full `rf-win` / `rf-app` suites and `rf-core` were not run for this add-on build; only the filters above were.

## Files

- `dock-hide-on-typing.patch` — patch for `gelenmedya/rustyfiles` tag `v1.3.3` (59 files: 11 feature files — `rf-win/winkey/{layer,queue,service,shared}.rs`, `shell/keylayer.rs`, `dock/{host,mod}.rs`, `dock_page.rs`, `i18n_en.rs`, `settings_reset.rs`, `rf-settings/src/lib.rs` — and 48 locale files under `crates/rf-app/locales/`: `_source.json` plus 47 locale JSON files).
- Releases: `rustyfiles.exe`, `dock-hide-on-typing.patch`, `SHA256SUMS.txt`.

## Licence

MIT. Original copyright © 2026 Ozer Guzel (gelenmedya) — see `LICENSE`. Changes are distributed under the same terms.
