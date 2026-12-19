# Sim Loader usage guide

[Overview](../README.md) · [Changelog](../CHANGELOG.md) · [Latest download](https://github.com/Tyzeh/SimLoader-Releases/releases/latest)

This guide covers v1.0.0 through v1.0.2. See [Releases](https://github.com/Tyzeh/SimLoader-Releases/releases) for official downloads and availability.

## Profiles and App Library

Use **Profiles** to select, create or manage a profile using the options menu. Choose Grid or List view, and drag the application rows/cards to reorder them.

**App Library** stores reusable application definitions. Use **+ Add Apps** on Profiles to link existing library entries, detect supported installed apps or browse for a new executable. Detect Apps is a manual, best-effort discovery of iRacing UI, Trading Paints, Garage 61 launcher, SimHub and Crew Chief; review the paths and select only apps you want. It does not establish executable integrity or trust. Other applications can be added manually.

The pencil icon edits shared app details (name, executable, default arguments and icon) for every linked profile. The sliders icon edits only that profile's launch and stop preferences. Removing a link from a profile is different from removing the shared library definition.

Use the individual Start/Stop buttons or the profile-wide actions. Start and stop inclusion are independent. For example, a companion app started by another launcher can be excluded from Start Profile but included in Stop Profile if its actual executable is configured.

From v1.0.2, cards show a label when an app takes part in only one profile action or is controlled manually. **Profile stop only** is useful for agents that launch automatically with another app. Ordinary apps included in both actions have no extra label.

Review stop inclusion before stopping a profile because it may close matching apps that were already running. Save work first. Force termination after the configured graceful-close timeout can lose unsaved work. Window launch preferences are requests; apps may not honour them. Optional Run as administrator requests Windows UAC consent for that app. Windows may deny stop access to elevated or otherwise restricted apps; close them normally yourself rather than bypassing permissions.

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

Profile names are case-insensitive. Quote names containing spaces. Commands are forwarded to the existing instance when one is running; profile commands do not force a hidden instance open. External Stop and Toggle Profile bypass interactive stop confirmation. For `--open` and `--toggle-loader`, the `--tray` modifier applies on a cold start. Starting in v1.0.1, `--start-profile "iRacing" --tray` also hides Sim Loader to the tray on a cold or warm launch. This option requests tray availability for the session and does not change saved startup settings. The shortcut editor offers this option for Start Profile in v1.0.1. In v1.0.0, tray modifiers are only supported by loader commands. Stop Profile and Toggle Profile do not accept `--tray`. Loader toggling exits Sim Loader without stopping profile apps.

For external tools that accept an executable and arguments separately, use the executable path in the application field and the switches in the arguments field. Steam passthrough invocations whose first argument is not a Sim Loader switch are treated as normal launcher startup, not as a profile command. Do not assume that appending Steam's `%command%` also starts a profile.

## Steam integration (v1.0.1 or newer)

1. Create a profile containing the simulator UI and the companion apps you want to start. Review executable paths, arguments and start/stop inclusion.
2. Run Sim Loader from its permanent folder. In v1.0.2, open **Profiles → … → Create Shortcuts**. Choose **Start Profile**, select the profile, tick **Start in system tray** if desired, then click **Copy Steam Options**. **Copy Command** creates the regular command without the Steam suffix.
3. Exit Sim Loader from the tray. In Steam, open the game’s **Properties → Launch Options**. Save any existing options before replacing them. Paste the copied line. For v1.0.1, enter the following example with your actual path and profile name.

```text
"C:\Tools\Sim Loader\Sim Loader.exe" --start-profile "iRacing" --tray -- %command%
```

4. Press Play. Sim Loader starts your profile and hides in the tray if selected. Your saved Start minimized setting need not be enabled.
5. To end the session, save work, use Stop Profile as appropriate and fully exit Sim Loader from its tray menu.

Keep the `--` separator before `%command%`. Sim Loader ignores the trailing launcher arguments and starts the apps in your profile. Include the simulator UI itself in that profile.

**Steam status** — If Sim Loader is already running, the profile starts but Steam may continue to show **Play**. Exit Sim Loader before pressing **Play** for running status. Accumulated playtime has not been independently verified.

**Undo the change** — Restore your previous Launch Options or clear the field to use Steam’s default behaviour.

## Backup, update and rollback

Active settings, logs and managed icons live in `%LOCALAPPDATA%\Sim Loader`, independently of the executable. Earlier Roaming-based Alpha data is migrated by verified copy and retained. Avoid launching older builds against stale legacy data.

1. Export a configuration backup in **Settings → Maintenance → Backup & Restore**.
2. Download the approved version from the official Releases page.
3. Verify its ZIP against the corresponding SHA-256 checksum.
4. Fully exit Sim Loader, including its tray instance.
5. Keep the previous executable separately for rollback, then extract the replacement into the permanent application folder.
6. Launch and verify profiles, application paths and settings.

Run this command in PowerShell from the download folder. Substitute the actual ZIP filename if needed.

```powershell
Get-FileHash -LiteralPath ".\SimLoader_v1.0.2-win-x64.zip" -Algorithm SHA256
```

Open the matching `.sha256` file in a text editor and compare all 64 characters of the hash, ignoring letter case. If they differ, stop and download both files again from the same official release.

 Configuration backups use the `.slbackup` extension. Import replaces the active configuration; export your current configuration first. Older builds can discard settings they do not understand even when the schema number is unchanged. For rollback, keep the matching earlier configuration backup and executable.

Manual Check for Updates is in **Settings → Maintenance → Updates**. A newer compatible release can be opened in the browser; the app does not download or install it. An update check requires internet access to the official GitHub release endpoint.

## Logs and troubleshooting

A warning that an app did not close gracefully means it was still running at the configured timeout. With forced termination enabled, Sim Loader checks the executable identity before requesting termination. Check the next entry for the result. Let saves and uploads finish before stopping a profile.

Use Logs to inspect operation messages and filter by severity. Copy all includes entries hidden by the active filter; Copy visible copies matching entries. Clear view clears only the in-memory view, not the saved log files. The in-memory log holds up to 500 entries. Daily log writes are capped at 5 MiB per file, and dated logs outside the most recent 30 calendar days are pruned at startup. Redact sensitive paths and other personal details before sharing logs.

| Symptom | What to check |
| --- | --- |
| App does not start | Check its executable path, arguments and Logs. If the app updates to a new executable path, edit the shared definition. |
| App remains running after Stop | Review stop inclusion, graceful timeout, force termination and Windows permissions. Save open work before retrying. |
| Closing the window leaves the launcher running | Check close-to-tray settings and use tray Exit for a full exit. |
| Shortcut no longer works | Confirm the executable path is unchanged, or regenerate the shortcut. |
| UI is too large | Use Ctrl+0 on the main window or the Settings scale reset. |
| Update check is unavailable | Check network access and the Releases page. |
| Windows displays an unrecognized-app warning | The distributed executable is unsigned. Verify the source and checksum; do not disable Windows security protections. A checksum alone does not establish publisher identity. |

For reproducible issues, include the version, Windows version, reproduction steps, expected and actual behaviour. Redact sensitive information before submitting logs or screenshots.
