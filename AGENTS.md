# VAULT

Desktop GUI (Python + CustomTkinter) to **back up and restore an Android via ADB without root**. A single file: `vault.py` (~2000 lines). Windows/Linux.

- Not compiled or installed: `pip install customtkinter` + `adb` in PATH (or path in Settings) and `python vault.py`.
- Optional `.exe` with PyInstaller (`--collect-all customtkinter`).

## ARCHITECTURE

| Piece | Role |
|---|---|
| `ADB` (class) | subprocess wrapper: `run`, `shell`, `device_info`, `find_files`, `pull`, `push`, `screencap`, `exec_custom`. |
| `safe_thread(fn)` | Decorator that runs the operation on a separate thread so the UI doesn't freeze. |
| `VaultApp(ctk.CTk)` | Window, sidebar, views and all session logic. |

- **Views** (one per `_view_*` method): Backup · Restore · Connection · Apps · Explorer · Commands · Log · Settings · About. `show_view(key)` raises the frame and destroys the previous one.
- **Theme**: `THEMES` dict (emerald on graphite, light/dark) + `apply_theme()` which reassigns globals (`SIDEBAR`, `CONSOLE_BG`, …). Widgets are rebuilt with `_rebuild_ui()` when the theme changes.
- **Categories**: `CATEGORIES` (All, Photos, Videos, Music, Documents, Archives, APKs) with `exts` and `desc` shown in the UI. `All` = `exts: None`.
- **Exclusions**: fixed `EXCL_DIRS` (`Android/data`, `Android/obb`, caches, `LOST.DIR`, thumbnails, trash, WhatsApp stickers) + user `extra_excludes`. `_is_excluded()` compares by path tokens.
- **File listing**: `_ls_find()` uses `adb shell ls -la` (not `find`, which is extremely slow on Android) and `find_files()` filters by category, date (`min_ts`) and hidden files.
- **Incremental**: before `pull`, compares size/mtime with the local file and skips identical ones; keeps partials.
- **Persistence**: `USER_DIR/vault_config.json` (`DEFAULTS` + preferences) and `vault_<timestamp>.log`. `load_config()` migrates the old `vault_config.json` that used to live next to the script.
- **Session state**: `_open_session()` / `_sess_stats()` / `_sess_summary()` handle bar, speed, ETA, files/min and hot cancellation (flag checked in the loop).

## CONVENTIONS

- Spanish in UI, messages and logs. Code with no new comments.
- No stray threads: every operation touching ADB goes through `safe_thread`.
- `subprocess` with `CREATE_NO_WINDOW` on Windows (avoids ghost consoles).
- Don't break `vault_config.json` compatibility: add keys with defaults in `DEFAULTS`.

## LESSONS

- Recursive `ls -la` per folder is the only fast way to enumerate on Android; `find` takes minutes.
- `adb pull` of an entire folder fails if there's an unreadable file: copy file by file and log errors.
- WhatsApp stickers and caches are the bulk of false positives in "Photos": they go in `EXCL_DIRS`.
- `adb shell input`/explorer commands need space escaping: always `shlex.quote`.
- The user config **must not** live next to the `.exe` (Program Files is read-only) → `USER_DIR`.

## STATUS

- v1.0. Tested with the TECNO KN3 (full backup + restore + ADB over WiFi).
