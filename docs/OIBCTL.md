# Using OibCtl (hiding and showing the control devices)

OibCtl temporarily hides the OpenInputBridge control devices (`\\.\interception00` to `\\.\interception19`) and brings them back. The drivers stay loaded, and keyboard and mouse input keeps working as usual.

## When to use it

Some games refuse to start while an Interception-compatible device exists. Most of these are anti-cheat checks that look for the device. Hide the control devices while you play, then show them again afterwards.

While the devices are hidden, programs that use Interception (AutoHotkey, kanata, and so on) cannot open them and cannot intercept input. The keyboard and mouse themselves are not affected.

## Requirements

- The OpenInputBridge driver, version 1.03 or later, is installed.
- Administrator rights. The management device is open only to SYSTEM and Administrators, so without them you get "access denied".

The following files are in the folder where you extracted the zip (the installation folder).

| File | Purpose |
|---|---|
| OibCtl.exe (OibCtl-arm64.exe on ARM64) | The tool itself |
| oib-hide.bat | Batch file that hides the devices |
| oib-show.bat | Batch file that shows them again |
| oib-game.ps1 | Script that hides the devices, starts a game, and shows them again when it exits |

## The simplest way: the batch files

1. Double-click `oib-hide.bat`. Allow the User Account Control (UAC) prompt.
2. A new window shows "Control devices hidden." Press any key to close it.
3. Start your game as usual. The game runs with normal (non-administrator) rights.
4. When you are done, double-click `oib-show.bat` and follow the same steps to show the devices again.

If needed, the batch files relaunch themselves with administrator rights. That opens a new window, and its output and exit code do not come back to the caller. When scripting, run OibCtl.exe directly from an elevated shell. Set the environment variable `OIBCTL_NOPAUSE=1` to skip the final "Press any key" prompt.

## OibCtl.exe commands

Run them from a Command Prompt or PowerShell with administrator rights.

| Command | What it does |
|---|---|
| `OibCtl hide` | Hides the control devices. |
| `OibCtl show` | Shows them again. |
| `OibCtl status` | Prints the current state. |
| `OibCtl run <exe> [args...]` | Hides the devices, starts the program, waits for it to exit, then shows the devices. |
| `OibCtl guard [--timeout <sec>] <process name>...` | Hides the devices, waits until the named processes have appeared and all of them have exited, then shows the devices. |
| `OibCtl` (no arguments) | Opens a small dialog with Yes/No buttons for hide and show. |

`hide` and `show` are sent to both the keyboard driver and the mouse driver. Running them repeatedly is safe: `hide` on hidden devices and `show` on visible devices both succeed without doing anything.

### Exit codes

For `hide`, `show`, `run` and `guard`:

| Value | Meaning |
|---|---|
| 0 | Success |
| 1 | The control devices are in use. Nothing was changed. |
| 2 | The driver is not installed, or access was denied (no administrator rights). |
| 3 | Any other error |
| 4 | `guard` timed out while waiting for the process to appear. |

For `status`:

| Value | Meaning |
|---|---|
| 0 | Visible |
| 1 | Hidden |
| 2 | Partly hidden |
| 3 | Error, or the driver is not installed |

`run` returns the exit code of the program it started.

## Choosing a method

### Start the game with normal rights: `guard`

Run this from an elevated shell, then start the game as you normally would, from File Explorer, Steam, or any other launcher.

```powershell
OibCtl guard --timeout 300 Game.exe
```

- The `.exe` extension is optional and names are case-insensitive. You can list several processes.
- About 5 seconds after the game exits, the devices are shown again. The brief gap while a launcher hands off to the game does not trigger this.
- Without `--timeout`, `guard` waits indefinitely for the process to appear.
- Press Ctrl+C, or run `OibCtl show` from another window, to stop waiting and show the devices.

This also works for launchers that start a separate game process and then exit, such as the EA app.

### Start one game and be done: `run` and oib-game.ps1

```powershell
OibCtl run "C:\Games\Game\Game.exe" -windowed
```

```powershell
.\oib-game.ps1 -Exe "C:\Games\Game\Game.exe" -Arguments "-windowed"
```

Both hide the devices, start the game, wait for it to exit, and show the devices again. They also show the devices again if you interrupt them with Ctrl+C.

Please note:

- `oib-game.ps1` runs only from a PowerShell with administrator rights. In a normal PowerShell it exits with an error (exit code 2).
- A game started by `run` or `oib-game.ps1` runs with administrator rights. If the game refuses to run as administrator, use `guard` instead.
- They do not work with launchers that hand off to a separate game process, because the devices are shown again as soon as the launcher exits. Use `guard` for those.

## Troubleshooting

| Message or symptom | Cause and remedy |
|---|---|
| `control devices are in use` | A program that uses Interception, such as AutoHotkey or kanata, has the devices open. Close it and try again. Hiding never closes devices that are in use. |
| `access denied. Run as administrator.` | Run the command from a shell with administrator rights. |
| `driver management device not found` | The OpenInputBridge driver (1.03 or later) is not installed or not running. |
| The game still does not start after hiding | Check that `OibCtl status` reports `hidden`. `partly hidden` means only one of the two drivers is hidden. Run `hide` again. |

## Notes

- While the devices are hidden, the drivers stay attached to the physical keyboard and mouse, and input passes through unchanged.
- A restart restores the visible state, because the control devices are created again when the driver loads.
- If you forget to run `show`, `run`, `guard` and `oib-game.ps1` still show the devices again when they finish. This does not apply if, for example, the PC is shut down forcibly.
