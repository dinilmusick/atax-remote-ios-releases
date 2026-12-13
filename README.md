# ATAX Remote — iOS Releases

Public binary-only release channel for **ATAX Remote for iOS**.

> **Note:** This repository distributes compiled release artifacts, TestFlight distribution links, and release metadata only. The application source code is maintained in a private repository.

## Download

1. Check [`latest.json`](./latest.json) or visit the [GitHub Releases](https://github.com/dinilmusick/atax-remote-ios-releases/releases) page for the latest IPA or TestFlight invite link (`testFlightUrl`).
2. Install via TestFlight (recommended) or sideload the signed `.ipa` using Apple Configurator / Xcode Devices.

## SHA-256 Verification

When downloading an `.ipa` directly, verify its SHA-256 digest against the `sha256` field in [`latest.json`](./latest.json) or the release notes:

```bash
# macOS
shasum -a 256 atax-remote-ios.ipa

# Linux
sha256sum atax-remote-ios.ipa
```

Confirm the output hash matches the published `sha256` digest exactly.

## Release Metadata (`latest.json`)

Automated clients and update checkers can poll `latest.json` on the `main` branch for the latest `versionName`, `buildNumber`, `ipaUrl`, `testFlightUrl`, `sha256`, `releaseNotes`, and `publishedAt` timestamp.
