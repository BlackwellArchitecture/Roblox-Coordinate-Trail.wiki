# Configuration & Data Formats

All user settings, saved routes, waypoints, and diagnostic logs are stored locally as plain human-readable files.

---

## File Locations

`src/config.py` resolves `APP_DIR` automatically depending on how you run the app:

| Mode | `APP_DIR` Location |
| :--- | :--- |
| **Python Source (`main.py` / `run.bat`)** | Repository root directory |
| **Standalone Executable (`RobloxCoordsReader.exe`)** | The folder containing `RobloxCoordsReader.exe` |

Files created in `APP_DIR`:
* `config.json` — Application, OCR, filter, viewer, and minimap settings
* `waypoints.json` — Persistent waypoints
* `routes/` — Saved `.json` and `.csv` route files
* `logs/` — Human-readable `.log` and structured `.jsonl` diagnostic logs (keeps the 10 most recent sessions)

---

## `config.json` Reference

Created automatically on first launch with these defaults:

```json
{
  "region": {
    "left": 2070,
    "top": 1045,
    "width": 440,
    "height": 120,
    "relative_to_roblox": false
  },
  "minimap": {
    "enabled": true,
    "locked": true,
    "only_when_roblox_active": true,
    "x": 36,
    "y": 80,
    "width": 280,
    "height": 280,
    "opacity": 0.88,
    "zoom": 1.0,
    "auto_fit": true,
    "follow_player": true,
    "color_mode": "elevation",
    "show_grid": true,
    "show_coords": true,
    "show_trail_only": false,
    "trail_seconds": 60.0
  },
  "poll_hz": 12.0,
  "performance_profile": "balanced",
  "ocr_engine": "auto",
  "only_when_roblox_active": true,
  "preprocess_scale": 2.5,
  "preprocess_mode": "raw",
  "min_move_studs": 0.25,
  "max_speed_studs_s": 80.0,
  "spike_confirm_frames": 3,
  "repair_slashed_zero": true,
  "viewer_color_mode": "elevation",
  "viewer_view_mode": "split",
  "render_optimization": "balanced",
  "auto_save_routes": true
}
```

### Performance Profiles

| Profile | `poll_hz` | `preprocess_scale` | Recommended Use |
| :--- | :--- | :--- | :--- |
| `ultra_light` | `5.0 Hz` | `2.0×` | Minimal CPU usage on low-end laptops or long AFK/exploration sessions |
| `balanced` *(default)* | `12.0 Hz` | `2.5×` | Best balance of responsiveness, accuracy, and ~1–3% CPU |
| `high_speed` | `25.0 Hz` | `2.0×` | High-speed vehicles, flight, or tight speedrun line analysis |
| `custom` | User-defined (`1–60 Hz`) | User-defined (`1.0–4.0×`) | Manual tuning |

---

## Saved Route Formats (`routes/`)

### JSON Format (`.json`)
Preserves full route metadata, summary statistics, and all points:

```json
{
  "version": 1,
  "name": "Route 2026-12-08 14-30-00",
  "created_at": "2026-12-08 14:30:00",
  "notes": "",
  "color": "#00E5FF",
  "summary": {
    "points": 1420,
    "duration_sec": 185.42,
    "distance_2d_studs": 2145.67,
    "distance_3d_studs": 2298.12,
    "max_speed_studs_s": 34.81
  },
  "points": [
    {
      "t": 0.0,
      "x": 37.51,
      "y": 645.43,
      "z": -84.6,
      "speed": 0.0,
      "tp": false
    }
  ]
}
```

### CSV Format (`.csv`)
Ideal for spreadsheets, Python/pandas analysis, or importing 3D paths into Blender:

```csv
t_sec,x_studs,y_studs,z_studs,speed_studs_s,is_teleport
0.0000,37.510,645.430,-84.600,0.000,0
0.0842,38.820,645.430,-84.110,16.612,0
```

Both `.json` and `.csv` files can be loaded back into the app as **Ghost Comparison Routes**.

---

## Waypoints Format (`waypoints.json`)

Only **Persistent** waypoints (`persistent: true`) are written to `waypoints.json`:

```json
{
  "version": 1,
  "waypoints": [
    {
      "id": "a1b2c3d4e5",
      "name": "Summit Checkpoint",
      "x": 124.5,
      "y": 812.25,
      "z": -402.1,
      "color": "#FBBF24",
      "persistent": true,
      "visible": true,
      "created_at": "2026-12-08 14:35:10"
    }
  ]
}
```
