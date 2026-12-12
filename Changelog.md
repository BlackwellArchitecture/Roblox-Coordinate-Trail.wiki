# Changelog

All notable changes to **Roblox Coordinate Trail** (`Roblox Coords Reader`) are documented below.

---

## v1.0.2 — 2026-12-08
* **OCR Pause & Stall Fixes:**
  * Replaced previous frame-diff logic with ROI-size-independent pixel-change detection against the last successfully OCR'd frame plus a `1.0 s` heartbeat (`0.4 s` retry on misses) so OCR can never stall.
  * Added automatic per-frame preprocess fallback (`raw` ↔ `soft_inv`) when the primary mode fails to parse.
  * Added automatic `mss` and OCR engine self-recovery on sustained black frames (`10+`) or consecutive OCR misses (`20+`).
* **WinRT Column-Splitting Fix:** Added bounding-box visual-row line reconstruction (`_reconstruct_visual_lines`) in `WinRTOcrBackend` so wide negative coordinate tuples stay intact on one line.
* **Sign-Drop & Dropped-`x:` Repairs:**
  * Added `repair_sign_axis()` in `SpikeFilter` to repair dropped or hallucinated minus signs using velocity continuity.
  * Added `_DROPPED_X_PATTERN` fallback when WinRT clips a leading `(x:` token on wide negative coordinates.
* **Dual Session & Diagnostic Logging:** Added `src/app_logger.py` writing both `logs/latest.log` (human-readable) and `logs/latest_diagnostic.jsonl` (structured JSONL) with 30-second health summaries and 10-session log rotation.

## v1.0.1 — 2026-12-06
* **Player Region Rejection Fix:** Explicitly detected and blacklisted `Player Region:` and `Last Known Server Stream Center:` blocks in `coord_parser.py`, enforced decimal coordinates for `Player Replication Focus`, and added 64-stud voxel rejection in `SpikeFilter` so `Player Region` integers are never misread as player coordinates.
* **Standalone Windows Executable Build:** Added `build_exe.py` (PyInstaller `--onefile --windowed` with multi-resolution `.ico` generation and aggressive unused-module exclusions) and frozen-mode persistence (`APP_DIR` / `RESOURCE_DIR`) in `src/config.py`.
* **Visual Assets Update:** Updated README minimap icon and main window screenshot.

## v1.0.0 — 2026-12-06
* **Initial Release:**
  * Windows Native WinRT OCR primary engine + RapidOCR (ONNX) fallback.
  * Roblox focus gating, DPI-aware full-virtual-desktop region selector with live OCR preview, and Roblox-window relative anchoring.
  * Slashed-zero (`9 → 0`) auto-repair and velocity-aware `SpikeFilter` with multi-frame teleport confirmation.
  * Interactive 2D Top-Down, hardware-agnostic NumPy 3D perspective, and Split views with Elevation/Speed/Solid gradients, 24-bin LUT rendering, and LOD decimation.
  * Transparent click-through Minimap Overlay (`WS_EX_TRANSPARENT`), Temporary & Persistent Waypoints, JSON/CSV Route Save/Load with multi-run Ghost comparison, Post-Scan Timeline Replay Scrubber, and Win32 `RegisterHotKey` global hotkeys.
