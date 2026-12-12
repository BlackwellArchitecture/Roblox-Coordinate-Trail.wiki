# Troubleshooting & Logging

If you encounter OCR misses, unexpected pauses, or display issues, check the common solutions below and inspect the built-in diagnostic logs.

---

## Common Issues & Fixes

### Status stays on "Waiting for Roblox"
* **Cause:** **Roblox Focus Gating** (`Only scan when Roblox is active`) is enabled by default so OCR uses `0%` CPU when you alt-tab.
* **Fix:** Click back into the Roblox window. If you want to test on a screenshot, video, or another window, uncheck **`Only scan when Roblox is active`** in the **Settings** tab.

### Status shows "Scanning — no coords found"
1. Verify Roblox's Streaming debug HUD (`Ctrl + Shift + F3` or `Shift + F3`) is open and visible on screen.
2. Open the **Live** tab and inspect the **OCR Preview** thumbnail:
   * If the text is cut off on the left or right (common when coordinates cross `-1000.00`), click **`Select OCR Region`** and draw a slightly wider box.
   * If you moved a Windowed Roblox client, re-select the region and enable **`Anchor relative to Roblox window`**.
3. Try toggling **Preprocess Mode** between `raw` and `soft_inv` in **Settings** (though automatic per-frame fallback already tries both).

### Coordinates show a `9` instead of a `0` (e.g. `1708.68` → `1798.68`)
* **Cause:** Roblox's monospace font draws `0` with a diagonal slash.
* **Fix:** Ensure **`Repair slashed '0' misread as '9'`** is enabled in **Settings** and keep **Preprocess Mode** on **`raw`** (default). For previously recorded trails, click **`Clean Spikes`** in the **Routes** tab.

### Large jumps / teleports aren't drawing immediately
* **Cause:** Single-frame outlier spikes are rejected by `SpikeFilter`, and genuine teleports require `Spike Confirm Frames` consecutive consistent readings (default: `3`).
* **Fix:** If your game uses very fast movement (vehicles, grappling hooks, flight), increase **`Max Speed (studs/s)`** in **Settings** (default `80.0`).

### Windows Native OCR fails to initialize
* **Cause:** The Windows English (`en-US`) OCR language pack is not installed on your system.
* **Fix:**
  * Install English (United States) in **Windows Settings → Time & Language → Language & region** to unlock ~5 ms native WinRT OCR.
  * When running from Python source with `ocr_engine = "auto"`, the app automatically falls back to **RapidOCR (ONNX)**.

### Multi-monitor or 125% / 150% DPI scaling misalignment
* The app enables **Per-Monitor V2 DPI Awareness** at startup and captures physical pixel coordinates across the full virtual desktop (`sct.monitors[0]`).
* If you change Windows display scaling or monitor arrangement while the app is open, restart Roblox Coordinate Trail and re-select your OCR region.

### Global hotkeys (`Ctrl + Shift + M/L/R/W`) don't respond
* Another application (such as GeForce Experience, Discord, or an overlay tool) may already have registered the same Win32 hotkey combination. Check `logs/latest.log` on startup to verify hotkey registration.

---

## Dual Diagnostic Logging (`logs/`)

Starting in **v1.0.2**, `src/app_logger.py` automatically records two synchronized log formats in the `logs/` folder (automatically pruning old logs to keep the **10 most recent sessions**):

| File | Purpose |
| :--- | :--- |
| `logs/latest.log` *(and `session_<timestamp>.log`)* | Human-readable timeline of startup config, focus changes, OCR misses/recoveries, teleports, spike filters, and 30-second health summaries. |
| `logs/latest_diagnostic.jsonl` *(and `diagnostic_<timestamp>.jsonl`)* | Machine-readable JSON Lines (one JSON object per line) including raw OCR text, fallback text, frame luminance stats (`mean`, `min`, `max`, `std`), capture rect, latency, RAM, and Windows handle count. |

### Reading the 30-Second Health Summary
Every 30 seconds, `CaptureWorker` writes a health line to `latest.log`:
```text
[2026-12-08 14:32:10.125] [INFO ] Health (30s): grabs=358 ocr=214 ok=210 misses=4 fb=2 spikes=0 resets=0 | avg=5.4ms | RAM=78.2MB handles=412 | status=Tracking Roblox
```
* **`grabs`** — Total screen captures in the last 30 s.
* **`ocr`** — Frames actually sent to OCR (lower than `grabs` when standing still thanks to frame-diff skipping).
* **`ok` / `misses` / `fb` / `spikes`** — Accepted coords, missed frames, automatic preprocess fallbacks used, and velocity spikes filtered.
* **`resets`** — Automatic `mss` or OCR engine recoveries triggered by black frames or 20+ consecutive misses.

### Reporting a Bug
When opening an issue on [GitHub Issues](https://github.com/BlackwellArchitecture/Roblox-Coordinate-Trail/issues), please attach **`logs/latest.log`** (and **`logs/latest_diagnostic.jsonl`** if the issue involves OCR parsing or capture stalls).
