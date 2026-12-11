# Path of Tracking 2 (PoT2)

**English** | [Русский](README_RU.md)

Path of Tracking 2 (PoT2) is an independent Windows application for monitoring participants in public **Path of Exile II** ladders. It brings ladder standings, character details, experience progress, and estimated activity information together in configurable windows.

PoT2 is a community project by **FaithfulGuardian**. It is not an official Path of Exile II product and is not affiliated with the game developers. The application does not require you to sign in to your game account or provide your game password.

- **Download:** [Latest published release — v0.501 (Pre-release)](https://github.com/FaithfulGuardian/PoT2-Releases/releases/tag/v0.501)
- **All releases:** [PoT2 Releases](https://github.com/FaithfulGuardian/PoT2-Releases/releases)
- **Contact:** [pathoftracking@gmail.com](mailto:pathoftracking@gmail.com)
- **Optional support:** [FaithfulGuardian on Boosty](https://boosty.to/faithful_guardian)

> **Pre-release notice:** v0.501 is an early release intended for initial evaluation and testing. It may contain bugs and is not a stable release.

## What PoT2 does

- Tracks characters in public Path of Exile II ladders and displays their ranks.
- Shows character and profile names, class and ascendancy, level, and experience.
- Displays experience progress and, where enough observations are available, approximate experience gain per hour and time-to-level estimates.
- Estimates activity from changes between observations. Activity labels are not a direct confirmation of a player's live connection status.
- Provides participant information, locally collected history, and charts for reviewing experience and activity over time.
- Offers configurable cards, list mode, filters, bookmarks, and support for multiple windows.

The exact information available depends on the selected league and the data currently available to the application.

## Download and run

1. Open the [v0.501 release page](https://github.com/FaithfulGuardian/PoT2-Releases/releases/tag/v0.501).
2. In **Assets**, download **[PathOfTracking2.exe](https://github.com/FaithfulGuardian/PoT2-Releases/releases/download/v0.501/PathOfTracking2.exe)**.
3. Save the file in a folder where you want to keep the application.
4. Run `PathOfTracking2.exe`.

Use the EXE attached to the release. GitHub's automatically generated **Source code (zip)** and **Source code (tar.gz)** archives are not ready-to-run application packages.

The published executable is self-contained for normal use: you do not need to install Python, Git, or the development dependencies separately.

## Verify the download

The release includes a SHA-256 checksum file: [PathOfTracking2.exe.sha256](https://github.com/FaithfulGuardian/PoT2-Releases/releases/download/v0.501/PathOfTracking2.exe.sha256).

After downloading both files into the same folder, run PowerShell:

```powershell
$expected = ((Get-Content .\PathOfTracking2.exe.sha256 -Raw).Trim() -split '\s+')[0]
$actual = (Get-FileHash .\PathOfTracking2.exe -Algorithm SHA256).Hash

if ($actual -eq $expected) {
    "SHA256 OK"
} else {
    throw "SHA256 mismatch: expected $expected; actual $actual"
}
```

Download the application only from this repository's [official Releases page](https://github.com/FaithfulGuardian/PoT2-Releases/releases).

## Settings and local data

PoT2 stores its settings and local application data separately from the executable, in the current Windows user's profile:

```text
%APPDATA%\PathOfTracking2
```

This means replacing the EXE during an update normally leaves your settings and locally stored history intact. Do not delete this folder when updating if you want to keep that data. You can also use the application's settings export/import options to make and restore a backup.

## Updating

1. Exit PoT2 completely, including from the system tray.
2. Keep a backup of `%APPDATA%\PathOfTracking2` or export your settings.
3. Download the new `PathOfTracking2.exe` from the intended release.
4. Replace the old executable and launch the new one.

Pre-releases are intended for testing. The application's stable-update check may not offer pre-release builds, so use the Releases page to install one manually.

## Troubleshooting

**The window is empty or data is not updating.** Check your internet connection and selected league, then use the manual refresh command once. Some data may not be available immediately.

**An activity status looks inaccurate.** Activity is inferred from experience changes and observation intervals. It is not a live game-connection indicator.

**A value is shown as N/A.** The required information may not be available yet, or there may not be enough observations to calculate it. Check again after a later update.

**Participant history or a chart is empty.** Some statistics require multiple observations collected over time. Newly tracked characters may not have enough history yet.

**Settings appear to be missing.** Confirm that you are running PoT2 under the expected Windows user account. The application data folder is `%APPDATA%\PathOfTracking2`.

## License and support

The release includes the project [LICENSE](https://github.com/FaithfulGuardian/PoT2-Releases/releases/download/v0.501/LICENSE), [third-party license information](https://github.com/FaithfulGuardian/PoT2-Releases/releases/download/v0.501/THIRD_PARTY_LICENSES.txt), and [third-party notices](https://github.com/FaithfulGuardian/PoT2-Releases/releases/download/v0.501/THIRD_PARTY_NOTICES.md). Refer to those files for the applicable terms and attributions.

PoT2 is free to use and contains no advertising. Support is entirely voluntary and is not required to access the application's features.

- [Support the developer on Boosty](https://boosty.to/faithful_guardian)
- [Browse PoT2 releases](https://github.com/FaithfulGuardian/PoT2-Releases/releases)
- [Contact the developer](mailto:pathoftracking@gmail.com)
