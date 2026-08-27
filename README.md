# EvoWindowManager

A Windows PowerShell tool for managing EvoERP form window positions and sizes.

## Problem solved

EvoERP (TAS Pro 7 runtime) stores each form's position and size in the registry under:

```
HKEY_CURRENT_USER\Software\Addsum\TAS Pro 7\Form Loc Size Storage
```

On multi-monitor setups, a form can end up stored at a position on a monitor that no
longer exists. The most common symptom: clicking **Print** causes EVO to appear to freeze
because the "Save Print Output As" file dialog opens off-screen on a disconnected display.

**EvoWindowManager** lets you find, center, resize, and reset any open EVO window — and
updates the registry so the fix persists across sessions.

---

## Features

- Lists all open EvoERP windows with their current position and size
- **Center** — centers a window on its current monitor
- **Resize** — sets a window to an explicit width × height
- **Reset Position** — moves a window to the center of the primary monitor
- **Auto-size & Reset** — resizes a window to 70% of the primary monitor and deletes
  the registry key so EvoERP writes a clean one on next close
- All actions optionally update the registry entry so the position survives an EVO restart
- Works when EVO is not running (registry-only mode)
- `0` prefix applies any action to **all** open windows at once

---

## Usage

### Option A — Run the signed executable (no PowerShell setup needed)

Double-click **`EvoWindowManager.exe`**. Accept the UAC prompt (admin required to move
windows owned by other processes).

### Option B — Run the PowerShell script directly

```powershell
powershell.exe -ExecutionPolicy Bypass -File EvoWindowManager.ps1
```

The script self-elevates to admin automatically.

### Command format

```
<window number><action>
```

| Action | Key | Description |
|--------|-----|-------------|
| Center on current monitor | `a` | Moves the window to the center of whichever screen it is on |
| Resize | `b` | Prompts for width and height |
| Reset position to primary | `c` | Centers on the primary monitor |
| Auto-size & reset | `d` | Resizes to 70% of primary, deletes registry key |
| All windows | `0` prefix | Apply any action to all open EVO windows |
| Quit | `q` | Exit the tool |

**Examples:** `1a` centers window 1 · `2b` resizes window 2 · `0c` resets all windows to primary

---

## Registry details

Each EVO form is stored as a subkey named `<PROGRAM>-<FORMNAME>` (e.g. `T7INA-T7INA`,
`T7WOD-T7RTMVALID`). Values are `Top`, `Left`, `Width`, `Height` stored as unsigned
DWORD. Negative coordinates (common on multi-monitor systems where a secondary monitor
is to the left/above the primary) wrap around 2³² — EvoWindowManager handles this
transparently.

---

## Requirements

- Windows 10 / 11
- EvoERP installed (tested against TAS Pro 7 runtime `evoerp.exe`)
- Administrator rights (required to reposition windows owned by another process)

---

## Files

| File | Description |
|------|-------------|
| `EvoWindowManager.exe` | Signed standalone executable (no PowerShell setup required) |
| `EvoWindowManager.ps1` | Source script |
| `EVOWindowManagerIcon.ico` | Application icon |
| `EVOWindowManagerIcon.png` | Icon source (PNG) |

---

## Code signing

`EvoWindowManager.exe` and `EvoWindowManager.ps1` are signed with the i2 Systems
code-signing certificate (`CN=i2TSinclair, O=i2 Systems`).

---

## License

Internal i2 Systems tool. Not for public distribution.
