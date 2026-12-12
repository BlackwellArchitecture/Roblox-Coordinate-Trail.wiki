# Architecture

**Roblox Coordinate Trail** uses a decoupled **producer-consumer** architecture separating background screen capture/OCR from the Qt6 UI thread. Screen grabbing and OCR never block UI rendering, and heavy 2D/3D redraws never delay coordinate capture.

---

## System Dataflow

```mermaid
flowchart LR
    subgraph OS["Windows OS / Roblox"]
        RBLX["Roblox Debug HUD<br/>(Player Replication Focus)"]
        WIN32["Win32 API<br/>(Foreground / DPI / RegisterHotKey)"]
    end

    subgraph Worker["Background QThread (src/capture_worker.py)"]
        MSS["mss Screen Grab<br/>(ROI Crop)"]
        DIFF["Grayscale Frame-Diff<br/>(Idle Skipper + Heartbeat)"]
        OCR["OcrManager<br/>(WinRT Native / RapidOCR)"]
        PARSE["coord_parser.py<br/>(Regex + Sign/Slashed-0 Repair + SpikeFilter)"]
    end

    subgraph Core["State & Persistence"]
        ROUTE["RouteSession<br/>(src/route_store.py)"]
        WP["WaypointStore<br/>(src/waypoint_store.py)"]
        CFG["AppConfig<br/>(src/config.py)"]
        LOG["AppLogger<br/>(src/app_logger.py)"]
    end

    subgraph UI["Qt6 Main Thread (src/main_window.py)"]
        V2D["Route2DView<br/>(2D Top-Down)"]
        V3D["Route3DView<br/>(NumPy 3D Projection)"]
        MM["MinimapOverlay<br/>(Click-Through HUD)"]
        OPT["render_opt.py<br/>(LOD + 24-Bin LUT Paths)"]
    end

    RBLX --> MSS
    WIN32 -->|"Focus Gate & Window Rect"| MSS
    MSS --> DIFF -->|"Changed / Heartbeat"| OCR --> PARSE
    PARSE -->|"Signal: coord_received"| ROUTE
    Worker -->|"Events & 30s Health"| LOG
    ROUTE --> OPT
    WP --> V2D & V3D & MM
    OPT --> V2D & V3D & MM
    WIN32 -->|"WM_HOTKEY"| UI
    CFG <--> UI
```

---

## Threading & UI Coalescing

1. **Background Capture Thread (`CaptureWorker(QThread)`):**
   Runs the capture → diff → OCR → parse → spike-filter loop at the configured `poll_hz`. Communicates with the UI exclusively via Qt signals:
   * `coord_received(x, y, z, is_teleport, raw_text, latency_ms)`
   * `telemetry_updated(status, roblox_active, fg_process, actual_hz, latency_ms, cpu_pct, ram_mb, engine_name)` (~2.8 Hz)
   * `preview_updated(qimage, ocr_text, note)` (~4 Hz)
2. **Coalesced UI Flush (`50 ms` `QTimer`):**
   Incoming coordinates mark the views and stats dirty rather than forcing immediate synchronous repaints on every OCR frame. A `50 ms` timer coalesces updates (~20 FPS max UI refresh), keeping CPU low and preventing lag spikes on 10,000+ point trails.

---

## High-FPS Rendering Engine (`src/render_opt.py`)

To render massive exploration trails smoothly without requiring OpenGL drivers:
* **24-Bin Precomputed Color LUTs:** `ELEVATION_LUT` and `SPEED_LUT` precompute 24 `QColor` buckets from `src/color_utils.py`, avoiding thousands of per-frame `QColor` allocations.
* **Batched `QPainterPath` Drawing:** Line segments sharing a color bin are batched into a single `QPainterPath` draw call.
* **Uniform-Stride LOD Decimation (`decimate_points`):** Preserves first/last points and teleport boundaries without modifying the underlying recorded route:
  * `off`: Full fidelity (all points)
  * `balanced`: `1,200` points in 2D/3D, `400` in Minimap
  * `max_fps`: `550` points in 2D/3D, `220` in Minimap (disables glow/AA on large trails)
* **Vectorized 3D Projection (`src/widgets/route_3d_view.py`):** Projects `(X, Y, Z)` vertices through a perspective camera using NumPy matrix operations, then draws with `QPainter`.

---

## Module Breakdown

| Module | Responsibility |
| :--- | :--- |
| `main.py` | Enables Per-Monitor V2 DPI awareness, sets app icon/metadata, and launches `MainWindow`. |
| `src/config.py` | `RegionRect`, `MinimapConfig`, and `AppConfig` dataclasses; frozen-mode `APP_DIR` / `RESOURCE_DIR` resolution; `config.json` load/save. |
| `src/capture_worker.py` | Background `QThread` handling focus gating, `mss` capture, grayscale frame-diff + heartbeat, OCR + automatic preprocess fallback, self-recovery, and telemetry/health logging. |
| `src/ocr_engine.py` | Image preprocessing (`raw` / `soft_inv`), `WinRTOcrBackend` with visual-row line reconstruction, lazy `RapidOcrBackend`, and `OcrManager`. |
| `src/coord_parser.py` | Text normalization, 3-strategy `parse_roblox_coords()`, `Player Region` & `INT32_MAX` rejection, `repair_sign_axis()`, `repair_slashed_zero_axis()`, and `SpikeFilter`. |
| `src/route_store.py` | `RoutePoint`, `RouteSession`, `RouteStats`; distance/speed/elevation gain math; post-scan `clean_spikes()`; JSON & CSV import/export. |
| `src/waypoint_store.py` | `Waypoint` model, 8 color presets, and `waypoints.json` persistence for persistent markers. |
| `src/render_opt.py` | 24-bin `ELEVATION_LUT` / `SPEED_LUT` and `decimate_points()` / `lod_limits()` helpers. |
| `src/color_utils.py` | Multi-stop gradient definitions (`ELEVATION_STOPS`, `SPEED_STOPS`) and interpolation. |
| `src/window_monitor.py` | Pure `ctypes` Win32 helpers for foreground process/title detection, Roblox window rect lookup, primary screen size, and Per-Monitor V2 DPI awareness. |
| `src/hotkeys.py` | `QAbstractNativeEventFilter` wrapping Win32 `RegisterHotKey` / `WM_HOTKEY` (hook-free global hotkeys). |
| `src/app_logger.py` | Thread-safe dual logger writing human-readable `.log` and structured `.jsonl` files with automatic rotation (keeps last 10 sessions). |
| `src/main_window.py` | Dark-themed Qt6 main window with toolbar, 5 sidebar tabs, 2D/3D splitter, and post-scan timeline replay scrubber. |
| `src/widgets/route_2d_view.py` | Interactive 2D X/Z map with pan, zoom, adaptive grid, scale bar, hover tooltips, ghost routes, and waypoints. |
| `src/widgets/route_3d_view.py` | Pure NumPy + `QPainter` 3D perspective viewer with orbit/pan/zoom, camera presets, drop-lines, and XYZ gizmo. |
| `src/widgets/minimap_overlay.py` | Frameless, translucent, always-on-top overlay with `WS_EX_TRANSPARENT` click-through lock and drag/resize handles. |
| `src/widgets/region_selector.py` | Full-virtual-desktop DPI-aware snipping overlay with live OCR verification and Roblox-window relative anchoring. |
