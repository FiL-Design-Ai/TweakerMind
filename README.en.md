<div align="center">
  <img src="media/tweakermind-cover.png" alt="TweakerMind by FiL Design — Windows tweaks and diagnostics">
  <p><a href="README.md">Русский</a> · <strong>English</strong></p>
  <p>Customize Windows, investigate recent crashes, and restore saved settings when you want to undo a change.</p>
  <p><a href="https://github.com/FiL-Design-Ai/TweakerMind/releases/latest"><strong>Download TweakerMind for Windows x64</strong></a></p>
  <p><a href="#quick-start">Quick start</a> · <a href="#features">Features</a> · <a href="#restoring-settings">Restoring settings</a></p>
</div>

![TweakerMind 1.0.0 showing the tweak catalog, system audit and Windows snapshot comparison](media/dashboard.png)

## Quick start

1. Download the portable [ZIP for Windows x64](https://github.com/FiL-Design-Ai/TweakerMind/releases/download/v1.0.0/TweakerMind-1.0.0-Portable-x64-Unsigned.zip).
2. Extract the entire archive and run `start.bat`.
3. Confirm the Windows administrator prompt.

TweakerMind is free to download. The main workflows were tested on Windows 11 24H2. The EXE is unsigned, so Windows may show a warning.

<details>
<summary>Verify the ZIP checksum</summary>

Compare the command output with the [release SHA-256 file](https://github.com/FiL-Design-Ai/TweakerMind/releases/download/v1.0.0/TweakerMind-1.0.0-Portable-x64-Unsigned.zip.sha256).

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\TweakerMind-1.0.0-Portable-x64-Unsigned.zip"
```

</details>

## Features

### Start, taskbar and File Explorer

Set taskbar button grouping, recent file visibility and widgets. Add **End task** to the menu of a running app. Show file extensions or restore the classic File Explorer context menu.

![The Start and taskbar page showing widgets, End task, and taskbar alignment settings](media/start-and-taskbar.png)

### Diagnostics and quick tools

- **Who is locking this file?** Find the process keeping Windows from moving or deleting a file.
- **What just crashed?** View recent application and system crashes in a single list.
- **Copy image.** Copy PNG and JPEG images to paste into an editor or chat. Add the command to the File Explorer context menu.

![Tools for finding file locks, checking crashes and copying images](media/windows-tools.png)

### Games, networking and apps

- Disable fullscreen optimizations for a selected game executable.
- Reset DNS to automatic assignment or restore saved addresses.
- Install apps from the catalog through WinGet.

## Restoring settings

TweakerMind saves the original values for supported changes. Open the tweak card and select **Restore original values**. If the setting was changed outside TweakerMind after applying it, the app shows a conflict.

To review changes in startup entries, services and selected shell settings, save a snapshot in **What changed in Windows?** and compare it with the current state.

---

[Release history](https://github.com/FiL-Design-Ai/TweakerMind/releases) · [Report an issue](https://github.com/FiL-Design-Ai/TweakerMind/issues/new)
