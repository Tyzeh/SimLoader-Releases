# Sim Loader changelog

[Latest Windows download](https://github.com/Tyzeh/SimLoader-Releases/releases/latest) · [Installation and updates](docs/usage.md#backup-update-and-rollback)

## [v1.0.2](https://github.com/Tyzeh/SimLoader-Releases/releases/tag/v1.0.2) · 19 December 2026

- **Copy Steam Options** builds the full launch line for your selected profile, including the optional tray setting.
- Profile cards identify start-only, stop-only and manual apps.
- Steam library detection allocates less memory. Empty profiles skip polling, and unchanged app states avoid unnecessary redraws.
- Backup imports validate settings and reuse matching icons. Startup handling protects unrelated Windows entries.
- Long confirmations scroll and default to Cancel. Keyboard controls and delay labels are clearer.

Existing v1.0.1 profiles and Steam launch options carry over. [Full release notes](docs/v1.0.2-release-notes.md).

## [v1.0.1](https://github.com/Tyzeh/SimLoader-Releases/releases/tag/v1.0.1) · 15 December 2026

- Launch a profile from Steam with `--start-profile "iRacing" --tray -- %command%`.
- **Start Profile** shortcuts can hide Sim Loader in the tray without changing saved startup preferences.
- Profile launch works with an existing instance. Steam may still show **Play** in that case.

## [v1.0.0](https://github.com/Tyzeh/SimLoader-Releases/releases/tag/v1.0.0) · 15 December 2026

- First stable Windows x64 release with reusable profiles, shared app definitions and individual or grouped controls.
- Configure launch arguments, delays, window preferences and optional elevation per app.
- Manage profiles from the tray, shortcuts or command line. Export backups, review logs and check for updates manually.

[Original release notes](docs/v1.0.0-release-notes.md).
