# CloudMachine releases

Release downloads of **CloudMachine** for macOS: native Time Machine backups to Google Drive, with a menu-bar app.
This repository holds only the release disk images and their SHA-256 sums. It contains no source code; the source
repository is private.

Product page: https://renacode.com/cloudmachine

## Install

```sh
brew install --cask renacode/tap/cloudmachine
```

Homebrew finds the cask in [RenaCode/homebrew-tap](https://github.com/RenaCode/homebrew-tap); nothing needs to be
added first. `brew upgrade --cask renacode/tap/cloudmachine` installs new versions.

Requirements: macOS 14 (Sonoma) or newer (the app is a universal build, Apple silicon and Intel), a Google account, and [Lima](https://lima-vm.io)
(`brew install lima`). After installing, open the app (`open -a CloudMachine`); its window lists the remaining
setup steps.

## What is in a release

Each release (tag `vX.Y.Z`) has two assets:

- `CloudMachine-X.Y.Z.dmg`: the app.
- `CloudMachine-X.Y.Z.dmg.sha256`: its checksum. To check a manual download:
  `shasum -a 256 -c CloudMachine-X.Y.Z.dmg.sha256`.

Releases are published automatically by the private build repository when a version is tagged, and the Homebrew
cask is updated at the same time.

## Signing and notarization

Since 1.3.55 the app is signed with an Apple Developer ID, with the hardened runtime, and notarized by Apple; the
notarization ticket is stapled, so Gatekeeper accepts a manually downloaded copy as it is. Earlier releases were
signed with a self-signed certificate and are not notarized.

## Full Disk Access

CloudMachine needs **Full Disk Access** (System Settings, Privacy & Security) to read when Time Machine last finished
a backup. The app's setup window opens the right pane. The permission is tied to the signing certificate, so you
grant it once and it survives upgrades.

## Uninstalling

Uninstalling does not stop the background agents or delete the upload buffer, which may hold backups not yet sent to
Google Drive. Before `brew uninstall`, run `cloudmachine-agent prepare-shutdown`; `brew info --cask
renacode/tap/cloudmachine` lists the remaining steps.

## Support

Report bugs and ideas through the app (Report a bug) or by e-mail at contact@renacode.com.
