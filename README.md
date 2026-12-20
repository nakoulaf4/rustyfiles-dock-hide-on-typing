# RustyFiles: hide the Dock while typing

Add-on for [RustyFiles](https://github.com/gelenmedya/rustyfiles) **1.3.1** (Windows x64): when you start typing on the keyboard in any app, the Dock smoothly tucks away off the edge of the screen. It comes back when the pointer reaches the screen edge or a Dock panel opens (Start, menus, search, etc.).

This is a source patch against `v1.3.1` plus `rustyfiles.exe` built from it. MIT licence (see `LICENSE`).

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

1. Download `rustyfiles.exe` from **Releases** (tag `v1.3.1-dock-hide-on-typing.2`) and optionally verify its SHA-256 against `SHA256SUMS.txt`.
2. Close RustyFiles — both the regular process and `rustyfiles-shellguard.exe` if you use shell replacement mode (Dock instead of the taskbar). Make sure no `rustyfiles.exe` processes remain.
3. In the install folder, save the current `current\rustyfiles.exe` as `current\rustyfiles.orig.exe`, then put the downloaded `rustyfiles.exe` in its place.
4. Start RustyFiles (in shell mode, start with `--shell --mode shell` again or via `rustyfiles-shellguard.exe`). The setting is already on by default — just start typing in any window. To turn it off, use **Settings → Dock → General → Hide the Dock while typing** (or set `dock_hide_on_typing = false` in `settings.toml`).

The build is unsigned, so SmartScreen may warn: "More info → Run anyway". Replace `rustyfiles.exe` only in a **1.3.1** install — the binary may not work with another version.

## Uninstall

Restore the saved `rustyfiles.orig.exe` as `rustyfiles.exe` (and restart RustyFiles). You can remove the `dock_hide_on_typing` line from `settings.toml`.

## Building from source

```powershell
git clone --branch v1.3.1 https://github.com/gelenmedya/rustyfiles.git
cd rustyfiles
git apply ..\dock-hide-on-typing.patch
cargo build --release -p rf-app --locked --bin rustyfiles
```

Resulting file: `target\release\rustyfiles.exe`.

Verification:

```powershell
cargo test -p rf-win --locked --lib winkey::
cargo test -p rf-app --locked --lib shell::keylayer
cargo test -p rf-app --locked --lib dock::
cargo test -p rf-app --locked --lib dock_page
cargo test -p rf-app --locked --lib settings_reset
cargo test -p rf-app --locked --lib settings::tests
cargo test -p rf-app --locked --lib i18n::
cargo test -p rf-core --locked --lib
```

## What was checked — and what was not

- Tests: `rf-win` (`winkey::`, 192), `rf-app` (`shell::keylayer`, `dock::`, `dock::host`, `dock_page`, `settings_reset`, `settings::tests`, `i18n::tests`, `settings_view` — all green) and `rf-core` (616 passed, 1 ignored).
- Translations: `python scripts/i18n_check.py` — all 47 locales `ok`; `i18n::` tests — 4/4.
- The release build was launched from an isolated copy with `RUSTYFILES_CONFIG_DIR=<temp>` and `RUSTYFILES_MULTI_INSTANCE=1`: the Dock starts, and the log shows `keys: layer on (windows key: off, switcher: off, typing: on, log only: off)` and `keys: ready - typing hides the Dock`.
- **Not verified on a live window:** actual physical key presses by a person (synthetic input is ignored by design). Please test after installing; if anything misbehaves, open an issue.

## Files

- `dock-hide-on-typing.patch` — patch for `gelenmedya/rustyfiles` tag `v1.3.1` (59 files: 11 feature files — `rf-win/winkey`, `shell/keylayer.rs`, `dock/host.rs`, settings and English text — and 48 locale files under `locales/*.json`).
- Releases: `rustyfiles.exe`, `dock-hide-on-typing.patch`, `SHA256SUMS.txt`.

## Licence

MIT. Original copyright © 2026 Ozer Guzel (gelenmedya) — see `LICENSE`. Changes are distributed under the same terms.
