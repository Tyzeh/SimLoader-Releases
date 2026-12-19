<p align="center">
  <img src="assets/SimLoader.png" alt="" width="88">
</p>

<h1 align="center">Sim Loader</h1>
<p align="center"><strong>Your sim-racing tools. One profile. One click.</strong></p>

<p align="center">
  <a href="https://github.com/Tyzeh/SimLoader-Releases/releases/download/v1.0.2/SimLoader_v1.0.2-win-x64.zip"><strong>Download v1.0.2 for Windows x64</strong></a> ·
  <a href="https://github.com/Tyzeh/SimLoader-Releases/releases/download/v1.0.2/SimLoader_v1.0.2-win-x64.zip.sha256">SHA-256</a> ·
  <a href="https://github.com/Tyzeh/SimLoader-Releases/releases">All releases</a>
</p>

<p align="center">
  <a href="docs/usage.md">Usage guide</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Tyzeh/SimLoader-Releases/issues">Report an issue</a>
</p>

Start iRacing, Trading Paints and Garage 61 together from Steam’s **Play** button or a desktop shortcut. Sim Loader can stay in the system tray while you race. When you finish, **Stop Profile** closes the apps you’ve chosen.

<p align="center">
  <a href="assets/profiles-list.png"><img src="assets/profiles-list.png" alt="Sim Loader v1.0.2 in List view with four iRacing apps and Garage 61 Agent set to Profile stop only" width="960"></a>
</p>

## Get started

1. Download the ZIP and [verify its checksum](docs/usage.md#backup-update-and-rollback). Extract `Sim Loader.exe` into a permanent folder. The portable build includes the .NET runtime.
2. Run Sim Loader as a normal user. Choose a profile and select **+ Add Apps**. Use **Detect Apps** to find supported tools or browse for an executable.
3. Choose which apps to start and stop, then click **Start Profile**. Each app also has individual controls.

**Upgrading from v1.0.1?** Export a backup in Settings, exit Sim Loader from the tray and replace the executable in its existing folder. Your profiles and shortcuts carry over. [See what changed in v1.0.2](docs/v1.0.2-release-notes.md).

**Windows 11 x64** · The executable is unsigned. Windows may display an unknown publisher or reputation warning. Use the official download, check the hash and keep Windows security protections enabled.

## Set up Steam

Include the simulator UI in your profile. In v1.0.2, open **Profiles → … → Create Shortcuts**, choose **Start Profile** and select your profile. Tick **Start in system tray** if you want Sim Loader to stay out of sight.

Click **Copy Steam Options**. Save any existing options, then paste the copied line into the game’s **Properties → Launch Options** in Steam.

Sim Loader launches the apps in your profile and ignores the trailing Steam command. If Sim Loader is already running, Steam may still show **Play**. Exit Sim Loader before launching for Steam’s **Running** indicator. [Manual setup and rollback](docs/usage.md#steam-integration-v101-or-newer).

## Choose what starts and stops

If Garage 61 already starts its agent, include the launcher in both profile actions. Set the agent to **Profile stop only** so Sim Loader can close it without starting a second copy.

Save your work and let uploads finish before stopping a profile. **Stop Profile** can close matching apps that were already running. Forced termination after a timeout can discard unsaved changes.

| Grid view | Settings |
| :---: | :---: |
| [![The iRacing profile in Grid view](assets/profiles-grid.png)](assets/profiles-grid.png) | [![Tray, shutdown, appearance and maintenance settings](assets/settings.png)](assets/settings.png) |

<details>
<summary>App Library and profile options</summary>

Reuse an app in several profiles. Edit its executable and icon once in the shared library, then choose arguments, delays, launch preferences and optional administrator access per profile.

**Detect Apps** supports iRacing UI, Trading Paints, Garage 61, SimHub and Crew Chief. Review detected paths before adding them. You can add other apps manually.

![Shared App Library in v1.0.0 with personal folder names hidden](assets/app-library.png)

</details>

## Updates and privacy

**Check for Updates** contacts the official GitHub releases API and sends the installed version in the User-Agent along with ordinary connection metadata. Downloads and installation are manual. Sim Loader has no background update polling or application telemetry.

Settings, icons and logs stay in `%LOCALAPPDATA%\Sim Loader`. Daily log files are capped at 5 MiB. Sim Loader removes dated logs older than the 30-day retention window at startup. [Backup and restore instructions](docs/usage.md#backup-update-and-rollback).

## Support

[Report an issue](https://github.com/Tyzeh/SimLoader-Releases/issues) with your Sim Loader version, Windows version, steps to reproduce and expected and actual behaviour. Remove personal information from screenshots and logs.

Tested on Windows 11 x64 with iRacing. Compatibility with every simulator, display configuration and Windows environment is unverified.

Sim Loader is an independent utility with no affiliation to the simulator or companion app developers.

Developed by **Ty Nethercott (Tyzeh)**. © 2026 Ty Nethercott.
