 <div align="center">
  <img src="./orbit-logo.webp" alt="ORBIT Logo" width="120" />
  
  # ORBIT Desktop

  ### A Modern Radial Desktop Launcher

  **Your favorite applications and files, just one shortcut away.**
  
  [Windows Installer](./ORBIT_1.0.0_x64-setup.exe) · [Source Code](./ORBIT-Desktop-v1.0.0.zip)
</div>

---

## About ORBIT

ORBIT is a modern and customizable desktop launcher for Windows, designed to make accessing your favorite applications and files faster and easier.

Inspired by the radial selection systems found in modern games, ORBIT brings a circular launcher interface to your desktop. With a keyboard shortcut, you can quickly access your frequently used applications and files without searching through folders or navigating the Start menu.

ORBIT combines a clean dark interface, customizable shortcuts, and a convenient Control Center to provide a smoother desktop experience.

## Screenshots

### Radial Launcher

The main interface provides eight customizable slots for your favorite applications and files.

<div align="center">
  <img src="./radial-menu.webp" alt="ORBIT Radial Launcher" width="420" />
</div>

### Control Center

Manage your launcher slots and configure your shortcuts from one central interface.

<div align="center">
  <img src="./control-center.webp" alt="ORBIT Control Center" width="420" />
</div>

### Settings

Customize the available application preferences and interface behavior.

<div align="center">
  <img src="./settings.webp" alt="ORBIT Settings" width="420" />
</div>

---

## Features

- **Radial Launcher:** Access applications and files through a circular menu.
- **8 Customizable Slots:** Configure up to eight shortcuts.
- **Application Support:** Add applications using the file picker.
- **File Support:** Add files for quick access.
- **Control Center:** Manage configured and empty slots.
- **Startup Integration:** Optionally launch ORBIT when Windows starts.
- **Automatic Menu Closing:** Configure the menu to close after opening an item.
- **Language Selection:** Change the interface language.
- **Modern Dark Interface:** A clean design with subtle visual effects.

## System Requirements

- Windows 10 or Windows 11.
- 64-bit Windows environment for the provided installer.
- Sufficient disk space for installation.

## Installation

### Method 1 — Standard Installation

1. Download `ORBIT_1.0.0_x64-setup.exe`.
2. Open the downloaded installer.
3. Follow the installation wizard.
4. Complete the installation.
5. Launch ORBIT.

### Method 2 — Install Using PowerShell

Download the installer and place it in your Downloads folder.

Open PowerShell and run:

```powershell
$installer = "$HOME\Downloads\ORBIT_1.0.0_x64-setup.exe"

if (Test-Path $installer) {
    Start-Process -FilePath $installer
} else {
    Write-Host "Installer not found: $installer"
}
```

### Method 3 — Install Using Command Prompt (CMD)

Download the installer into your Downloads folder.

Open CMD and run:

```cmd
if exist "%USERPROFILE%\Downloads\ORBIT_1.0.0_x64-setup.exe" (
    start "" "%USERPROFILE%\Downloads\ORBIT_1.0.0_x64-setup.exe"
) else (
    echo Installer not found.
)
```

**Note:** These commands launch the normal Windows installer. Follow the installation wizard to complete setup. The source code ZIP is not an installer.

## Getting Started

1. Launch ORBIT after installation.
2. Open the radial launcher using its keyboard shortcut.
3. Select an empty slot.
4. Choose an application or file.
5. Repeat to configure additional slots.
6. Use the Control Center to manage your configured shortcuts.
7. Open Settings to customize your preferences.

New installations start with empty slots so you can configure ORBIT according to your needs.

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open Radial Menu | `Right Alt` |
| Open Control Center | `Ctrl + Shift` |
| Lock Radial Menu | `Right Alt + Space` |
| Lock Control Center | `Ctrl + Shift + Space` |
| Navigate Between Options | `Arrow Keys` |
| Select an Option | `Enter` |
| Close Menu or Window | `Esc` |

## Settings

ORBIT provides configuration options for:

- **Interface Language:** Change the available interface language.
- **Launch at System Startup:** Start ORBIT automatically when signing in to Windows.
- **Close Menu After Opening an Item:** Automatically close the radial menu after opening an item successfully.

## Repository Files

| File | Description |
|---|---|
| `orbit-logo.webp` | ORBIT Logo |
| `radial-menu.webp` | Radial Launcher Screenshot |
| `control-center.webp` | Control Center Screenshot |
| `settings.webp` | Settings Screenshot |
| `ORBIT_1.0.0_x64-setup.exe` | Windows Installer |
| `ORBIT-Desktop-v1.0.0.zip` | Source Code Archive |
| `README.md` | Project Documentation |

## Version 1.0.0 — First Public Release

ORBIT 1.0.0 is the first public release of the project.

As this is the initial release, some bugs, unexpected behavior, or compatibility issues may still occur.

We are continuously working to improve ORBIT's stability, performance, and overall user experience. Reported issues will be reviewed and addressed in future updates.

If you encounter a problem, please report it through the GitHub Issues section.

When submitting a bug report, include:

- Your Windows version.
- A description of the issue.
- Steps to reproduce the problem.
- Screenshots or error messages, if available.

Thank you for helping improve ORBIT.

## Future Development

Planned improvements include:

- Bug fixes and stability improvements.
- Reduced CPU and memory usage.
- Improved application and file management.
- Interface refinements.
- New features based on community feedback.

## Creator

**Created by Alice**

Copyright © 2026 Alice

---

<div align="center">

**ORBIT — Your desktop, within reach.**

</div>
