# Kueon releases

Downloadable builds of Kueon for macOS. This repository contains release information and installers; the application source is maintained separately.

## Download

[View releases and download Kueon](https://github.com/anishghimire862/kueon-releases/releases)

The first release is an early preview. Read its installation instructions and known limitations before downloading.

## macOS preview

- The universal DMG includes native Intel (`x86_64`) and Apple Silicon (`arm64`) binaries.
- Builds are ad-hoc signed and are not notarized by Apple. macOS may block first launch.
- Building and signature verification do not establish compatibility with every macOS version. See each release for its validation status.
- Updates are manual: download the newer DMG, quit Kueon, and replace the app in Applications.

## Installation

1. Download the `.dmg` asset from the release.
2. Open it and drag Kueon into Applications.
3. Open Kueon from Applications.
4. If macOS blocks the unnotarized app, review [Apple's guidance](https://support.apple.com/en-us/102445). If you choose to trust this download, use System Settings > Privacy & Security > Open Anyway after attempting to open it.

## Verify a download

Download `SHA256SUMS.txt` alongside the DMG into the same folder, then run:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

This checks that the file matches the published checksum; it does not replace Apple notarization.

## Feedback

[Report a problem](https://github.com/anishghimire862/kueon-releases/issues). Include your macOS version, Mac processor type, and steps to reproduce. Remove credentials, server addresses, personal paths, and other private information before posting.

GitHub's automatically generated "Source code" archives contain only this distribution repository, not the application's source.
