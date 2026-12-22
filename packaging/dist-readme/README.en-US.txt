OpenInputBridge Installation Guide  1.03 2026-12-22 Applet LLC
==============================================================

This package installs "OpenInputBridge", a Windows kernel driver that
intercepts and re-injects keyboard/mouse input, compatible with the
Interception protocol.
This is an evaluation build: the device driver is either test-signed or
EV-signed.

Requirements
------------
- Windows 11 25H2 or later, or Windows 10 (x64, version 1607 or later)
- Administrator privileges for installation
- Test signing mode
  Your environment must be configured to allow test-signed device
  drivers to load. That means BitLocker and Secure Boot must be off,
  and you must run "bcdedit /set TESTSIGNING ON" and then restart.

Installation
------------
1. Run "setup.bat".
2. A system reboot is required to complete installation.

IMPORTANT: Where you extract this zip
This zip installs in place -- wherever you extract it becomes the install
location. Do not move or delete this folder after installing. Also, do not
extract it under a folder synced by OneDrive (including a "Desktop" folder
that is set to sync). We've confirmed on real hardware that this breaks the
audit-log/toast-notification feature. We recommend extracting to a plain
local folder that isn't synced, such as "C:\OpenInputBridge".

Files in this package
----------------------
- setup.bat
  Batch file that runs the setup.

- OpenInputBridgeSetup.exe
  The setup program itself.

- oib_kbd, oib_mou, Symbol
  The device driver and symbol files built from OpenInputBridge.
  These files may not be redistributed. The device driver is
  EV-signed, packaged this way for evaluation convenience.

- redist
  Contains interception.dll under the LGPL-3.0 license, bundled here
  for convenience, with EV-signed x64 and ARM64 builds. It's kept in
  a separate folder because it's under a different license.

- OibToastHelper.exe
- OibToastHelper.ico
  The binary and icon file used to show a toast notification when the
  device driver is accessed.

- LICENSE
  States that the source code is under the MIT License.

- README.md
  The README from https://github.com/Applet-LLC/OpenInputBridge.
  It has more detailed documentation -- please also see the
  disclaimer there. It's written in Japanese; please translate it
  into your own language if needed.

- oib-hide.bat
- oib-show.bat
- oib-game.ps1
- OibCtl.exe, OibCtl-arm64.exe
  Tools that temporarily hide the control devices. See "Hiding the
  Control Devices (OibCtl)" for how to use them.

- README.en-US.txt
- README.ja-JP.txt
  This README.

Audit Logging / Toast Notifications
--------------------------------------
Installing via setup.bat enables both "Audit Logging" and "Toast
Notifications".

This records which process opened an Interception-compatible device
in the standard Windows Security event log, and shows a desktop toast
notification right when it happens.

Specifically: open "Event Viewer -> Windows Logs -> Security" and look
for entries with Event ID 4656 where ObjectName is
\Device\interceptionNN (NN is a number from 00 to 19). Check whether
the process name is the one you expect. If an unfamiliar process name
shows up there, it means that process is actually able to observe/
inject Interception-protocol-compatible keyboard/mouse input.

If you don't want notifications for specific software you already
trust, run the following from an elevated Command Prompt (the
Security event log record is kept regardless of whether a process is
allowlisted).

To add to the allowlist
    OpenInputBridgeSetup.exe --allow-process "C:\full\path\to\app.exe"

To remove from the allowlist
    OpenInputBridgeSetup.exe --disallow-process "C:\full\path\to\app.exe"

To show the current allowlist
    OpenInputBridgeSetup.exe --list-allowed-processes


Hiding the Control Devices (OibCtl)
-----------------------------------
Some games refuse to start while a device named "interception" exists
(the control devices \\.\interception00 and so on). OibCtl hides those
devices while the driver stays loaded, and shows them again afterwards.
Keyboard and mouse input keep working normally while they are hidden;
only Interception-compatible capture and injection are unavailable.

In the folder where you extracted this zip (the installation folder):
- oib-hide.bat   hides the control devices
- oib-show.bat   shows them again
- oib-game.ps1   hides them, starts a game, and shows them again when it
                 exits (run it from an elevated PowerShell)
- OibCtl.exe     the underlying tool (status, hide, show, run, guard)
  Run it with no arguments for a simple dialog.
  On ARM64 PCs, OibCtl-arm64.exe is used.

Note: a game started by oib-game.ps1 or "OibCtl run" runs with
administrator rights (it is launched from an elevated process). For a game
that refuses to run as administrator, hide the devices with
"OibCtl guard <process name>" and start the game normally (with normal
rights). The devices are shown again automatically when the game exits.

Administrator rights are required (the scripts ask for them).
Hiding is refused while an Interception client (for example a remapping
tool) has a device open: close that tool first, then hide.
The state is not saved: the devices are shown again after every reboot.
Requires driver 1.03 or later.


About ARM64 PCs
---------------
ARM64 PCs (Surface with Snapdragon X, Copilot+ PCs, etc.) are supported.

- Only Windows 11 (ARM64) is supported. Windows 10 for ARM64 is not supported.
- Run "setup.bat". It detects the PC architecture automatically and, on an ARM64 PC,
  uses the native "OpenInputBridgeSetup-arm64.exe". You normally do not need to
  do anything special.
- Do not run OpenInputBridgeSetup.exe (the x64 build) directly. On an ARM64 PC,
  running the x64 build under emulation fails to install the driver.
  On an ARM64 PC, read every "OpenInputBridgeSetup.exe" in this document as
  "OpenInputBridgeSetup-arm64.exe" (the arguments and behavior are the same).
- The ARM64 drivers are in oib_kbd\arm64 and oib_mou\arm64. The installer picks
  the one that matches the PC architecture automatically.
- The client-side interception.dll for ARM64 is in redist\arm64. It is for native
  ARM64 processes. x64 applications run under Windows emulation, so use
  the interception.dll in redist\x64 for them.
- Use OibCtl-arm64.exe to hide the control devices. oib-hide.bat, oib-show.bat and
  oib-game.ps1 pick the right one for the PC automatically.
- The drivers in this evaluation build are test-signed or EV-signed. Test signing mode
  (bcdedit /set TESTSIGNING ON, with BitLocker and Secure Boot off) is required on
  ARM64 PCs as well. If Smart App Control is on in Windows 11, it may block
  test-signed drivers and unsigned binaries. In that case, turn Smart App Control
  off (once it is off, it cannot be turned back on).
- WHQL-signed device drivers (both x64 and ARM64) are available in the Subscription
  and Pro editions listed under "Purchase". WHQL-signed drivers do not require
  test signing mode.

Uninstallation
--------------
Run "OpenInputBridgeSetup.exe /uninstall" from an elevated prompt,
then restart your PC.

Do not use "pnputil -d oemXX.inf" to uninstall the device driver.
Doing so leaves the uninstall incomplete, and your keyboard/mouse will
become unusable after the next reboot.


Purchase
--------------
A WHQL-signed device driver is available if you purchase the
Subscription or Pro edition below. Please consider it.

https://applet.gumroad.com/l/hbxqex
OpenInputBridge-Subscription
Billed every 3 months.

https://applet.gumroad.com/l/xsggij
OpenInputBridge-Pro
One-time payment.

If you'd like to try it for free, get a trial license key here:

https://applet.gumroad.com/l/ksqzgt
OpenInputBridge-Subscription Evaluation License Key
This is a trial license key for OpenInputBridge-Subscription above.
It lets you try it free for 6 days.


Source Code
-----------
https://github.com/Applet-LLC/OpenInputBridge

The source code is available under the MIT License.
The device driver bundled in this zip file is for evaluation only and
may not be redistributed.


Disclaimer
----------
Even if using the source code of this software, or the binaries built
from it (including the EV-signed build, the Subscription edition
containing the WHQL-signed build, and the Pro edition), results in any
loss or incident, responsibility lies with the user, not with the
developer or vendor. For example, if this driver is blocked by other
antivirus or anti-cheat software, we will make reasonable efforts to
address it, but we cannot promise a fix. That said, if you encounter an
issue caused by a bug, we will make a good-faith effort to fix it where
the issue can reasonably be improved.


Change History
--------------
1.03 2026-12-22
  - Added support for Windows 10 (x64, version 1607 or later).
    A separate Windows 10 driver (KMDF 1.19) is provided.

  - Added OibCtl, which temporarily hides the control devices.
    For games that refuse to start while an Interception device exists,
    it hides \\.\interceptionNN and shows it again while the drivers stay
    loaded. oib-hide.bat, oib-show.bat and oib-game.ps1 are included.
    See "Hiding the Control Devices (OibCtl)" for how to use it.

1.01 2026-09-16
  - Added ARM64 support
  - Bundled interception.dll (LGPL-3.0 license) in the redist folder
    for convenience

  - Added a registry setting that renames the control device, to make
    it easier to evaluate side-by-side use with the Interception
    device driver. Using
    https://github.com/Applet-LLC/OpenInputBridge/blob/main/tests/device_name_base_oib.reg
    renames interceptionXX to oibXX.

  - Device driver:
    Fixed a bug in ObReferenceObjectByHandle's AccessMode in
    IOCTL_SET_EVENT.

  - Other:
    OSS edition: added a check that blocks installation when Secure
    Boot, BitLocker, or Smart App Control is enabled.
    Subscription edition: added trial license support.
    Documented that installation on Windows 10 is not supported.


1.00 2026-08-20
  Initial release


Vendor / Developer
------------
Applet LLC
https://appletllc.com/ appletllc@gmail.com
