# VAULT

GUI de escritorio (Python + CustomTkinter) para **respaldar y restaurar un Android por ADB sin root**. Un solo archivo: `vault.py` (~2000 líneas). Windows/Linux.

- No se compila ni se instala: `pip install customtkinter` + `adb` en PATH (o ruta en Ajustes) y `python vault.py`.
- `.exe` opcional con PyInstaller (`--collect-all customtkinter`).

## ARQUITECTURA

| Pieza | Rol |
|---|---|
| `ADB` (clase) | Wrapper de subprocess: `run`, `shell`, `device_info`, `find_files`, `pull`, `push`, `screencap`, `exec_custom`. |
| `safe_thread(fn)` | Decorador que corre la operación en hilo aparte para no congelar la UI. |
| `VaultApp(ctk.CTk)` | Ventana, sidebar, vistas y toda la lógica de sesión. |

- **Vistas** (una por método `_view_*`): Respaldo · Restaurar · Conexión · Apps · Explorador · Comandos · Archivo · Ajustes · Acerca de. `show_view(key)` levanta el frame y destruye el anterior.
- **Tema**: dict `THEMES` (esmeralda sobre grafito, claro/oscuro) + `apply_theme()` que reasigna globales (`SIDEBAR`, `CONSOLE_BG`, …). Los widgets se reconstruyen con `_rebuild_ui()` al cambiar tema.
- **Categorías**: `CATEGORIES` (Todo, Fotos, Videos, Música, Documentos, Comprimidos, APKs) con `exts` y `desc` que se muestra en la UI. `Todo` = `exts: None`.
- **Exclusiones**: `EXCL_DIRS` fijo (`Android/data`, `Android/obb`, caches, `LOST.DIR`, thumbnails, papelera, stickers de WhatsApp) + `extra_excludes` del usuario. `_is_excluded()` compara por tokens de ruta.
- **Listado de archivos**: `_ls_find()` usa `adb shell ls -la` (no `find`, que es lentísimo en Android) y `find_files()` filtra por categoría, fecha (`min_ts`) y ocultos.
- **Incremental**: antes de `pull` compara tamaño/mtime con el archivo local y omite lo igual; guarda parciales.
- **Persistencia**: `USER_DIR/vault_config.json` (`DEFAULTS` + preferencias) y `vault_<timestamp>.log`. `load_config()` migra el `vault_config.json` viejo que vivía junto al script.
- **Estado de sesión**: `_open_session()` / `_sess_stats()` / `_sess_summary()` manejan barra, velocidad, ETA, archivos/min y cancelación en caliente (flag revisado en el bucle).

## CONVENCIONES

- Español en UI, mensajes y logs. Código sin comentarios nuevos.
- Nada de hilos sueltos: toda operación que toque ADB va por `safe_thread`.
- `subprocess` con `CREATE_NO_WINDOW` en Windows (evita consolas fantasma).
- No romper la compatibilidad del `vault_config.json`: agregar claves con default en `DEFAULTS`.

## LECCIONES

- `ls -la` recursivo por carpeta es la única forma rápida de enumerar en Android; `find` tarda minutos.
- `adb pull` de una carpeta entera falla si hay un archivo ilegible: se copia archivo por archivo y se registran errores en el log.
- Los stickers y caches de WhatsApp son el grueso de los falsos positivos en "Fotos": van en `EXCL_DIRS`.
- `adb shell input`/comandos del explorador necesitan escapar espacios: siempre `shlex.quote`.
- El config del usuario **no** debe vivir junto al `.exe` (Program Files es de solo lectura) → `USER_DIR`.

## ESTADO

- v1.0. Probado con el TECNO KN3 (backup completo + restauración + ADB por WiFi).
