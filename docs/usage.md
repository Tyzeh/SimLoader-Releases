# Sim Loader — Usage guide

This guide describes the v0.7.19-alpha development baseline. It is not a claim that this version is downloadable. The historical private v0.7.10-alpha package has an older interface and fewer features. See [Releases](https://github.com/Tyzeh/SimLoader-Releases/releases) for actual availability.

## Profiles and App Library

Use **Profiles** to select, create or manage a profile using the options menu. Choose Grid or List view, and drag the application rows/cards to reorder them.

**App Library** stores reusable application definitions. Use **+ Add Apps** on Profiles to link existing library entries, detect supported installed apps or browse for a new executable. Detect Apps is a manual, best-effort discovery of iRacing UI, Trading Paints, Garage 61 launcher, SimHub and Crew Chief; review the paths and select only apps you want. It does not establish executable integrity or trust. Other applications can be added manually.

The pencil icon edits shared app details (name, executable, default arguments and icon) for every linked profile. The sliders icon edits only that profile's launch and stop preferences. Removing a link from a profile is different from removing the shared library definition.

Use the individual Start/Stop buttons or the profile-wide actions. Start and stop inclusion are independent. For example, a companion app started by another launcher can be excluded from Start Profile but included in Stop Profile if its actual executable is configured.

Review stop inclusion before stopping a profile: it may close matching apps that were already running. Save work first. Force termination after the configured graceful-close timeout can lose unsaved work. Window launch preferences are requests; apps may not honour them. Optional Run as administrator requests Windows UAC consent for that app. Windows may deny stop access to elevated or otherwise restricted apps; close them normally yourself rather than bypassing permissions.

## System tray and startup

Settings controls Windows startup, notification-area integration, starting minimized, close/minimize-to-tray and shutdown behaviour. With close-to-tray enabled, closing the window does not exit Sim Loader. Use the tray Exit action for a full exit. Exiting the launcher is distinct from stopping a profile.

Use the tray menu to start or stop the selected profile. With more than one profile, select the desired one first. The main window can remain hidden during these operations. Settings also offers adjustable UI scale and card density; Ctrl+0 resets the main window's UI scale to 100%.

## Shortcuts and external commands

Use **Profiles → … → Create Shortcuts** to save a Windows shortcut or copy the full command for a compatible external launcher.

Replace the example executable path and profile name with your own. PowerShell examples:

```powershell
& "C:\Tools\Sim Loader\Sim Loader.exe" --open
& "C:\Tools\Sim Loader\Sim Loader.exe" --open --tray
& "C:\Tools\Sim Loader\Sim Loader.exe" --toggle-loader
& "C:\Tools\Sim Loader\Sim Loader.exe" --toggle-loader --tray
& "C:\Tools\Sim Loader\Sim Loader.exe" --start-profile "iRacing"
& "C:\Tools\Sim Loader\Sim Loader.exe" --stop-profile "iRacing"
& "C:\Tools\Sim Loader\Sim Loader.exe" --toggle-profile "iRacing"
```

Profile names are case-insensitive. Quote names containing spaces. Commands are forwarded to the existing instance when one is running; profile commands do not force a hidden instance open. External Stop and Toggle Profile bypass interactive stop confirmation. The `--tray` modifier applies only to loader commands on a cold start and does not change saved settings. It cannot be appended to profile commands. Loader toggling exits Sim Loader without stopping profile apps.

For external tools that accept an executable and arguments separately, use the executable path in the application field and the switches in the arguments field. Steam passthrough invocations whose first argument is not a Sim Loader switch are treated as normal launcher startup, not as a profile command. Do not assume that appending Steam's `%command%` also starts a profile.

## Backup, update and rollback

Active settings, logs and managed icons live in `%LOCALAPPDATA%\Sim Loader`, independently of the executable. Earlier Roaming-based Alpha data is migrated by verified copy and retained. Avoid launching older builds against stale legacy data.

1. Export a configuration backup in **Settings → Maintenance → Backup & Restore**.
2. Download the approved version from the official Releases page.
3. Verify its ZIP against the corresponding SHA-256 checksum.
4. Fully exit Sim Loader, including its tray instance.
5. Keep the previous executable separately for rollback, then extract the replacement into the permanent application folder.
6. Launch and verify profiles, application paths and settings.

Example checksum command (use the actual downloaded filename):

```powershell
Get-FileHash -LiteralPath ".\SimLoader_v0.7.10-alpha-win-x64.zip" -Algorithm SHA256
```

Compare the complete reported hash with the official corresponding checksum. Configuration backups use the `.slbackup` extension. Import replaces the active configuration; export your current configuration first. Older builds can discard settings they do not understand even when the schema number is unchanged. For rollback, keep the matching earlier configuration backup and executable.

Manual Check for Updates is in **Settings → Maintenance → Updates**. A newer compatible release can be opened in the browser; the app does not download or install it. Private release endpoints may be unavailable without authentication.

## Logs and troubleshooting

Use Logs to inspect operation messages and filter by severity. Copy all includes entries hidden by the active filter; Copy visible copies matching entries. Clear view clears only the in-memory view, not the saved log files. Redact sensitive paths and other personal details before sharing logs.

| Symptom | What to check |
| --- | --- |
| App does not start | Check its executable path, arguments and Logs. If the app updates to a new executable path, edit the shared definition. |
| App remains running after Stop | Review stop inclusion, graceful timeout, force termination and Windows permissions. Save open work before retrying. |
| Closing the window leaves the launcher running | Check close-to-tray settings and use tray Exit for a full exit. |
| Shortcut no longer works | Confirm the executable path is unchanged, or regenerate the shortcut. |
| UI is too large | Use Ctrl+0 on the main window or the Settings scale reset. |
| Update check is unavailable | Check network access and the Releases page; private prerelease access may be restricted. |
| Windows displays an unrecognized-app warning | Alpha builds are unsigned. Verify the source and checksum; do not disable Windows security protections. A checksum alone does not establish publisher identity. |

For reproducible issues, include the version, Windows version, reproduction steps, expected and actual behaviour. Redact sensitive information before submitting logs or screenshots.
