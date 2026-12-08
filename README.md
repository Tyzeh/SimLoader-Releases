<p align="center">
  <img src="assets/SimLoader.png" alt="Sim Loader logo" width="96">
</p>

<h1 align="center">Sim Loader</h1>

<p align="center">Your sim-racing tools. One profile. One click.</p>

Sim Loader is a lightweight Windows application for starting and stopping groups of sim-racing companion apps. Build reusable profiles, launch the tools you need together and keep the launcher out of the way in the system tray.

## Download

**Private Alpha development — no public downloads are available yet.**

| Version | Availability |
| --- | --- |
| v0.7.19-alpha | Qualified local development build; not available for download |
| v0.7.10-alpha | Existing historical private prerelease |

Official packages, SHA-256 checksums and release notes are hosted on the [Releases page](https://github.com/Tyzeh/SimLoader-Releases/releases). Do not use third-party downloads. The current private release is unsigned and should not be mistaken for a finished Beta.

## Features

The following describes the current v0.7.19 development baseline, not every feature of the older downloadable Alpha.

- **Profiles:** reusable applications, individual Start/Stop, independent profile inclusion, configurable delays and launch arguments.
- **App Library:** shared app definitions and manual discovery of supported installed apps.
- **System tray:** quick profile switching and Start/Stop controls without opening the main window.
- **External controls:** native Windows shortcuts and command-line actions.
- **Personalization:** custom icons, Grid/List views and adjustable UI scale.
- **Maintenance:** local configuration backups, filtered operation logs and manual release checks.
- **Optional elevation:** request Windows administrator privileges for individual apps when needed.

## Getting started

When an approved build is available:

1. Download the Windows x64 ZIP and matching checksum from Releases.
2. Verify the ZIP checksum before extracting it to a permanent folder, such as `%LOCALAPPDATA%\Programs\Sim Loader`.
3. Run `Sim Loader.exe` as a normal user.
4. Create or select a profile and add the companion apps you want to manage.
5. Review start/stop inclusion and launch preferences, then use **Start Profile** or **Stop Profile**.

The portable distribution includes the .NET 10 runtime. No separate .NET installation or installer is required. Windows 11 x64 is the tested desktop platform. Keep the executable in a consistent location if you use shortcuts or Windows startup integration.

See the [usage guide](docs/usage.md) for the current interface, safety considerations, external commands, backup and update instructions.

## Data and privacy

Active app data is stored locally in `%LOCALAPPDATA%\Sim Loader`. Upgrading from earlier Roaming-based Alpha builds uses a verified copy migration; the original legacy data is retained. Export a configuration backup before changing versions.

Manual **Check for Updates** contacts the official GitHub releases API over HTTPS, sending the installed version in its User-Agent and ordinary connection metadata to GitHub. There is no background update polling, automatic download or installation, or application telemetry. While this repository is private, unauthenticated in-app checks may report that release information is unavailable.

## Development status

The UI milestone has passed targeted local qualification in v0.7.19-alpha. Reliability, security and performance review, fresh-user testing, complete Beta regression, distribution documentation and public update verification remain outstanding.

## Feedback

When this repository is made public, use [Issues](https://github.com/Tyzeh/SimLoader-Releases/issues) to report reproducible problems. Include the Sim Loader version, Windows version and steps to reproduce. Remove personal paths, account details and sensitive information from logs or screenshots.

Developed by **Ty Nethercott (Tyzeh)**. © 2026 Ty Nethercott.
