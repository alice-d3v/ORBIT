# ORBIT Desktop

<p align="center">
  <img src="./orbit-logo.webp" width="130" alt="ORBIT Logo">
</p>

<h3 align="center">A Fast, Minimal and Customizable Radial Desktop Launcher</h3>

<p align="center">
  <strong>Access your favorite applications and files instantly with a simple keyboard shortcut.</strong>
</p>

<p align="center">
  Windows 10 · Windows 11 · 64-bit
</p>

---

## Overview

**ORBIT** is a lightweight desktop application launcher designed to make accessing applications and files faster and easier.

Inspired by radial selection interfaces, ORBIT provides a clean circular menu that allows you to organize and launch your favorite applications, tools, and files without searching through your desktop or Start menu.

The application runs in the background and can be opened using global keyboard shortcuts.

## Key Features

- **Radial Launcher:** Access applications and files through a circular menu.
- **Customizable Slots:** Add your preferred applications and files to the launcher.
- **Application Icons:** Display application icons where available.
- **File Previews:** Show image previews and appropriate file-type icons.
- **Global Shortcuts:** Open the launcher from anywhere in Windows.
- **Background Operation:** Keep ORBIT running in the system tray.
- **Autostart:** Optionally launch ORBIT automatically when Windows starts.
- **Multilingual Interface:** Switch between Persian and English.
- **Control Center:** Access additional controls through a separate interface.
- **Minimal Interface:** A compact design that keeps your desktop experience clean.

---

## Quick Start & How to Use ORBIT

Getting started is simple:

1. Install ORBIT on your Windows computer.
2. Launch the application.
3. ORBIT will run in the background.
4. Use the keyboard shortcuts to open the radial menu or Control Center.
5. Add your preferred applications and files to the available slots.
6. Select an item to launch it.

### Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open Radial Menu | `Right Alt` |
| Lock Radial Menu | `Right Alt + Space` |
| Open Control Center | `Ctrl + Shift` |
| Lock Control Center | `Ctrl + Shift + Space` |
| Navigate Between Items | Arrow Keys |
| Select an Item | `Enter` |
| Close Menu | `Esc` |

### Locking the Menu

To keep the radial menu open without accidentally closing it, use the corresponding lock shortcut:

- Radial Menu: `Right Alt + Space`
- Control Center: `Ctrl + Shift + Space`

Use the same shortcut again if the interface supports toggling the lock state.

---

## Screenshots

### 1. Radial Launcher

<p align="center">
  <img src="./radial-menu.webp" width="420" alt="ORBIT Radial Launcher">
</p>

<p align="center">
  <strong>Open:</strong> <code>Right Alt</code><br>
  <strong>Lock:</strong> <code>Right Alt + Space</code><br>
  <strong>Navigate:</strong> Arrow Keys<br>
  <strong>Select:</strong> <code>Enter</code><br>
  <strong>Close:</strong> <code>Esc</code>
</p>

### 2. Control Center

<p align="center">
  <img src="./control-center.webp" width="420" alt="ORBIT Control Center">
</p>

<p align="center">
  <strong>Open:</strong> <code>Ctrl + Shift</code><br>
  <strong>Lock:</strong> <code>Ctrl + Shift + Space</code><br>
  <strong>Close:</strong> <code>Esc</code>
</p>

### 3. Settings

<p align="center">
  <img src="./settings.webp" width="420" alt="ORBIT Settings">
</p>

<p align="center">
  <strong>Configure your preferences, language and startup behavior.</strong>
</p>

---

## Settings & Customization

ORBIT provides settings that let you adjust the application to your preferences.

Depending on the available options in your build, you can configure:

- **Language:** Choose between Persian and English.
- **Start with Windows:** Enable or disable automatic startup.
- **Close After Launch:** Configure whether the launcher closes after opening an item.
- **Launcher Preferences:** Adjust the available application behavior.

### Adding Applications and Files

You can customize the radial menu by adding your own applications and files.

- Use the available add option in an empty slot.
- Select the file or application you want to add.
- For Windows applications, browse to the application's `.exe` file.
- Image files can display image previews where supported.
- Other file types use their associated icons or file-type indicators.

New installations start with empty slots so you can build your own launcher layout.

---

## Supported Languages

ORBIT currently provides two interface languages:

- English
- Persian (فارسی)

You can change the language through the application settings.

---

## Technology Stack

ORBIT is built using modern desktop application technologies.

| Technology | Purpose |
|---|---|
| Rust | Core application logic and native functionality |
| Tauri 2 | Native desktop application framework |
| React | User interface development |
| TypeScript | Type-safe application development |
| Vite | Frontend development and build tooling |
| HTML5 | Interface structure |
| CSS3 | Styling and visual design |

### Why These Technologies?

- **Rust** provides efficient native execution and memory safety.
- **Tauri 2** connects the frontend to native desktop capabilities.
- **React and TypeScript** provide a structured and maintainable interface.
- **Vite** enables a fast frontend development and build workflow.

---

## System Requirements

| Requirement | Supported Configuration |
|---|---|
| Operating System | Windows 10 / Windows 11 |
| Architecture | x64 (64-bit) |
| Internet Connection | Not required for normal local launcher operation |
| Installation | Windows installer |

**Architecture note:** The currently provided installer is the 64-bit version. A separate 32-bit (x86) build is required before 32-bit Windows can be officially supported. Do not assume x86 compatibility based on the Windows version alone.

---

## Installation

### Option 1: Windows Installer

1. Download `ORBIT_1.0.0_x64-setup.exe` from the Releases section.
2. Run the installer.
3. Follow the installation instructions.
4. Launch ORBIT.

### Option 2: Install Using PowerShell

Open PowerShell in the folder containing the installer and run:

```powershell
.\ORBIT_1.0.0_x64-setup.exe
```

### Option 3: Install Using Command Prompt (CMD)

Open CMD in the folder containing the installer and run:

```cmd
ORBIT_1.0.0_x64-setup.exe
```

### Portable Source Package

If you download the source package, you will need the appropriate development tools and dependencies to build the application. The source package is not the same as the ready-to-install Windows installer.

---

## Download Size

The exact installer size depends on the published release file. Please check the file size displayed in the GitHub Releases section before downloading.

---

## Version Information

**Current Version: 1.0.0**

This is the first public release of ORBIT.

As an initial release, some bugs, unexpected behaviors, or compatibility issues may still exist. The project will continue to receive improvements, optimizations, and bug fixes in future versions.

User feedback and bug reports are welcome and will help improve the application.

---

## Feedback & Bug Reports

If you encounter a bug or have an idea for a new feature, please open an issue in the GitHub repository.

When reporting a bug, include:

- Your Windows version.
- A description of the problem.
- Steps to reproduce the issue.
- Screenshots or error messages, if available.

---

## License & Credits

**Created by Alice**

Copyright © 2026 Alice. All rights reserved.

---

<p align="center">
  <strong>ORBIT — Your Desktop. Your Shortcuts. Your Control.</strong>
</p>
