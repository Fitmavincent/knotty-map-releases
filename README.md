# Knotty Map downloads

Knotty Map is a desktop app for exploring how code fits together. Open a folder or combine several repositories in a workspace. Follow a call from a screen to a service, inspect what a change could affect, or see how a CI/CD pipeline reaches production.

[**Browse releases and download installers**](https://github.com/Fitmavincent/knotty-map-releases/releases)

This repository hosts packaged downloads, release notes and SHA-256 checksums. The application source is private.

## Choose a package

| Platform | Download | Installation |
| --- | --- | --- |
| macOS 13.3 or newer, Apple silicon or Intel | `KnottyMap_<version>_universal.dmg` | Open the disk image and drag Knotty Map to Applications. |
| Windows x64 | `KnottyMap_<version>_x64-setup.exe` | Run the installer. Setup needs internet access if Microsoft Edge WebView2 is missing. |

Read the release notes for signing and compatibility details. Previews may have platform limitations. GitHub's automatically generated source archives contain this downloads page only.

## Verify your download

Download the matching `.sha256.txt` file alongside the installer. In Terminal on macOS, run the following from your download directory, substituting the version you downloaded.

```sh
shasum -a 256 -c KnottyMap_0.1.0_universal.dmg.sha256.txt
```

On Windows, compare the result of this PowerShell command with the checksum file.

```powershell
(Get-FileHash .\KnottyMap_0.1.0_x64-setup.exe -Algorithm SHA256).Hash
```

## Privacy and feedback

Local maps work offline. Opening a Git URL, connecting a code host and requesting a local model explanation are optional. Review what you share before sending it to a model.

[Report an issue](https://github.com/Fitmavincent/knotty-map-releases/issues) with your app version, operating system and steps to reproduce it. Keep private source code, credentials and repository addresses out of public reports.
