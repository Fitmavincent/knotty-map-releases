# Knotty Map downloads

Knotty Map is a desktop app for exploring how code fits together. Open a folder or combine several repositories in a workspace. Follow a call from a screen to a service, inspect what a change could affect, or see how a CI/CD pipeline reaches production.

[**Browse releases and download installers**](https://github.com/Fitmavincent/knotty-map-releases/releases)

This repository hosts packaged downloads, release notes and SHA-256 checksums. The application source is private.

## Choose a package

| Platform | Download | Installation |
| --- | --- | --- |
| macOS 13.3 or newer, Apple silicon or Intel | `KnottyMap_<version>_universal.dmg` | Open the disk image and drag Knotty Map to Applications. |
| Windows x64 | `KnottyMap_<version>_x64-setup.exe` | Run the installer. Setup needs internet access if Microsoft Edge WebView2 is missing. |

Read the release notes for signing and compatibility details. Previews may have platform limitations. GitHub's automatically generated source archives contain this guide and any channel manifests.

## Updating Knotty Map

Version 0.3.1 and newer check for updates on launch. To disable this or switch between Stable and Preview, open **Settings → Updates** with the button beside Theme or press ⌘, on Mac or Ctrl+, on Windows and choose Updates. Check manually in the application menu on macOS or Help on Windows. Select **Install and restart** to download and verify the update before installation.

Install the DMG or EXE manually for your first install or when upgrading from a version older than 0.3.1. The app archive, signatures and latest.json are for the built-in updater.

## Verify your download

Download the matching `.sha256.txt` file alongside the installer. In Terminal on macOS, run the following from your download directory, substituting the version you downloaded.

```sh
shasum -a 256 -c KnottyMap_0.4.1_universal.dmg.sha256.txt
```

On Windows, compare the result of this PowerShell command with the checksum file.

```powershell
(Get-FileHash .\KnottyMap_0.4.1_x64-setup.exe -Algorithm SHA256).Hash
```

## Support and feedback

Choose **Support** beside Settings or **Help → Contact support**. When private support is available, the app opens Orange Pulse in your browser. Choose **Private support** or **Suggest an idea**. Use the same browser profile to check replies. Orange Sparks Studio saves messages in its private support inbox. If forwarding is enabled, its team also receives a copy in a restricted Discord forum. You do not need a Discord account.

**Public feedback** lets you review an issue and copy it to GitHub. You decide what to publish. Keep credentials, private code and security reports out of both channels.

## Privacy

Local maps work offline. Opening a Git URL, connecting a code host and using Explain are optional. Explain can use a local model or send your reviewed request to Anthropic, OpenAI or Google with your API key. Check for private code and secrets before sending. API charges may apply. In **Settings → Models**, you can also use a supported Claude Code or Codex subscription. Codex uses a separate ChatGPT sign-in for Knotty Map. Your plan’s limits apply. Manage accounts under **Code hosts** and themes under **Appearance**.

[Report an issue](https://github.com/Fitmavincent/knotty-map-releases/issues) with your app version, operating system and steps to reproduce it. Keep private source code, credentials and repository addresses out of public reports.
