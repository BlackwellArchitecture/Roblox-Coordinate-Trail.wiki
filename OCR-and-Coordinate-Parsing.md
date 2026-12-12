# OCR & Coordinate Parsing

Roblox's Streaming debug HUD (`Ctrl + Shift + F3`) uses a small, anti-aliased monospace font with a **slashed zero** (`0`) on a translucent dark background. Standard OCR setups often suffer from `0`/`9` confusions, dropped minus signs, column splitting, or misreading `Player Region` integers.

This page explains how **Roblox Coordinate Trail** (`src/ocr_engine.py`, `src/coord_parser.py`, `src/capture_worker.py`) achieves fast, reliable coordinate tracking.

---

## 1. OCR Backends (`src/ocr_engine.py`)

### Primary: Windows Native WinRT OCR (`WinRTOcrBackend`)
* Powered by `Windows.Media.Ocr.OcrEngine` via `winrt-*` bindings.
* **Latency:** ~5 ms per frame.
* **Memory:** ~30–50 MB RAM (total app ~50–100 MB).
* Uses `Language("en-US")` with fallback to `try_create_from_user_profile_languages()`.
* **Visual-Row Line Reconstruction (`_reconstruct_visual_lines`):**
  WinRT's default `res.lines` occasionally splits wide coordinate rows like `(x: -1811.61, y: 689.79, z: -970.81)` into multiple columns, placing `-970.81)` several lines down. The backend extracts every word's bounding box, clusters words into visual rows by Y-center (`row_tol = max(6.0, median_height * 0.65)`), and sorts each row left-to-right by X so coordinate tuples stay intact on one line.

### Fallback: RapidOCR ONNX (`RapidOcrBackend`)
* Lazy-loaded **only** if `ocr_engine` is set to `"rapidocr"` or if `"auto"` cannot initialize WinRT (for example, if no Windows OCR language pack is installed).
* Automatically enables recognition-only mode (`use_det=False, use_cls=False, use_rec=True`) for tight single-line crops (`height <= 75` and `width >= height * 2.5`) for ~10× faster inference.

> **Note:** Standalone `RobloxCoordsReader.exe` builds exclude `rapidocr_onnxruntime` and `onnxruntime` to keep the executable lightweight, relying on Windows Native WinRT OCR.

---

## 2. Image Preprocessing & Automatic Fallback

Before OCR runs, `preprocess_crop()` upscales the capture crop with bicubic interpolation (`preprocess_scale`, default `2.5×`) and applies one of two modes:

| Mode | Processing | Best For |
| :--- | :--- | :--- |
| **`raw`** *(Default)* | Adds a 12 px dark border (`RGB(15, 15, 15)`) matching Roblox's translucent black panel. | Preserves anti-aliased thin strokes and minimizes slashed-zero (`0` → `9`) misreads. |
| **`soft_inv`** | Grayscale conversion → soft contrast stretch `(gray - 40) * (255 / 180)` → invert to dark-on-white → 12 px white border. | Helpful on unusually bright backgrounds behind Roblox's translucent HUD. |

**Automatic Per-Frame Fallback:** If the primary mode fails to parse a valid `(x, y, z)` tuple on a frame, `CaptureWorker` immediately retries that exact frame with the alternate mode (`raw` ↔ `soft_inv`) and logs a `[soft_inv]` or `[raw]` tag in the preview.

---

## 3. Frame-Diff Idle Skipping & Self-Recovery

To keep idle CPU near `0%` without ever getting stuck:
* **ROI-Size-Independent Pixel Diff:** Compares the current grayscale crop against the **last successfully OCR'd frame** (`last_ocr_gray`, never overwritten by skipped frames). If fewer than `6` pixels changed by more than `16` luma levels, OCR is skipped and status displays `Idle (stationary)`.
* **Heartbeat & Miss Retry:** Even if pixels appear unchanged, a forced heartbeat runs every **`1.0 s`** (or **`0.4 s`** if the previous frame missed) so OCR can never stall.
* **Black-Frame & Sustained-Miss Recovery:**
  * If `10` consecutive nearly black frames (`max_luma < 5`, e.g. DWM/fullscreen reset) occur, `mss` is recreated.
  * If `20` consecutive OCR misses occur (and every `30` misses thereafter), both the `mss` capture context and the OCR engine are automatically torn down and re-initialized.

---

## 4. Multi-Strategy Coordinate Parser (`src/coord_parser.py`)

`parse_roblox_coords()` normalizes OCR text (converting Unicode dashes `−`/`–`/`—` to `-`, repairing `O → 0` and `l/I → 1` inside numeric clusters, collapsing stray spaces around `-` and `.`) and runs three strategies in order:

1. **`Replication Focus` Anchor (Strategy 1):** If the text contains `"Replication Focus"`, parses only the text immediately following it and stops before `"Player Region"`. Requires at least 2 decimal values. If noisy, returns `None` rather than falling through to `Player Region`.
2. **Decimal-Line Scan (Strategy 2):** Scans non-excluded lines requiring at least 2 decimal values (since `Player Replication Focus` prints 2 decimal places on all 3 axes, while `Player Region` always prints 3 bare integers). Also supports `_DROPPED_X_PATTERN` when WinRT drops a leading `(x:` token on wide negative coordinates.
3. **Joined Non-Excluded Fallback (Strategy 3):** Joins remaining non-excluded lines in case OCR split `x`, `y`, and `z` across lines, still strictly enforcing decimal coordinates.

### Explicit Rejections
* **`Player Region:` Blacklist:** Any `Player Region` block is detected and its lines/coordinates are excluded. Additionally, `SpikeFilter` rejects integer tuples matching `floor(last_coord / 64)` (Roblox's 64-stud streaming region voxel) so they can never confirm as a teleport.
* **`INT32_MAX` Sentinel Rejection:** Rejects coordinates with `max(|x|, |y|, |z|) >= 2,000,000,000` (Roblox's placeholder value for `Last Known Server Stream Center`).

---

## 5. Continuity Repair & Velocity `SpikeFilter`

Every parsed coordinate passes through `SpikeFilter.accept()` before reaching your route:

1. **Dropped / Hallucinated Sign Repair (`repair_sign_axis`):**
   If OCR drops or adds a leading `-` (e.g. `-1527.78 → 1527.78`), negating the axis is tested against `allowed_axis = max(3.5, max_speed_studs_s * dt)`. If negating restores smooth continuity, it is automatically repaired (`ok_repaired_sign`).
2. **Slashed-Zero (`9 → 0`) Auto-Repair (`repair_slashed_zero_axis`):**
   When an axis jumps beyond `allowed_axis`, the filter tests replacing one or two `'9'` digits in the integer part with `'0'` (e.g. `1798.68 → 1708.68` or `1699.10 → 1600.10`). If a candidate restores physical continuity, it is accepted as `ok_repaired_0`.
3. **Velocity-Aware Outlier Rejection:**
   Any jump exceeding `allowed_3d = max(4.0, max_speed_studs_s * dt * 1.15)` is held as a pending spike rather than immediately drawn.
4. **Multi-Frame Teleport Confirmation:**
   If you genuinely teleport, respawn, or use a portal, the new location remains consistent across `spike_confirm_frames` consecutive readings (default: `3`). Once confirmed, the filter accepts the new position with `reason = "teleport_confirmed"`, cleanly breaking the trail and drawing a dashed connector.
