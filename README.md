## AimPointToggle v1.0.0
A lightweight, standalone Windows utility for toggling the hidden hardware Aim Point crosshair on the Lenovo Legion W32-2C monitor.
Developed by reverse-engineering the monitor's undocumented DDC/CI VCP register, allowing direct control without Lenovo's proprietary software.
### Features
- F9 to toggle Aim Point on or off
- Native hardware-rendered crosshair
- No focus stealing during fullscreen applications
- No software overlays or process injection
- No simulated keyboard inputs
- Lightweight background operation
- System tray controls
- Portable executable with embedded icon
- No installation or third-party software required
### Usage
1. Download and run `AimPointToggle.exe`.
2. Press F9 to toggle the crosshair.
3. Right-click the system tray icon to manually toggle Aim Point or exit.
### Technical Details
- Protocol: DDC/CI
- VCP register: `0xFC`
- Enabled: `0x10`
- Disabled: `0x00`
- Native Windows API: `dxva2.dll`
- Language: C#
### Compatibility
Confirmed working on the Lenovo Legion W32-2C (LEN68F6). Currently targets the primary monitor. Compatibility with other Lenovo monitors is unverified.
### Requirements
- Windows with .NET Framework 4.x
- DDC/CI enabled on the monitor
### Additional Information
Source code is available in the repository.
This is an independent, unofficial utility and is not affiliated with Lenovo.
Feedback, compatibility reports and contributions are welcome.

## Compatibility & Community Contributions

> [!WARNING]
> This utility was developed specifically for the Lenovo Legion W32-2C (LEN68F6). Compatibility with other monitors is unverified. Undocumented VCP registers may perform different functions on other models.

Community findings are encouraged! If you have discovered relevant DDC/CI registers or Aim Point functionality on another monitor, please share your results in the Discussions tab.

[Submit your findings in GitHub Discussions](https://github.com/notDreamsun/Lenovo-AimPointToggle/discussions/2)

Both successful and unsuccessful findings are welcome.
