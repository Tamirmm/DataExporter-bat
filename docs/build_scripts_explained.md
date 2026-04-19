# Build Scripts — Explained

## Overview
There are two build scripts that use **PyInstaller** to create standalone `.exe` files. These allow the DataExporter to run on machines without Python installed.

---

## build_exe.py — Logger Executable

```python
import PyInstaller.__main__

PyInstaller.__main__.run([
    "logger.py",
    "--hidden-import=pyodbc",
    "--hidden-import=opendis",
    "--exclude-module=gevent",
    "--exclude-module=tkinter",
    "--onefile"
])
```

**What it does:**
- Packages `logger.py` and all its dependencies into a single `logger.exe` file.
- `--hidden-import=pyodbc` — Forces inclusion of the SQL driver (PyInstaller sometimes misses it).
- `--hidden-import=opendis` — Forces inclusion of the DIS protocol library.
- `--exclude-module=gevent` / `--exclude-module=tkinter` — Excludes unused modules to reduce file size.
- `--onefile` — Everything in a single executable.

**Output:** `dist/logger.exe`

---

## build_DataExporterPlayer.py — Player Executable

```python
import PyInstaller.__main__

PyInstaller.__main__.run([
    "DataExporter.py",
    "--hidden-import=pyodbc",
    "--exclude-module=gevent",
    "--exclude-module=tkinter",
    "--noconsole",
    "--onefile"
])
```

**What it does:**
- Packages `DataExporter.py` (the Player GUI) into a single `.exe`.
- `--noconsole` — Hides the console window since this is a GUI application.

**Output:** `dist/DataExporter.exe`

---

## Important Notes

1. **PyInstaller temp files**: When running the `.exe`, PyInstaller extracts files to a temp directory (`sys._MEIPASS`). The `cleanup()` function in `logger.py` deletes this on exit.
2. **Build issues**: The README warns that PyInstaller "can be a pain." If it stops building, check for dependency version conflicts.
3. **Distribution**: The built `.exe` files, along with the `encoders/` directory and `DataExporterConfig.json`, are copied to the target machine.
