# Statoryo

An intelligent statistical research workspace for the desktop: from research questions to
reproducible statistical evidence. Statoryo imports your data, screens its quality, records every
change, runs the analyses (from descriptives and regression to structural equation modelling), and
writes reports. R and Quarto are included, so nothing else needs to be installed.

**Download:** see [Releases](../../releases) (on the right). The newest version is marked *Latest*.

Statoryo is free for personal, educational and research use; commercial use needs the author's
written permission (see [LICENSE.md](LICENSE.md)). It is not open source: this repository holds the
downloads only, and the source code is not published.

## Which file?

| Computer | File | Install |
|---|---|---|
| Windows 10 or 11 (64-bit) | `Statoryo_<version>_x64-setup.exe` | Run it. |
| Ubuntu, Debian and similar Linux | `Statoryo_<version>_amd64.deb` | `sudo apt install ./Statoryo_<version>_amd64.deb` |
| Any 64-bit Linux | `Statoryo_<version>_amd64.AppImage` | `chmod +x Statoryo_<version>_amd64.AppImage`, then open it. |

The Linux packages need a recent system: Ubuntu 24.04 or newer, or another distribution of the same
age. A release notes at the top when a platform's package is still to come.

**The offline edition** (`Statoryo-Offline_…`) is the same app without any online features: it
contains no code that connects to the internet, and its assistant cannot be turned on. It installs
beside the standard edition.

## The first start

The packages are not yet signed with a code-signing certificate, so your computer may warn you once:

- **Windows:** SmartScreen says "Windows protected your PC". Click **More info**, then **Run anyway**.
- **Linux (AppImage):** allow it to run (the `chmod +x` above, or Properties, Permissions,
  *Allow executing file as program*).

## Check a download

Each release has a `SHA256SUMS.txt` with the checksum of each package:

```bash
sha256sum --check --ignore-missing SHA256SUMS.txt
```

On Windows (PowerShell): `Get-FileHash .\Statoryo_<version>_x64-setup.exe`, and compare it with the line in `SHA256SUMS.txt`.

## Your data

Statoryo keeps your projects and data on your own computer. It connects to the internet only when
you ask it to: the AI assistant, once you turn it on with your own key and agree to what it sends,
and a check for updates (both in the standard edition only).

## Problems and ideas

Open an [issue](../../issues/new/choose). Please do not attach participant data.

## Other people's software

Statoryo includes R, R packages and Quarto, each under its own licence: see
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
