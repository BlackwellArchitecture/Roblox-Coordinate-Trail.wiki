# Minimap Overlay

The **Minimap Overlay** (`src/widgets/minimap_overlay.py`) is a lightweight, frameless, translucent, always-on-top HUD that floats over Roblox so you can navigate your trail, ghost routes, and waypoints without alt-tabbing.

---

## Locked vs. Unlocked Mode

| Mode | Behavior |
| :--- | :--- |
| **Locked (Default)** | Applies Win32 `WS_EX_TRANSPARENT` to the overlay window. The minimap is **100% click-through** — mouse clicks, camera drags, and scroll events pass straight through to Roblox. |
| **Unlocked** | Removes click-through so you can **drag anywhere** inside the minimap to reposition it and **drag the bottom-right resize handle** to change its dimensions. Position and size are automatically saved to `config.json`. |

### Fast Positioning Workflow
1. While in Roblox, press **`Ctrl + Shift + L`** to **Unlock** the minimap.
2. Drag it to your preferred screen corner and resize from the bottom-right corner.
3. Press **`Ctrl + Shift + L`** again to **Lock** it back into click-through mode.
4. Press **`Ctrl + Shift + M`** at any time to hide or show the overlay.

---

## Display Options (Minimap Tab)

All settings are persisted under `minimap` in `config.json`:

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Enabled** (`enabled`) | `true` | Shows or hides the minimap overlay. |
| **Locked / Click-Through** (`locked`) | `true` | Toggles `WS_EX_TRANSPARENT` click-through mode. |
| **Only Show When Roblox Active** (`only_when_roblox_active`) | `true` | Automatically hides the minimap when you alt-tab away from Roblox. |
| **Opacity** (`opacity`) | `0.88` | Window translucency (`0.2`–`1.0`). |
| **Auto-Fit** (`auto_fit`) | `true` | Automatically scales the view to fit the entire active trail (and visible ghost routes). |
| **Follow Player** (`follow_player`) | `true` | Centers the camera on your current position when `Auto-Fit` is off. |
| **Zoom (px/stud)** (`zoom`) | `1.0` | Manual zoom level used when `Auto-Fit` is disabled. |
| **Color Mode** (`color_mode`) | `"elevation"` | Colorizes the trail by `"elevation"`, `"speed"`, or `"solid"`. |
| **Show Grid** (`show_grid`) | `true` | Draws a subtle stud reference grid behind the trail. |
| **Show Coordinates Footer** (`show_coords`) | `true` | Displays live `(X, Y, Z)` stud coordinates at the bottom of the minimap. |
| **Trailing-Window Only** (`show_trail_only`) | `false` | When enabled, only renders the last `trail_seconds` of movement (useful for long exploration runs). |
| **Trail Window (seconds)** (`trail_seconds`) | `60.0` | Duration of the rolling trail window when `show_trail_only` is active. |

---

## Visual Elements Rendered on the Minimap

* **Active Trail:** Drawn with 24-bin precomputed color LUTs and LOD decimation (`400` points in Balanced, `220` in Max FPS, unlimited in Off) for zero stutter.
* **Teleport Connectors:** Confirmed teleports/respawns break the solid path and draw a subtle dashed connector.
* **Ghost Routes:** Any visible comparison routes loaded in the **Routes** tab are rendered underneath your live trail in their assigned colors.
* **Waypoints:** Both Temporary and Persistent waypoints appear as labeled color-coded markers.
* **Player Marker & Heading Arrow:** Indicates your live position and recent movement direction.

---

## Fullscreen Note

Windows overlays work best when Roblox is running in **Windowed** or **Borderless Fullscreen** mode (Roblox's default fullscreen on Windows 10/11 uses DWM flip-model borderless presentation, which displays always-on-top overlays cleanly).
