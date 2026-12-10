 <div align="center">

<p>
  <img src="https://raw.githubusercontent.com/alice-d3v/ORBIT-Desktop/main/orbit-logo.webp" width="145" alt="ORBIT Logo">
</p>

# ORBIT Desktop

### A Modern Radial Desktop Launcher

**Your favorite applications and files, just one shortcut away.**

[Download Windows Installer](https://github.com/alice-d3v/ORBIT-Desktop/raw/refs/heads/main/ORBIT_1.0.0_x64-setup.exe) · [Source Code](https://github.com/alice-d3v/ORBIT-Desktop/raw/refs/heads/main/ORBIT-Desktop-v1.0.0.zip)

</div>

---

## About ORBIT

ORBIT is a modern desktop launcher for Windows that provides a fast and convenient way to access your favorite applications and files.

Instead of navigating through folders, searching the Start menu, or creating multiple desktop shortcuts, ORBIT allows you to organize frequently used items in a customizable radial menu.

Designed with a modern dark interface and a clean visual style, ORBIT brings your most important shortcuts together in one accessible place.

The goal is simple: make desktop navigation faster, cleaner, and more convenient.

## Screenshots

### Radial Launcher

The main radial interface provides eight customizable slots. Add your favorite applications or files and access them directly from the launcher.

<p align="center">
  <img src="https://raw.githubusercontent.com/alice-d3v/ORBIT-Desktop/main/radial-menu.webp" width="460" alt="ORBIT Radial Launcher">
</p>

### Control Center

The Control Center provides a central place to manage your launcher slots. You can see which slots are empty and which ones are already configured.

<p align="center">
  <img src="https://raw.githubusercontent.com/alice-d3v/ORBIT-Desktop/main/control-center.webp" width="460" alt="ORBIT Control Center">
</p>

### Settings

Customize ORBIT through its Settings panel.

Available settings include interface language, launching at Windows startup, and automatically closing the menu after opening an item.

<p align="center">
  <img src="https://raw.githubusercontent.com/alice-d3v/ORBIT-Desktop/main/settings.webp" width="460" alt="ORBIT Settings">
</p>

---

## Features

- **Radial Launcher:** Access your shortcuts through a circular menu.
- **Eight Customizable Slots:** Configure up to eight application or file shortcuts.
- **Application Support:** Add applications using the system file picker.
- **File Support:** Add files to your launcher for quick access.
- **Control Center:** Manage your slots from one central interface.
- **Startup Integration:** Optionally launch ORBIT when you sign in to Windows.
- **Automatic Menu Closing:** Optionally close the radial menu after successfully opening an item.
- **Language Selection:** Change the interface language through Settings.
- **Modern Interface:** A dark design with translucent surfaces and subtle accent colors.

## System Requirements

- Windows 10 or Windows 11.
- A compatible 64-bit Windows environment for the provided installer.
- Sufficient disk space for installation.
- Standard Windows desktop environment.

## Installation Guide

### Method 1 — Graphical Installation

1. Download `ORBIT_1.0.0_x64-setup.exe`.
2. Open the downloaded file.
3. Follow the installer instructions.
4. Complete the installation.
5. Launch ORBIT.

### Method 2 — Install Using PowerShell

First, download the installer and make sure it is located in your Windows Downloads folder.

Open PowerShell and execute:

```powershell
cd "$HOME\Downloads"
Start-Process -FilePath ".\ORBIT_1.0.0_x64-setup.exe" -Wait
```

Alternatively, launch the installer directly without changing directories:

```powershell
Start-Process -FilePath "$HOME\Downloads\ORBIT_1.0.0_x64-setup.exe"
```

### Method 3 — Install Using Command Prompt (CMD)

Open Command Prompt and execute:

```cmd
cd /d "%USERPROFILE%\Downloads"
start "" "ORBIT_1.0.0_x64-setup.exe"
```

These commands launch the installer normally. Follow the installation wizard to complete setup.

**Important:** The installer must be downloaded before running these commands. The source code ZIP is not an installer.

## Getting Started

After installing ORBIT:

1. Launch the application.
2. Use the radial menu shortcut to open the launcher.
3. Select an empty slot.
4. Choose an application or file through the system file picker.
5. Repeat the process to configure additional slots.
6. Open the Control Center to manage your configured slots.
7. Visit Settings to customize your preferences.

New installations start with empty slots, allowing you to configure the launcher according to your needs.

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

ORBIT includes the following configuration options:

**Interface Language**

Choose the available interface language.

**Launch at System Startup**

Enable this option to start ORBIT automatically when you sign in to Windows.

**Close Menu After Opening an Item**

When enabled, the radial menu automatically closes after an item is opened successfully.

## Repository Structure

The following files are currently available in the repository root:

| File | Description |
|---|---|
| `ORBIT_1.0.0_x64-setup.exe` | Windows installation package |
| `ORBIT-Desktop-v1.0.0.zip` | Project source code archive |
| `README.md` | Project documentation |
| `orbit-logo.webp` | ORBIT logo |
| `radial-menu.webp` | Radial launcher screenshot |
| `control-center.webp` | Control Center screenshot |
| `settings.webp` | Settings screenshot |

## Version 1.0.0 — Important Notice

ORBIT 1.0.0 is the first public release of the project.

As this is the initial version, some bugs, unexpected behavior, or compatibility issues may still exist.

We are continuously working to improve the application. Identified problems and reported bugs will be investigated and addressed in future updates.

We appreciate your patience and understanding while the project continues to develop.

If you experience a problem, please report it through the GitHub Issues section.

When submitting a report, please include:

- Your Windows version.
- A clear description of the issue.
- The steps required to reproduce the problem.
- Screenshots or error messages, if available.

Your feedback helps us make ORBIT more stable and reliable.

## Future Development

Planned improvements include:

- Fixing reported bugs.
- Improving application stability.
- Optimizing CPU and memory usage.
- Improving application and file management.
- Refining the user interface.
- Adding improvements based on community feedback.

## Creator

**Created by Alice**

Copyright © 2026 Alice

---

<div align="center">

**ORBIT — Your desktop, within reach.**

</div>
