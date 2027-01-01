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
| Mac with Apple silicon (M1 or newer) | `Statoryo_<version>_aarch64.dmg` | Open it and drag Statoryo to Applications. |
| Windows 10 or 11 (64-bit) | `Statoryo_0.3.0-beta.1_x64-setup.exe`, in the [0.3.0-beta.1 release](../../releases/tag/v0.3.0-beta.1) | Run it. |

From 0.3.0-beta.2 on, new versions are released for macOS only. The last Windows package is
0.3.0-beta.1.

## The first start

The packages are not signed with a developer certificate (the Mac app is signed ad hoc from
0.3.0-beta.2, but not notarised), so your computer may warn you once:

- **Windows:** SmartScreen says "Windows protected your PC". Click **More info**, then **Run anyway**.
- **macOS:** the first time, macOS says it cannot check Statoryo for malicious software. Open
  **System Settings**, then **Privacy & Security**, scroll down and click **Open Anyway** next to
  the message about Statoryo, then confirm.

## Check a download

Each release has a `SHA256SUMS.txt` with the checksum of each package:

- **Windows (PowerShell):** `Get-FileHash .\Statoryo_<version>_x64-setup.exe`
- **macOS (Terminal):** `shasum -a 256 Statoryo_<version>_aarch64.dmg`

Compare the result with the line for that file in `SHA256SUMS.txt`.

## Your data

Statoryo keeps your projects and data on your own computer. It connects to the internet only when
you ask it to: the AI assistant, once you turn it on with your own key and agree to what it sends,
and a check for updates.

## Problems and ideas

Open an [issue](../../issues/new/choose). Please do not attach participant data.

## Other people's software

Statoryo includes R, R packages and Quarto, each under its own licence: see
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
