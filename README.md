# VAULT — Emergency backup · Android ↔ PC

Python GUI (CustomTkinter) for **backing up and restoring an Android device** via ADB, without root: incremental, by category, with integrated terminal, file explorer, app manager, live logcat and device status panel.

Built as **the quick backup for an emergency wipe**: connect the phone, hit *Respaldo de emergencia* and everything important (photos, videos, documents, music, APKs) comes down to your PC in one click. Without depending on a single cloud, without root, with granular control when you need it.

- **Interface**: CustomTkinter, "precision instrument" aesthetic, emerald on graphite. Light/dark mode.
- **Requirement**: `adb` in PATH and `customtkinter` installed
- **Status**: v1.0
- **Cross-platform**

---

## Features

- **9 views**: Backup · Restore · Connection · Apps · Explorer · Commands · Log · Settings · About.
- **Emergency backup**: one click — everything, no filters, no data, no hidden files.
- **Connection**: enables ADB over WiFi, pairs with a code (Android 11+) and connects without a cable.
- **Backup (Phone → PC)** and **Restore (PC → Phone)**.
- **Incremental backup**: only copies what changed (skips already-synced files).
- **Categories with description**: All, Photos, Videos, Music, Documents, Archives, APKs — each explains which file types it copies and from where.
- **Safe exclusions** by default: caches, `LOST.DIR`, thumbnails, trash, WhatsApp stickers, etc. (see `EXCL_DIRS`) + configurable extra exclusions (comma-separated, with help in the UI).
- **Date filter**: only files modified since a given date (YYYY-MM-DD).
- **Include hidden**: option to copy folders starting with `.`.
- **Device status panel**: model, Android, battery, storage, RAM, IP.
- **App Manager**: list of third-party apps; extracts their APK to the PC, opens or stops apps.
- **File explorer**: browse the phone, download/upload files, create folders, delete.
- **Live logcat**: stream with colors by level (error, warning, info, debug).
- **Live telemetry**: progress bar + speed, ETA and monospaced counter.
- **Session stats**: total time, average speed, files/min.
- **Quick commands**: screencap, logcat, list apps, device info, reboot, power off.
- **Integrated ADB terminal**: run `adb ...` or system commands without leaving the app.
- **Persistent configuration**: paths and preferences in `vault_config.json` (in VAULT's user folder, not next to the program).
- **Logs**: on-screen console + `vault_<timestamp>.log` file (same user folder).
- **Hot cancellation** of any operation in progress.
- **Loading spinners** on every async operation (apps, explorer, stats).
- **About**: credits, license and link to the repository.

---

## Installation

### 1. Download ADB (once)

ADB is Google's free tool that VAULT uses to talk to your phone.

1. Download **platform-tools** from: https://developer.android.com/tools/releases/platform-tools
2. Unzip the folder wherever you want (e.g. `C:\platform-tools` on Windows, `~/platform-tools` on Linux).
3. Add that folder to PATH or, easier, enter the full path to `adb` in **Ajustes → Ruta de ADB**.

### 2. Enable USB debugging on your phone

1. Go to **Settings → About phone** and tap **Build number** 7 times (developer options become enabled).
2. Go to **Settings → Developer options** and enable **USB debugging**.
3. Connect the phone by cable and accept the authorization prompt.

### 3. Install VAULT

```bash
pip install customtkinter
adb version   # should respond, not "command not found"
python vault.py
```

### 4. Build for Windows (optional)

If you prefer an `.exe` without Python installed:

```bash
pip install customtkinter pillow pyinstaller
pyinstaller --onefile --windowed --name VAULT --icon vault.ico --collect-all customtkinter vault.py
```

The executable ends up in `dist\VAULT.exe`. ADB is downloaded separately and configured in **Ajustes → Ruta de ADB**.

## Usage

```bash
python vault.py
```

1. Connect the phone via ADB (`adb devices` should list it as `device`).
2. In **Respaldo**: press *Respaldo de emergencia* for everything, or pick category and date and press *Iniciar respaldo*.
3. Watch the telemetry; you can cancel anytime.
4. **Conexión** lets you switch to WiFi without a cable; **Apps** and **Explorador** manage the phone.
5. **Comandos** gives you quick actions, live logcat and an `adb shell ...` terminal on the fly.
6. **Ajustes** saves paths, extra exclusions and the light/dark theme.

---

## Structure

```
├── vault.py        The whole program (UI + logic)
├── vault.png       Logo (sidebar / icon)
├── vault.ico       Window icon
└── LICENSE
```

---

## License

MIT — see [LICENSE](LICENSE).

> Made with the help of an AI coding buddy. ✨
