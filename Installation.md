# Installation

## Requirements

| Component | Windows | macOS | Linux |
|-----------|---------|-------|-------|
| `catpaq.exe` / `catpaq` | ✔ | ✔ | ✔ |
| `zpaqfranz.exe` | ✔ required | ✔ required | ✔ required |
| `zpaqfranz.dll` | ✔ required | ✗ not used | ✗ not used |

All files must be placed in the **same folder**. No installer is required.

---

## First run — Windows

1. Copy `catpaq.exe`, `zpaqfranz.exe` and `zpaqfranz.dll` into the same folder (e.g. `C:\Tools\catpaq\`).
2. Double-click `catpaq.exe`.
3. On startup, Catpaq checks for the presence and integrity (SHA-256) of both `zpaqfranz.exe` and `zpaqfranz.dll`.
   - If either file is missing, a dialog will offer to **download them automatically** from the official GitHub release page.
   - If the hashes do not match the expected values, the Open button is disabled. In this case, download the correct version manually.

## First run — macOS

1. Copy `catpaq` and `zpaqfranz` into the same folder.
2. Make both files executable: `chmod +x catpaq zpaqfranz`
3. On macOS you may need to allow the apps through Gatekeeper the first time.

## First run — Linux

1. Copy `catpaq` and `zpaqfranz` into the same folder.
2. Make both files executable: `chmod +x catpaq zpaqfranz`
3. Launch `./catpaq`.

---

## Configuration file

Catpaq stores its settings in a single INI file:

| Platform | Path |
|----------|------|
| Windows | `catpaq.ini` (same folder as the executable) |
| macOS | `~/Library/Application Support/catpaq/catpaq.ini` |
| Linux | `~/.config/catpaq/catpaq.ini` |

The file is created automatically on first run. You can delete it to reset all settings to defaults.

### Debug logging

By default, the bridge process log is disabled. To enable it, add to the INI:

```ini
[Debug]
BridgeLog=1
```

When enabled, detailed bridge activity is written to `catpaq_bridge_debug.txt` in the same folder as the executable. This file can grow large during heavy operations; remember to disable it when not needed.

---

## Automatic update

On Windows, the **Internet Update** button (Settings tab) checks the official GitHub release page and, if a newer version of `zpaqfranz.exe` / `zpaqfranz.dll` is available, downloads and verifies them automatically. `catpaq.exe` itself is also updated if a newer build is available.

The update process always verifies SHA-256 hashes before replacing any file.
