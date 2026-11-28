# Aquilon releases

This repository serves the [Sparkle update feed](appcast.xml) and the release notes for Aquilon.

## Installation

Download the signed ZIP from the [latest release](https://github.com/luminose-fr/breathwork-player-releases/releases/latest), extract it and copy Aquilon.app to Applications. Aquilon 1.5 requires Apple Silicon and macOS 27 or later. The [1.4.3 archive](BreathworkPlayer-1.4.3.zip) remains available for macOS 26.

The app is signed ad hoc. For a trusted first install downloaded from this repository, clear its quarantine flag after copying the app to Applications:

```sh
xattr -dr com.apple.quarantine /Applications/Aquilon.app
```
Subsequent updates are authenticated with the public key in the installed app. Choose **Check for Updates…** in the app menu to check immediately.

## Updating from 1.5.2 or earlier

Aquilon 1.6.0 changes the app’s internal identifier, and macOS ties settings and folder permissions to it. After the update, Aquilon opens on its welcome screen with default settings. Your playlists, phases and analysis are untouched, inside your library: choose **Open Existing Library** and select it, then use **Reconnect…** for each music folder in Settings › Library. This is needed once.

## Distribution

The feed lists each build’s minimum macOS version, download URL and Sparkle archive signature. Starting with 1.5.0 the ZIP is attached to the corresponding GitHub Release. The 1.4.3 ZIP and its patches stay in this repository, at their original addresses, so installations on macOS 26 can still update.

When publishing a new version, upload its signed ZIP to the public tag and confirm that the download is available before pushing the commit containing the updated feed to `main`.
