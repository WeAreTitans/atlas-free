# TITAN.ATLAS Free

**Free public beta installers for TITAN.ATLAS Free on Windows, macOS and Ubuntu.** No checkout and no account are required to download.

This repository carries the Windows and macOS installers, the checksums for Windows, macOS and Ubuntu, and an issue tracker for beta feedback. The current Ubuntu build is downloaded from titanatlas.world. The application source is not published here.

| Platform | Version | Installer | SHA-256 |
| :--- | :--- | :--- | :--- |
| Windows 10 or 11, 64-bit | 0.1.6 beta | `titan-atlas-free_0.1.6_windows-x64-setup.exe` (238.5 MB) | `e6ce05e57d57d03c815b11c519a2746e74ec0d963b9cb6862ac7fe79a0bf0d36` |
| macOS 13 or later, Apple silicon | 0.1.6 beta | `titan-atlas-free_0.1.6_macos-arm64.dmg` (46.7 MB) | `fe041d09a2a3a0abcae948e40d42b54deaac0ff364d4740368ca204573828e25` |
| Ubuntu 24.04 or later, 64-bit | 049.1 beta | [`atlas-twilight-linux-x64-public-2ab4263.tar`](https://titanatlas.world/downloads/ubuntu/atlas-twilight-linux-x64-public-2ab4263.tar) (46.4 MB) | `19be702fa5acc8bb2686c35a6736b96ae1965d29dd566d655dafcf5108b4cce2` |
| Ubuntu installer script | 049.1 | [`atlas-install.sh`](https://titanatlas.world/downloads/ubuntu/atlas-install.sh) | `18053b5327e8d0e758b580455f461fc078eff02c394e9ed15b7c9e37779ba4eb` |

**[Windows and macOS: download from the latest release →](https://github.com/WeAreTitans/atlas-free/releases/latest)**

**[Ubuntu: download 049.1 from titanatlas.world →](https://titanatlas.world/downloads/)**

The Windows and macOS installers here are byte-identical to the ones at [titanatlas.world/downloads](https://titanatlas.world/downloads/). The Ubuntu 0.1.5 package in the November releases is an older build. Use 049.1 instead.

## Install

**Windows:** run the installer. It installs for your Windows user and includes Microsoft's WebView2 runtime. The installer is not signed yet, so Windows SmartScreen may warn: check its checksum before you run it.

**macOS:** open the disk image and drag **Titan.Atlas Free** to Applications. The disk image and the app are signed with Developer ID and notarized by Apple.

**Ubuntu:** download the archive and `atlas-install.sh` into the same folder, open a terminal there and run:

```bash
bash atlas-install.sh install \
  atlas-twilight-linux-x64-public-2ab4263.tar \
  19be702fa5acc8bb2686c35a6736b96ae1965d29dd566d655dafcf5108b4cce2 \
  f355b0262b2c4912f7874ee6e246f43d46cec800f6cc04412099f45e6a87d86f
```

The first long number is the archive's checksum and the second is the Atlas program's. The installer refuses to continue if either one does not match. It installs for your user only and does not need `sudo`. Start Atlas with `~/.local/bin/titan-atlas-twilight`. To go back to the build you had before, close Atlas and run `bash atlas-install.sh rollback`.

Atlas uses Ubuntu's own web view. If it does not start, run `sudo apt install libwebkit2gtk-4.1-0`. The Ubuntu archive is not signed yet.

## Verify what you downloaded

For Windows and macOS, download `SHA256SUMS` from the same release and run this in the folder that holds the installer.

On Windows (PowerShell):

```powershell
Get-FileHash .\titan-atlas-free_0.1.6_windows-x64-setup.exe -Algorithm SHA256
```

Compare the result with the Windows line in `SHA256SUMS`.

On macOS:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

On Ubuntu, compare the result with the two Ubuntu rows in the table above:

```bash
sha256sum atlas-twilight-linux-x64-public-2ab4263.tar atlas-install.sh
```

On macOS you can also ask Gatekeeper directly. It should report `source=Notarized Developer ID`.

```bash
spctl -a -vvv -t open --context context:primary-signature titan-atlas-free_0.1.6_macos-arm64.dmg
```

## What is in this beta

- **Windows 0.1.6** is the first Windows beta, for Windows 10 and 11, 64-bit. It includes Gmail read and send through your own Google account, with the same test-user limit as macOS, and a Mail screen that uses the whole window.
- **macOS 0.1.6** adds Gmail read and send through your own Google account. Google's app verification is still pending, so Connect Gmail works only for listed test users.
- **Ubuntu 049.1** replaces 0.1.5. Its installer makes its own private folders, Atlas checks every installed file each time she starts, and your last version is kept so you can roll back. It includes Gmail read and send, with the same test-user limit. The app and its files carry the name Titan.Atlas Twilight Edition.
- **All three** are local betas for one person, with the Home and Life experiences.

Atlas Free is a beta under active development. Its independent release acceptance is still open. The release notes say what each build does and does not include, and the [Atlas Upgrades board](https://titanatlas.world/atlas/upgrades/) keeps the full engineering record.

## Feedback and bugs

[Open an issue](https://github.com/WeAreTitans/atlas-free/issues/new/choose) using the beta feedback form. **Do not paste emails, passwords, tokens, account names or anything else personal into an issue.** Issues here are public.

Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## Terms

Atlas Free is free to download and use. Use is governed by the [Titan.Atlas Terms](https://titanatlas.world/terms/) and the [Privacy notice](https://titanatlas.world/privacy/). Atlas Free is not open-source software, and this repository grants no licence to its source code.

TITAN.ATLAS is operated by SynOct LLC. Contact: atlas@titanatlas.live · [titanatlas.world](https://titanatlas.world/)
