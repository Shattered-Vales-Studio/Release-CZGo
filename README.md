# Checker$Z releases

Official releases of **Checker$Z** by Shattered Vales Studio Inc.: the game for Windows, macOS, and Linux, and its official packs. This repository holds releases only. It contains no source code.

## What is here

- **Game releases.** One GitHub release per version and phase, tagged `game/<phase>/v<version>`, such as `game/alpha/v0.8.0.0`. Each carries the installers and archives for every platform, the server packages, the patch notes, and a `SHA256SUMS` file. A release's files are never replaced.
- **Pack releases.** One per pack version and phase, tagged `pack/<phase>/<pack>/v<version>`.
- **What is newest.** Small signed files on the default branch, at addresses that never change:
  - `game/<phase>/latest.json`: the newest game version for each platform, with each file's address, size, and SHA-256.
  - `packs/<phase>/index.json`: the official packs and where each one is.

The phases are `alpha`, `beta`, and `release`. They never mix: a build only ever reads its own phase's files.

## How the game uses it

The game checks the signature on a "what is newest" file with a key built into it, then checks each download's size and SHA-256 against that file, before anything is installed or opened. GitHub is only where the files are kept; a file that does not match is refused.

Direct downloads update themselves from here. Store versions are updated by their store.

## Installing

Download the installer for your system from the newest release of your phase:

- **Windows:** `CheckerZ-…-Windows-x64-Setup.exe` (or `-ARM64-`). It installs for your account only and needs no administrator rights.
- **macOS:** `CheckerZ-…-macOS.dmg`. Open it and drag the game to Applications.
- **Linux:** `CheckerZ-…-Linux-x86_64.tar.gz` (or `-aarch64`). Unpack it and run the install program inside.

Until the installers are signed with the studio's certificates, Windows and macOS warn about an unidentified developer when they are first opened.

## Questions and problems

This repository is not watched for issues or pull requests. Visit [shatteredvales.studio](https://shatteredvales.studio).

© Shattered Vales Studio Inc. All rights reserved.
