# Building from Source

You can package **Roblox Coordinate Trail** into a standalone single-file Windows executable (**`RobloxCoordsReader.exe`**) using the included `build_exe.py` script and PyInstaller.

---

## Prerequisites

1. Python 3.10+ virtual environment with all runtime dependencies installed:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Install build-only dependencies (`pyinstaller` and `pillow` for generating the multi-resolution `.ico` file from `assets/minimap-icon.png`):
   ```powershell
   pip install pyinstaller pillow
   ```

---

## Build Steps

Run the build script from the repository root:

```powershell
python build_exe.py
```

### What `build_exe.py` Does
1. **Generates Windows Icon (`build/minimap-icon.ico`):** Pads `assets/minimap-icon.png` to square if needed and exports a multi-resolution `.ico` containing `16, 24, 32, 48, 64, 128, 256 px` sizes.
2. **Invokes PyInstaller (`--onefile --windowed --clean`):**
   * Bundles `assets/minimap-icon.png` into the frozen resource directory (`sys._MEIPASS`).
   * Collects all required `winrt` submodules (`foundation`, `collections`, `globalization`, `graphics.imaging`, `media.ocr`, `storage.streams`) so Windows Native WinRT OCR works out of the box.
   * Excludes heavy unused PySide6 modules (`QtWebEngine*`, `QtQuick*`, `Qt3D*`, `QtMultimedia*`, `QtPdf*`, `QtOpenGL*`, etc.) and unused third-party libraries (`rapidocr_onnxruntime`, `onnxruntime`, `matplotlib`, `scipy`, `pandas`, `PIL`, etc.) to minimize binary size and startup time.
3. **Output:** Produces `dist/RobloxCoordsReader.exe`.

---

## Frozen-Mode Persistence

When running as a PyInstaller frozen executable (`getattr(sys, "frozen", False) == True`):
* **Bundled Assets (`RESOURCE_DIR`):** Loaded from PyInstaller's temporary extraction directory (`sys._MEIPASS`).
* **User Data (`APP_DIR`):** Saved right next to `RobloxCoordsReader.exe` (`config.json`, `waypoints.json`, `routes/`, and `logs/`), making the executable completely portable.
