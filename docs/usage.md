# Sim Loader — Usage guide

This guide describes the v0.7.9 Alpha feature set. It will be reviewed again before the first public Beta.

## Profiles and apps

Use the Profiles page to select or manage a profile. Add applications by selecting their executable files. Reorder the cards to configure launch order, and use each app's profile settings to set start/stop inclusion, delays, arguments or launch window preferences. Individual Start and Stop buttons operate on one app.

Start Profile and Stop Profile use the selected profile's configuration. Review stop inclusion before invoking Stop Profile: it may close matching applications that were already running. If force termination is enabled, unsaved work in an application can be lost. Window launch preferences are requests; individual applications may not honour them.

## System tray and startup

Settings controls Windows startup, notification-area integration, starting minimized, close/minimize-to-tray and shutdown behaviour. With close-to-tray enabled, closing the window does not exit Sim Loader. Use the tray Exit action for a full exit. Exiting the launcher is distinct from stopping a profile.

## Shortcuts and external commands

Use Create Shortcuts on the Profiles toolbar to save a Windows shortcut or copy the full command for a compatible external launcher.

Replace the executable path and profile name with your own. The following examples use PowerShell:

```powershell
& "C:\Tools\Sim Loader\Sim Loader.exe" --open
& "C:\Tools\Sim Loader\Sim Loader.exe" --open --tray
& "C:\Tools\Sim Loader\Sim Loader.exe" --toggle-loader
& "C:\Tools\Sim Loader\Sim Loader.exe" --toggle-loader --tray
& "C:\Tools\Sim Loader\Sim Loader.exe" --start-profile "iRacing"
& "C:\Tools\Sim Loader\Sim Loader.exe" --stop-profile "iRacing"
& "C:\Tools\Sim Loader\Sim Loader.exe" --toggle-profile "iRacing"
```

Profile names are case-insensitive. Quote names containing spaces. Commands are forwarded to the existing instance when one is running. External Stop and Toggle Profile commands bypass interactive stop confirmation. The `--tray` modifier applies only to loader commands on a cold start and does not change saved settings. Loader toggling exits Sim Loader without stopping the profile's apps.

For launchers that accept an executable and arguments separately, use the executable path in the application field and the switches in the arguments field.

## Backup and update

1. Export a configuration backup from Settings.
2. Download the desired version from the official Releases page.
3. Verify its ZIP against the accompanying SHA-256 checksum.
4. Fully exit Sim Loader, including any tray instance.
5. Extract the new executable to the permanent application folder, retaining the previous version separately for recovery.
6. Launch and verify profiles and settings.

Example checksum command, run in the folder containing the release ZIP:

```powershell
Get-FileHash -LiteralPath ".\SimLoader_v0.7.9-alpha-win-x64.zip" -Algorithm SHA256
```

Compare the entire reported hash to the corresponding official checksum. The filename is illustrative; use the actual downloaded version.

Configuration backups use the `.slbackup` extension. Importing a backup replaces the active configuration; export your current configuration before importing another one. Settings live in `%AppData%\Sim Loader`, independently of the executable location.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| App does not start | Confirm its executable path and launch arguments; review Logs. |
| App remains running after Stop | Review stop inclusion, graceful close timeout and force termination settings. Save open work before retrying. |
| Closing the window leaves the launcher running | Check close-to-tray settings and use the tray Exit command. |
| Shortcut no longer works | Confirm the executable path is unchanged, or regenerate the shortcut. |
| Update check is unavailable | Check your network connection and the official Releases page; pre-release repository access may be restricted. |
| Windows displays an unrecognized-app warning | Current Alpha builds are unsigned. Verify the download source and checksum; do not disable Windows security protections. A checksum alone does not establish publisher identity. |

For reproducible issues, include the application version, Windows version, steps, expected behaviour and actual behaviour. Redact sensitive or personally identifying information from logs and screenshots.
