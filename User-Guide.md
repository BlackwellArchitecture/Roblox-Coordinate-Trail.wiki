# User Guide

This page explains every part of the **Roblox Coordinate Trail** interface, including the 2D/3D viewers, sidebar tabs, route comparison, replay scrubber, waypoints, and global hotkeys.

---

## Main Window Layout

The main window (`1340 × 820` default, dark theme) is organized into four areas:

1. **Top Toolbar:** Quick actions for `Select OCR Region`, `Start / Pause` scanning, view mode toggles (`2D`, `3D`, `Split`), color mode selector (`Elevation`, `Speed`, `Solid`), Minimap toggle/lock, and the live status badge (`Tracking Roblox`, `Waiting for Roblox`, `Idle (stationary)`, `Paused`).
2. **Main Viewport:** Displays the **2D Top-Down Map**, the **Interactive 3D View**, or both side-by-side in **Split View**.
3. **Right Sidebar (5 Tabs):** `Live`, `Routes`, `Waypoints`, `Minimap`, and `Settings`.
4. **Bottom Replay Scrubber:** Post-scan timeline slider and playback controls for stepping through any recorded or loaded route.

---

## Viewport Modes & Controls

### 2D Top-Down View (`X / Z` Plane)
Plots your horizontal movement in studs with adaptive grid lines and a dynamic scale bar.

| Action | Control |
| :--- | :--- |
| **Pan** | Left-click + drag |
| **Zoom** | Mouse wheel |
| **Inspect Point** | Hover over the trail for coordinate & speed tooltips |
| **Reset / Fit View** | Fit button in view controls |

### Interactive 3D View (`X, Y-up, Z`)
A hardware-agnostic pure NumPy + `QPainter` 3D perspective renderer (no OpenGL driver issues) with an XYZ orientation gizmo and optional elevation drop-lines.

| Action | Control |
| :--- | :--- |
| **Orbit Camera** | Left-click + drag |
| **Pan Camera** | Right-click (or Middle-click) + drag |
| **Zoom** | Mouse wheel |
| **Camera Presets** | `Iso`, `Top`, `Front`, `Side`, `Fit` |

### Color Gradient Modes
Switch how trails are colored at any time:
* **Elevation (`Y`):** Maps vertical height (`min_y` → `max_y`) across a smooth multi-stop gradient — ideal for obbies, climbing games, and multi-floor maps.
* **Speed (`studs/s`):** Highlights sprints, vehicles, boosts, and slow technical sections.
* **Solid:** Uses a single solid trail color for maximum contrast against ghost overlays.

---

## Sidebar Tabs

### 1. Live Tab
* **Current Coordinates:** Large readout of live `X`, `Y`, `Z` in studs.
* **Session Telemetry:** Point count, elapsed duration, 2D & 3D distance traveled (studs), current/average/max speed (`studs/s`), elevation range (`min Y` / `max Y`), and total elevation gain.
* **OCR Live Preview (~4 Hz):** Shows the exact cropped image being fed to OCR, the raw recognized text, parse status (`OK`, `OK [fix]`, `OK [soft_inv]`, or filtered reason), active OCR engine, actual OCR Hz, latency (ms), CPU %, and RAM (MB).

### 2. Routes Tab
* **Save Current Route:** Save your active recording to `routes/` as:
  * **`.json`** — Full route metadata, summary stats, and all points.
  * **`.csv`** — Tabular format (`t_sec, x_studs, y_studs, z_studs, speed_studs_s, is_teleport`) ready for Excel, Python, or Blender.
* **Load / Overlay Ghost Routes:** Load one or more saved `.json` or `.csv` routes simultaneously. Each ghost route is assigned a distinct high-contrast color from the 8-color comparison palette (`Cyan`, `Orange`, `Lime`, `Magenta`, `Amber`, `Coral Red`, `Sky Blue`, `Mint`) and can be toggled on/off or recolored.
* **Clean Spikes:** Re-runs the slashed-zero repair and velocity `SpikeFilter` over the active route in one click, reporting how many points were repaired or removed.
* **Clear Route:** Resets the active route (and clears **Temporary** waypoints while keeping **Persistent** waypoints intact).

### 3. Waypoints Tab
Mark important landmarks — spawns, checkpoints, loot locations, portals, or boss arenas — visible across **2D**, **3D**, and **Minimap** views.

* **Instant Drop:** Press **`Ctrl + Shift + W`** while playing Roblox to drop a waypoint at your current `(x, y, z)` position.
* **Manual Entry:** Enter custom `Name`, `X`, `Y`, `Z`, and pick from 8 color presets (`Amber`, `Crimson`, `Emerald`, `Cyan`, `Violet`, `Orange`, `Pink`, `White`) or a custom color.
* **Temporary vs. Persistent:**
  * **Temporary:** Session-only; automatically cleared when you clear the active route.
  * **Persistent:** Automatically saved to `waypoints.json` and reloaded every time you launch the app.
* Toggle visibility per waypoint or delete individual markers.

### 4. Minimap Tab
Controls every aspect of the floating overlay (see **[Minimap Overlay](Minimap-Overlay)** for full details).

### 5. Settings Tab
* **Performance Profile:**
  * `Ultra-Light` (`5 Hz`, scale `2.0×`) — lowest CPU usage.
  * `Balanced` (`12 Hz`, scale `2.5×`) — recommended default (`~1–3%` CPU).
  * `High-Speed` (`25 Hz`, scale `2.0×`) — smoother curves for fast vehicles/movement.
  * `Custom` — manually tune poll rate (`Hz`) and preprocess scale (`1.0×`–`4.0×`).
* **OCR Engine:** `auto` (WinRT preferred, RapidOCR fallback), `winrt`, or `rapidocr`.
* **Preprocess Mode:** `raw` (dark-padded, best for Roblox's slashed zero) or `soft_inv` (contrast-stretched inverted grayscale). Note: whichever you pick, the worker automatically tries the alternate mode on any missed frame.
* **Focus Gating:** `Only scan when Roblox is active` (default: enabled, `0%` OCR CPU when alt-tabbed).
* **Route Filtering:**
  * `Min Move (studs)` — ignores micro-jitter below this threshold (default `0.25`).
  * `Max Speed (studs/s)` — velocity ceiling for spike rejection (default `80.0`).
  * `Spike Confirm Frames` — consecutive frames needed to accept a genuine teleport/respawn (default `3`).
  * `Repair slashed '0' misread as '9'` — enabled by default.
* **Rendering Optimization (LOD):**
  * `Off` — full fidelity (all points drawn with batched `QPainterPath`).
  * `Balanced` (default) — 1,200 points in 2D/3D, 400 in Minimap.
  * `Max FPS` — 550 points in 2D/3D, 220 in Minimap, minimal effects.
* **Auto-Save Routes:** Automatically saves recorded sessions.

---

## Post-Scan Timeline Replay Scrubber

At the bottom of the main window, the timeline scrubber lets you review any recorded or loaded run:
* **Drag the slider** to scrub to any point in time — the 2D, 3D, and Minimap views plus live stats update to show your exact position and progress up to that timestamp.
* **Play / Pause** to animate the run smoothly at variable playback speed.

---

## Global Hotkeys

Registered via Win32 `RegisterHotKey` on the main window HWND (no low-level keyboard hooks, 100% anti-cheat safe):

| Hotkey | Action |
| :--- | :--- |
| **`Ctrl + Shift + M`** | Show / Hide the **Minimap Overlay** |
| **`Ctrl + Shift + L`** | **Lock / Unlock** the Minimap (click-through vs. drag & resize) |
| **`Ctrl + Shift + R`** | **Start / Pause** live OCR scanning |
| **`Ctrl + Shift + W`** | **Drop a Waypoint** at your current live coordinates |
