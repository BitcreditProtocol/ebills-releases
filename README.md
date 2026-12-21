# eBills

Downloads for **eBills**, the Bitcredit e-bill app. This repository holds only
release files, checksums and the changelog; the app's source code is not
published here.

<p>
  <img src="screenshots/01-issue-e-bill.png" width="160" alt="Issue an e-bill">
  <img src="screenshots/02-accept-e-bill.png" width="160" alt="Accept an e-bill">
  <img src="screenshots/03-endorse-e-bill.png" width="160" alt="Endorse an e-bill">
  <img src="screenshots/04-minting.png" width="160" alt="Request to mint">
  <img src="screenshots/05-redemption.png" width="160" alt="Redemption">
</p>

## Download

Get the newest version from
[Releases](https://github.com/BitcreditProtocol/ebills-releases/releases/latest):

| Platform | File |
| --- | --- |
| Android | [`ebills-android.apk`](https://github.com/BitcreditProtocol/ebills-releases/releases/latest/download/ebills-android.apk) |
| macOS 12 or newer | [`ebills-macos.dmg`](https://github.com/BitcreditProtocol/ebills-releases/releases/latest/download/ebills-macos.dmg) |
| Windows installer | [`ebills-windows-x64-setup.exe`](https://github.com/BitcreditProtocol/ebills-releases/releases/latest/download/ebills-windows-x64-setup.exe) |
| Windows portable | [`ebills-windows-x64.zip`](https://github.com/BitcreditProtocol/ebills-releases/releases/latest/download/ebills-windows-x64.zip) |
| Linux (x64) | [`ebills-linux-x64.tar.gz`](https://github.com/BitcreditProtocol/ebills-releases/releases/latest/download/ebills-linux-x64.tar.gz) |

On Android, you can also install eBills from [Zapstore](https://zapstore.dev/apps/org.bitcr.ebills).

On macOS you can also install it with Homebrew:

    brew install --cask bitcreditprotocol/tap/ebills

The Windows files are not code-signed yet, so Windows SmartScreen may warn
before the first start.

## Verify a download

Every release lists the SHA-256 of each file in `SHA256SUMS`:

    sha256sum --check --ignore-missing SHA256SUMS

Releases are immutable, and GitHub attests each one. With the
[GitHub CLI](https://cli.github.com/) you can check that a file is exactly the
one published:

    gh release verify-asset <tag> <file> --repo BitcreditProtocol/ebills-releases

## Good to know

- Each release also shows GitHub's automatic "Source code" archives. They
  contain only this README and the changelog, not the app's source.
- Your identity is a key pair on your device. There is no account and no
  server-side recovery: keep your seed phrase safe.
- The Android APK here is signed with a different key than the Google Play
  version, so you can't update from one to the other. Stay with one source.

## Changes and security

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version and
[SECURITY.md](SECURITY.md) to report a vulnerability.
