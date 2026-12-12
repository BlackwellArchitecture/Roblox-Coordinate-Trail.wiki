# Installation & Setup

This guide covers everything you need to install **Roblox Coordinate Trail**, enable Roblox's built-in coordinate readout, and configure your OCR capture region.

---

## System Requirements

| Requirement | Details |
| :--- | :--- |
| **Operating System** | **Windows 10 (1703+)** or **Windows 11** — required for Per-Monitor V2 DPI awareness, Windows Native WinRT OCR, and Win32 click-through overlays (`WS_EX_TRANSPARENT`). |
| **Python (Source Install)** | **Python 3.10 or newer** (not required if using the standalone `.exe`). |
| **OCR Language Pack** | Windows English (`en-US`) OCR language pack is recommended for ~5 ms native OCR. If missing, the Python install automatically falls back to RapidOCR (ONNX). |
| **Supported Roblox Clients** | Standard Roblox Player (`RobloxPlayerBeta.exe`), Roblox Launcher (`RobloxPlayerLauncher.exe`), **Roblox Studio** (`RobloxStudioBeta.exe`), and **Microsoft Store / UWP Roblox** (`ApplicationFrameHost.exe` with window title `Roblox`). |

---

## Option A: Run from Standalone Executable (Recommended for Most Users)

1. Download **`RobloxCoordsReader.exe`** from the repository's **Releases** page (or build it yourself via [Building from Source](Building-from-Source)).
2. Place `RobloxCoordsReader.exe` in its own folder (for example, `C:\Tools\RobloxCoordsReader\`).
   - On first run, the app automatically creates `config.json`, `waypoints.json`, `routes/`, and `logs/` next to the `.exe`.
3. Double-click **`RobloxCoordsReader.exe`** to launch.

---

## Option B: Run from Python Source

1. Clone the repository:

   ```powershell
   git clone https://github.com/BlackwellArchitecture/Roblox-Coordinate-Trail.git
   cd Roblox-Coordinate-Trail
   ```

2. Create and activate a virtual environment, then install dependencies:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Launch the application:
   - **Without console window:** Double-click **`run.bat`** (automatically uses `.venv\Scripts\pythonw.exe`, or falls back to `RobloxCoordsReader.exe` or `py main.py`).
   - **From PowerShell:**
     ```powershell
     .\.venv\Scripts\python.exe main.py
     ```

---

## Enabling Roblox's Coordinate Display

Roblox includes a built-in Streaming/Network debug HUD that prints your exact 3D stud coordinates in real time:

1. Launch Roblox and join any experience.
2. Press **`Ctrl + Shift + F3`** (on some keyboards or Roblox builds, **`Shift + F3`**).
3. Look for the **Streaming** panel and locate the **`Player Replication Focus:`** readout:
   ```text
   Player Replication Focus:
   (x: 37.51, y: 645.43, z: -84.60)
   ```

> **Note:** Below `Player Replication Focus:` you may also see `Player Region:` (three integers like `(x: 90, y: 18, z: -9)`) and `Last Known Server Stream Center:`. You do **not** need to worry if those appear in your capture box — the parser explicitly blacklists them (see [OCR & Coordinate Parsing](OCR-and-Coordinate-Parsing)).

---

## Selecting the OCR Capture Region

1. Make sure Roblox's Streaming HUD is visible on screen.
2. In Roblox Coordinate Trail, click **`Select OCR Region`** in the top toolbar.
3. A full-virtual-desktop snipping overlay appears (supports multi-monitor setups and 125%/150% DPI scaling).
4. **Click and drag a tight box** around the `(x: ..., y: ..., z: ...)` coordinate line under `Player Replication Focus:`.
   - Including the `Player Replication Focus:` label above it is also supported and acts as an explicit anchor.
5. Check the **live OCR verification banner** at the top of the overlay:
   - **Green:** Coordinates parsed successfully — e.g. `Parsed: (37.51, 645.43, -84.60)`.
   - **Red / Yellow:** Adjust your box so the text isn't clipped on the left or right (leave a little breathing room for 4-digit negative coordinates like `-1811.61`).
6. *(Optional)* Check **`Anchor relative to Roblox window`** if you play in Windowed mode and move the Roblox window around on your desktop.
7. Press **`Enter`** or click **`Confirm Region`**.

Your region is saved immediately to `config.json`, and tracking begins automatically as soon as you focus Roblox.

---

## Next Steps

* Learn all controls and views in the **[User Guide](User-Guide)**.
* Customize your in-game HUD in **[Minimap Overlay](Minimap-Overlay)**.
