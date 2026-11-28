<p align="center">
  <img src="assets/SimLoader.png" alt="Sim Loader logo" width="96">
</p>

<h1 align="center">Sim Loader</h1>

<p align="center">
  Your sim-racing tools. One profile. One click.
</p>

Sim Loader is a lightweight Windows application for starting and stopping groups of companion applications. Build reusable profiles for your favourite simulators, launch the tools you need together, and keep the launcher out of the way in the system tray.

## Download

**Pre-release development — no public builds are available yet.**

Official portable downloads, SHA-256 checksums and release notes will be available on the [Releases](https://github.com/Tyzeh/SimLoader-Releases/releases) page.

## Features

- Reusable profiles with individual app controls and drag-to-reorder launch order.
- Profile-specific start and stop inclusion, delays, launch arguments and window launch preferences.
- Lightweight system tray integration with profile switching and start/stop controls.
- Native Windows shortcuts and command-line actions for external launchers.
- Custom application icons, adjustable card layouts and UI scaling.
- Configuration export and import, operation logs and manual update checks.

## Getting started

1. Download the Windows x64 ZIP from Releases when available.
2. Extract it to a permanent folder, such as `%LOCALAPPDATA%\Programs\Sim Loader`.
3. Run `Sim Loader.exe`.
4. Create a profile and add the applications you want to manage.
5. Select **Start Profile** to launch your configured apps, or **Stop Profile** to close the apps included in its stop action.

The portable distribution includes the .NET 10 runtime. No separate .NET installation or installer is required. Windows 11 x64 is the currently tested desktop platform.

Keep the executable in a consistent location if you use generated shortcuts or Windows startup integration.

## Documentation

- [Usage, external commands and troubleshooting](docs/usage.md)

## Updates and privacy

Update checks occur only when you select **Check for Updates** in Settings. The app contacts the official GitHub releases API over HTTPS, sending its version in the User-Agent and ordinary connection metadata to GitHub. There is no automatic download, background polling or application telemetry.

Profiles and settings are stored locally in `%AppData%\Sim Loader`. Export a configuration backup before changing versions.

## Project status

The project is in Alpha development. Release packaging and initial smoke testing are complete; broader regression testing, public update verification and distribution documentation are still in progress.

## Feedback

When the release repository becomes public, use [Issues](https://github.com/Tyzeh/SimLoader-Releases/issues) to report reproducible problems. Include the Sim Loader version, Windows version and relevant steps, but remove personal paths and sensitive information from screenshots or logs.

Developed by **Tyzeh**.
