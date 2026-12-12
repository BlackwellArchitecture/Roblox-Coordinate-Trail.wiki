<div align="center">

<img src="https://raw.githubusercontent.com/BlackwellArchitecture/Roblox-Coordinate-Trail/main/assets/minimap-icon.png" alt="Roblox Coordinate Trail" width="140" />

# Roblox Coordinate Trail Wiki

**Real-time Studs OCR, 2D/3D Route Mapper & Click-Through Minimap Overlay for Roblox**

[![GitHub Repo](https://img.shields.io/badge/Repository-BlackwellArchitecture%2FRoblox--Coordinate--Trail-181717?style=flat-square&logo=github)](https://github.com/BlackwellArchitecture/Roblox-Coordinate-Trail)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=flat-square&logo=windows)](https://github.com/BlackwellArchitecture/Roblox-Coordinate-Trail)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![UI](https://img.shields.io/badge/UI-PySide6%20(Qt6)-41CD52?style=flat-square&logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)

</div>

---

Welcome to the official documentation wiki for **Roblox Coordinate Trail** (`Roblox Coords Reader`)!

**Roblox Coordinate Trail** is a lightweight, external Windows desktop application that reads Roblox's built-in `Player Replication Focus` stud coordinates `(x, y, z)` using fast local **Windows Native WinRT OCR** (`~5 ms`, `~50–100 MB RAM`), plots your movement trail live in **2D and 3D**, and overlays a transparent, click-through **Minimap HUD** directly on top of your game.

> **100% External & Anti-Cheat Safe:** Uses only standard screen capture (`mss`), local OCR, and Win32 window/hotkey APIs (`RegisterHotKey`). **Zero memory reading, zero DLL injection, and zero low-level keyboard hooks.**

<div align="center">
  <img src="https://raw.githubusercontent.com/BlackwellArchitecture/Roblox-Coordinate-Trail/main/assets/screenshot.png" alt="Roblox Coordinate Trail Main Window" width="100%" />
</div>

---

## Documentation Index

| Page | Description |
| :--- | :--- |
| **[Installation & Setup](Installation-and-Setup)** | Prerequisites, running from Python or standalone `.exe`, enabling Roblox's `Ctrl + Shift + F3` debug HUD, and selecting the OCR capture region. |
| **[User Guide](User-Guide)** | Complete walkthrough of the 2D/3D/Split views, Live telemetry, Routes & Ghost overlays, Replay Scrubber, Waypoints, and Global Hotkeys. |
| **[Minimap Overlay](Minimap-Overlay)** | How to configure, position, resize, lock/unlock (`WS_EX_TRANSPARENT` click-through), and customize the in-game floating minimap. |
| **[OCR & Coordinate Parsing](OCR-and-Coordinate-Parsing)** | Deep dive into WinRT vs. RapidOCR, visual-row line reconstruction, slashed-zero (`9 → 0`) repair, sign-drop repair, and the velocity-aware `SpikeFilter`. |
| **[Configuration & Data Formats](Configuration-and-Data-Formats)** | Reference for `config.json`, performance profiles, `waypoints.json`, and exported `.json` / `.csv` route schemas. |
| **[Architecture](Architecture)** | System architecture diagram, decoupled producer-consumer threading model, module breakdown, and 10,000+ point rendering optimizations. |
| **[Building from Source](Building-from-Source)** | Building the standalone Windows `RobloxCoordsReader.exe` with `build_exe.py` and PyInstaller. |
| **[Troubleshooting & Logging](Troubleshooting-and-Logging)** | Fixing common issues and reading the dual human/JSONL diagnostic logs in `logs/`. |
| **[Changelog](Changelog)** | Version history and notable updates. |

---

## Quick Start (60 Seconds)

1. **Install & Launch:** Download `RobloxCoordsReader.exe` from Releases, or clone the repo and run `run.bat` (see [Installation & Setup](Installation-and-Setup)).
2. **Show Roblox Coordinates:** In any Roblox experience, press **`Ctrl + Shift + F3`** (or **`Shift + F3`**) to open the Streaming debug overlay and locate **`Player Replication Focus:`**.
3. **Select OCR Region:** Click **`Select OCR Region`** in the toolbar, drag a tight box around `(x: ..., y: ..., z: ...)`, verify the green OCR preview banner, and press **`Enter`**.
4. **Play & Map:** Focus Roblox — tracking starts automatically! Use **`Ctrl + Shift + L`** to unlock/move the minimap and **`Ctrl + Shift + W`** to drop waypoints on the fly.

---

## Global Hotkeys at a Glance

| Hotkey | Action |
| :--- | :--- |
| **`Ctrl + Shift + M`** | Toggle the **Minimap Overlay** on / off |
| **`Ctrl + Shift + L`** | **Lock / Unlock** the Minimap (`Locked` = click-through; `Unlocked` = drag & resize) |
| **`Ctrl + Shift + R`** | **Start / Pause** live OCR scanning |
| **`Ctrl + Shift + W`** | **Drop a Waypoint** at your current `(x, y, z)` coordinates |
