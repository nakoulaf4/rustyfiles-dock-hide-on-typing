# RustyFiles: Dock скрывается при наборе текста

Дополнение к [RustyFiles](https://github.com/gelenmedya/rustyfiles) **1.3.1** (Windows x64): когда вы начинаете печатать на клавиатуре в любой программе, Dock плавно уезжает за край экрана. Он возвращается, когда курсор доходит до края экрана или открывается панель Dock (Win, меню, поиск и т. д.).

Это патч исходников `v1.3.1` и собранный из них `rustyfiles.exe`. Лицензия — MIT (см. `LICENSE`).

## Что делает

- Новая настройка `dock_hide_on_typing` (**включена по умолчанию**; действует, когда включён Dock): **Settings → Dock → General → Yazarken Dock'u gizle / Hide the Dock while typing**.
- Название и описание настройки переведены на все языки интерфейса RustyFiles: 47 файлов локалей, плюс исходные турецкий и английский.
- Печать в любой программе (буквы, цифры, пунктуация, цифровой блок, Space, Tab, Enter, Backspace, Delete, Insert) скрывает Dock в процессе Dock. Работает глобально, пока включён Dock.
- Клавиши никогда не перехватываются и не блокируются: набираемый текст идёт в активное окно как обычно.
- Shift разрешён (заглавные буквы и символы — тоже набор). Сочетания с Ctrl, Alt или Win, а также автоповтор зажатой клавиши не считаются набором. Синтетический ввод (экранная клавиатура, макросы) игнорируется.
- Пока открыта панель, меню или предпросмотр Dock, набор его не прячет.
- Возврат Dock: курсор касается края экрана (с учётом задержки показа `dock_reveal_delay`) или открывается панель Dock. Наведение на полосу Dock, окна и время сами по себе его не возвращают. Если курсор уже стоял на краю в момент набора, его нужно сначала увести с края.
- Не требует включённого «Автоматически скрывать Dock»; если автоскрытие включено, работает вместе с ним.
- Полностью отключено при выключенной настройке и не создаёт хук клавиатуры, если не включено ничего другого из быстрых клавиш.

## Установка готовой сборки

1. Скачайте `rustyfiles.exe` из раздела **Releases** (тег `v1.3.1-dock-hide-on-typing.2`) и при желании сверьте SHA-256 с `SHA256SUMS.txt`.
2. Закройте RustyFiles — и обычный процесс, и `rustyfiles-shellguard.exe`, если используется режим замены оболочки (Dock вместо панели задач). Убедитесь, что процессов `rustyfiles.exe` не осталось.
3. В папке установки сохраните текущий `current\rustyfiles.exe` как `current\rustyfiles.orig.exe`, затем положите на его место скачанный `rustyfiles.exe`.
4. Запустите RustyFiles (в режиме оболочки — снова с `--shell --mode shell` или через `rustyfiles-shellguard.exe`). Настройка уже включена по умолчанию — просто начните печатать в любом окне. При желании её можно выключить в **Settings → Dock → General → Hide the Dock while typing** (или строкой `dock_hide_on_typing = false` в `settings.toml`).

Сборка не подписана, поэтому SmartScreen может предупредить: «Подробнее → Выполнить в любом случае». Заменяйте `rustyfiles.exe` только в установке **1.3.1** — с другой версией бинарник может не подойти.

## Удаление

Верните сохранённый `rustyfiles.orig.exe` на место `rustyfiles.exe` (и перезапустите RustyFiles). Строку `dock_hide_on_typing` из `settings.toml` можно убрать.

## Сборка из исходников

```powershell
git clone --branch v1.3.1 https://github.com/gelenmedya/rustyfiles.git
cd rustyfiles
git apply ..\dock-hide-on-typing.patch
cargo build --release -p rf-app --locked --bin rustyfiles
```

Готовый файл: `target\release\rustyfiles.exe`.

Проверка тестами:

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

## Что проверено, а что нет

- Тесты `rf-win` (`winkey::`, 192), `rf-app` (`shell::keylayer`, `dock::`, `dock::host`, `dock_page`, `settings_reset`, `settings::tests`, `i18n::tests`, `settings_view` — всё зелёное) и `rf-core` (616 passed, 1 ignored).
- Переводы: `python scripts/i18n_check.py` — все 47 локалей `ok`; тесты `i18n::` — 4/4.
- Release-сборка запускалась изолированной копией с `RUSTYFILES_CONFIG_DIR=<temp>` и `RUSTYFILES_MULTI_INSTANCE=1`: Dock стартует, в логе `keys: layer on (windows key: off, switcher: off, typing: on, log only: off)` и `keys: ready - typing hides the Dock`.
- **Не проверялось на реальном окне:** фактическое нажатие клавиши живым пользователем (синтетический ввод хук намеренно игнорирует). Проверьте после установки; если что-то ведёт себя не так — откройте issue.

## Файлы

- `dock-hide-on-typing.patch` — патч к `gelenmedya/rustyfiles` тега `v1.3.1` (59 файлов: 11 файлов функции — `rf-win/winkey`, `shell/keylayer.rs`, `dock/host.rs`, настройки и английский текст — и 48 файлов локалей `locales/*.json`).
- Releases: `rustyfiles.exe`, `dock-hide-on-typing.patch`, `SHA256SUMS.txt`.

## Лицензия

MIT. Оригинальный copyright © 2026 Ozer Guzel (gelenmedya) — см. `LICENSE`. Изменения распространяются на тех же условиях.

---

## English (short)

RustyFiles **1.3.1** (Windows x64) patch and prebuilt `rustyfiles.exe`: typing on the keyboard tucks the Dock away; it comes back when the pointer reaches the screen edge or a Dock panel opens. New setting `dock_hide_on_typing` (on by default; applies while the Dock is on): **Settings → Dock → General → Hide the Dock while typing**. The setting's label and description are translated into all 47 RustyFiles locales (plus the Turkish and English sources). Keys are never swallowed; Ctrl/Alt/Win shortcuts, auto-repeat and injected input are not typing, Shift is allowed.

To use the build, back up `current\rustyfiles.exe` from a 1.3.1 install, replace it with the release `rustyfiles.exe`, and restart RustyFiles (including the shell host/guard in shell mode). The setting is already on by default; you can turn it off in Settings → Dock → General. To build from source, apply `dock-hide-on-typing.patch` to tag `v1.3.1` and run `cargo build --release -p rf-app --locked --bin rustyfiles`. Uninstall by restoring the original exe. MIT licence (original © 2026 Ozer Guzel / gelenmedya).
