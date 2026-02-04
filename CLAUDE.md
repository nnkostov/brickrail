# CLAUDE.md

This file provides guidance for Claude Code when working with the Brickrail codebase.

## Project Overview

Brickrail is a LEGO train automation software for the PoweredUp ecosystem. It enables users to automate train movement, manage motorized switches and level crossings, schedule routes, and detect train positions via color sensors. Current version: `1.0.1-dev` (tracked in `version.txt`).

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Brickrail GUI (Godot 3.5)                              │
│  - Route planning & scheduling                          │
│  - Layout visualization                                 │
│  - Device management UI                                 │
└─────────────────┬───────────────────────────────────────┘
                  │ WebSocket (localhost:64569)
┌─────────────────▼───────────────────────────────────────┐
│  BLE Server (Python 3.10)                               │
│  - Hub lifecycle management                             │
│  - Protocol encoding/decoding                           │
│  - RPC command handling                                 │
└─────────────────┬───────────────────────────────────────┘
                  │ Bluetooth Low Energy
         ┌────────┴─────────┐
    ┌────▼──────┐     ┌─────▼─────┐
    │Smart Train│     │ Layout    │
    │  Hub      │     │Ctrl Hub   │
    │MicroPython│     │MicroPython│
    └───────────┘     └───────────┘
```

## Project Structure

- `brickrail-gui/` - Godot 3.5 GUI application (GDScript)
  - `gui/` - Main UI components
  - `ble/` - BLE communication layer and WebSocket client
  - `layout/` - Train layout representation (tracks, blocks, routes, switches)
  - `devices/` - Device abstractions (trains, layout controllers)
  - `tools/` - Utility scripts (`await.gd`, `hub_programs.gd`)
  - `addons/` - Godot plugins (gs_logger)
  - `brickrail-layouts/` - Sample layout files (`.brl`)
- `ble-server/` - Python BLE server
  - `ble_server.py` - WebSocket server (port 64569)
  - `ble_hub.py` - BLE hub interface and binary protocol
  - `ble_project.py` - Hub registry and queue management
  - `hub_programs/` - MicroPython firmware for LEGO hubs
  - `test_*.py` - Integration test scripts
- `firmware/` - Pre-built hub firmware files (CityHub, TechnicHub, EssentialHub, PrimeHub)
- `.github/workflows/build.yml` - CI/CD pipeline

## Tech Stack

| Component | Language | Framework |
|-----------|----------|-----------|
| BLE Server | Python 3.10 | pybricksdev, websockets, asyncio |
| Hub Firmware | MicroPython | pybricks |
| GUI Application | GDScript | Godot Engine 3.5 |

## Build Commands

### Python BLE Server
```bash
pip install -r requirements.txt
pyinstaller ble_server-linux.spec    # Linux
pyinstaller ble_server-windows.spec  # Windows
```

### Godot GUI
```bash
cd brickrail-gui
godot -v --export-debug "Linux/X11" ../build/Brickrail.x86_64    # Linux
godot -v --export-debug "Windows Desktop" ../build/Brickrail.exe  # Windows
```

## Testing

Integration tests require physical LEGO hardware and are in `ble-server/`:
```bash
python ble-server/test_connection.py
python ble-server/test_smart_train.py
python ble-server/test_layout_controller.py
python ble-server/test_io_hub.py
```

## GDScript Autoloads (Singletons)

Defined in `brickrail-gui/project.godot`:

| Singleton | Path | Purpose |
|-----------|------|---------|
| `LayoutInfo` | `layout/layout_info.gd` | Layout state, serialization, load/save |
| `Devices` | `devices/devices.tscn` | Device registry and factory |
| `Settings` | `gui/settings.gd` | Persistent settings (hub hashes, positions) |
| `Tools` | `tools/tools.gd` | General utilities |
| `GuiApi` | `gui/gui_api.gd` | GUI feedback bridge |
| `Await` | `tools/await.gd` | Async/coroutine utilities |
| `Logger` | `addons/gs_logger/logger.gd` | Logging |
| `HubPrograms` | `tools/hub_programs.gd` | Hub program management |

## GDScript Patterns

- **Signals** for loose coupling: `signal data_received(key, data)`
- **Coroutines** via `yield()` (Godot 3.5 style, not `await`): `yield(obj, "signal_name")`
- **Await utilities**: `Await.first_signal()`, `Await.with_timeout()`, `Await.any()`
- **Scene instantiation**: `preload("res://path.tscn").instance()` with `.add_child()`
- **Class extension**: `extends Reference` for data objects, `extends Node`/`Node2D` for scene objects

## WebSocket RPC Protocol

GUI and BLE server communicate via JSON over WebSocket on `localhost:64569`.

**Command (GUI -> Server):**
```json
{"hub": "train0", "func": "method_name", "args": [arg1, arg2], "return_id": "unique_id"}
```

**Response (Server -> GUI):**
```json
{"key": "return_id_or_event", "hub": "hub_name", "data": result_value}
```

Key commands: `add_hub`, `remove_hub`, `rename_hub`, `start_logfile`.

## Hub Binary Protocol

Communication between BLE server and MicroPython hubs uses binary messages:
- Message format: `[length][message_type_id][data...][checksum][end_marker]`
- Message types: RPC (17), SYS (18), STORE (19)
- System codes: STOP (0), READY (1), ALIVE/heartbeat (2), VERSION (3)
- Attribute hashing via XOR and modular checksums to reduce message size

## Layout File Format

Layout files (`.brl`) are JSON with two top-level keys:
- `"devices"` - trains, controllers, switches, color configs
- `"layout"` - grid dimensions (`nx`, `ny`), tracks, blocks, train positions

Loading uses a two-pass approach: first pass creates track objects, second pass resolves connections and references. Backward compatibility is maintained by checking for field existence before loading.

## CI/CD Pipeline

GitHub Actions workflow (`.github/workflows/build.yml`):
1. **Build BLE server** - parallel Linux/Windows PyInstaller builds
2. **Build GUI** - Godot exports using `barichello/godot-ci:3.5` container
3. **Package** - combines GUI + BLE server + firmware + license
4. **Release** - creates GitHub release on tags, appends git SHA for non-release builds

## Key Dependencies

- **pybricksdev** (1.0.0a50): Hub communication and firmware upload
- **bleak** (0.22.0): BLE communication library
- **websockets** (11.0.3): WebSocket server/client for GUI-server IPC
- **mpy-cross-v6** (1.0.1): MicroPython cross-compiler
- **numpy** (1.25.0) / **matplotlib** (3.7.2): Color buffer analysis and debugging

## Important Notes

- Python 3.10 is required (not 3.11+)
- Godot 3.5 is used (not Godot 4.x)
- The GUI automatically starts the BLE server as a subprocess
- BLE server communicates with GUI via WebSocket on localhost:64569
- Hub firmware is MicroPython-based and runs on LEGO PoweredUp hubs
- Practical limit is 7-8 simultaneous BLE hub connections (hardware/OS constraint)
- `OS.has_feature("standalone")` distinguishes dev vs packaged builds in GDScript
- Hub programs are hash-tracked; re-downloaded only when source changes
- Single-element arrays are unpacked to primitives in JSON serialization — workaround: duplicate the element
- Emergency stop triggers automatically on unexpected hub disconnect during active control
