# CLAUDE.md

This file provides guidance for Claude Code when working with the Brickrail codebase.

## Project Overview

Brickrail is a LEGO train automation software for the PoweredUp ecosystem. It enables users to automate train movement, manage motorized switches and level crossings, schedule routes, and detect train positions via color sensors.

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
- `ble-server/` - Python BLE server
  - `ble_server.py` - WebSocket server (port 64569)
  - `ble_hub.py` - BLE hub interface
  - `hub_programs/` - MicroPython firmware for LEGO hubs
- `firmware/` - Pre-built hub firmware files

## Tech Stack

| Component | Language | Framework |
|-----------|----------|-----------|
| BLE Server | Python 3.10 | pybricksdev, websockets |
| Hub Firmware | MicroPython | pybricks |
| GUI Application | GDScript | Godot Engine 3.5 |

## Build Commands

### Python BLE Server
```bash
# Install dependencies
pip install -r requirements.txt

# Build standalone executable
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

Integration tests are located in `ble-server/`:
```bash
python ble-server/test_connection.py
python ble-server/test_smart_train.py
python ble-server/test_layout_controller.py
python ble-server/test_io_hub.py
```

## Key Dependencies

- **pybricksdev** (1.0.0a50): Hub communication and firmware upload
- **bleak** (0.22.0): BLE communication library
- **websockets** (11.0.3): WebSocket server/client for GUI-server IPC
- **mpy-cross-v6** (1.0.1): MicroPython cross-compiler

## Important Notes

- Python 3.10 is required (not 3.11+)
- Godot 3.5 is used (not Godot 4.x)
- The GUI automatically starts the BLE server as a subprocess
- BLE server communicates with GUI via WebSocket on localhost:64569
- Hub firmware is MicroPython-based and runs on LEGO PoweredUp hubs
- Practical limit is 7-8 simultaneous BLE hub connections
