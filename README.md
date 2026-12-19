<p align="center">
  <img src="assets/SimLoader.png" alt="Sim Loader logo" width="96">
</p>

<h1 align="center">Sim Loader</h1>

<p align="center">Your sim-racing tools. One profile. One click.</p>

Sim Loader is a lightweight Windows launcher for managing sim-racing companion applications. Start and stop your tools together, create reusable profiles and keep your launcher out of the way in the system tray.

<p align="center">
  <a href="https://github.com/Tyzeh/SimLoader-Releases/releases"><strong>Downloads</strong></a> ·
  <a href="docs/usage.md">Usage guide</a> ·
  <a href="https://github.com/Tyzeh/SimLoader-Releases/issues">Report an issue</a>
</p>

## Download

Download the latest stable Windows x64 ZIP and its matching SHA-256 checksum from the [official Releases page](https://github.com/Tyzeh/SimLoader-Releases/releases/latest). Previous stable releases remain available on the Releases page.

- **Platform:** Windows 11 x64 (tested).
- **Distribution:** portable, self-contained executable; no installer or separate .NET runtime required.
- **Signing:** the executable is unsigned. Windows may display a publisher or reputation warning. Verify the official download and checksum; do not disable Windows security protections.

## Updating to v1.0.2

[Read the changes](docs/v1.0.2-release-notes.md) and confirm the version on the [Releases page](https://github.com/Tyzeh/SimLoader-Releases/releases). To upgrade from v1.0.1, exit Sim Loader from its tray menu and replace `Sim Loader.exe` in the same folder. Your existing profiles, settings and shortcuts carry over.

## Screenshots

<p align="center">
  <img src="assets/profiles-list.png" alt="Sim Loader v1.0.0 — iRacing profile in List view" width="900">
</p>

<p align="center"><em>Manage all your sim-racing companion applications in one profile.</em></p>

| Grid view | App Library |
| :---: | :---: |
| [![Grid view](assets/profiles-grid.png)](assets/profiles-grid.png) | [![App Library](assets/app-library.png)](assets/app-library.png) |

<details>
<summary>View Settings</summary>

![Sim Loader settings, including startup, tray, appearance and maintenance](assets/settings.png)

</details>

## Features

- **Profiles** — start and stop groups of applications with one click, or control each app individually.
- **Shared App Library** — reuse application definitions across profiles and manually detect supported installations of iRacing UI, Trading Paints, Garage 61 launcher, SimHub and Crew Chief.
- **Launch preferences** — configure arguments, delays, start/stop inclusion, window preferences and optional per-app UAC elevation.
- **System tray** — switch profiles, start and stop your tools, and keep the launcher out of sight.
- **External controls** — Windows shortcuts and command-line actions for compatible external launchers.
- **Personalization** — dark interface, Grid/List layouts, adjustable UI scale and custom icons.
- **Maintenance** — local configuration backups, filtered logs and manual update checks.

Other applications can be added manually. Sim Loader is an independent utility and is not affiliated with the simulator or companion-app developers.

## Steam integration (v1.0.1 or newer)

Use Steam’s Play button to start your simulator and companion apps together. Include the simulator UI in your profile.

**In v1.0.2**, open **Profiles → … → Create Shortcuts**, select **Start Profile**, choose the profile and optionally select **Start in system tray**. Click **Copy Steam Options** and paste the result into the game’s **Properties → Launch Options** in Steam.

For manual setup from v1.0.1 onwards, substitute your permanent path and profile name in this example.

```text
"C:\Tools\Sim Loader\Sim Loader.exe" --start-profile "iRacing" --tray -- %command%
```

Sim Loader starts the apps in your profile and ignores the trailing Steam command. Exit Sim Loader before pressing Play if you want Steam to show Running. With an existing instance, Steam may still show Play. See the [usage guide](docs/usage.md#steam-integration-v101-or-newer) for details and how to undo the change.

## Getting started

1. Download the Windows x64 ZIP and matching checksum from the official Releases page.
2. Verify the ZIP checksum and extract it into a permanent folder, for example %LOCALAPPDATA%\Programs\Sim Loader.
3. Run Sim Loader.exe as a normal user.
4. Create a profile and add your companion applications.
5. Review the start/stop inclusion settings, then use Start Profile or Stop Profile.

Keep the executable in the same location if you use Windows startup or external shortcuts. Stop Profile may close a matching application that was already running. Save your work first; optional force termination can lose unsaved data.

Read the [usage guide](docs/usage.md) for checksum verification, tray controls, shortcuts, backup and update instructions.

## Updates and privacy

Manual Check for Updates opens compatible newer releases in the browser; downloads and installation are manual. There is no background update polling or application telemetry. The update check contacts the official GitHub releases API over HTTPS, sending the installed version in its User-Agent and ordinary connection metadata.

Settings, logs and custom icons are stored locally in %LOCALAPPDATA%\Sim Loader. Export a configuration backup before upgrading. Daily log writes are capped at 5 MiB per file, and dated logs outside the most recent 30 calendar days are pruned at startup.

## Feedback

Report reproducible issues through [GitHub Issues](https://github.com/Tyzeh/SimLoader-Releases/issues). Include your Sim Loader version, Windows version, steps to reproduce and expected/actual behaviour. Remove personal paths, account details and sensitive information from screenshots or logs.

Testing includes profile and tray controls and Steam integration on Windows 11 x64. Exhaustive hardware, Windows-version, cross-session and recovery compatibility has not been established.

Developed by **Ty Nethercott (Tyzeh)**. © 2026 Ty Nethercott.
