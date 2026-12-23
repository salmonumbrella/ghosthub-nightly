<p align="center">
  <img src="https://raw.githubusercontent.com/kenn-io/ghosthub/main/Resources/AppIcon/Ghosthub.svg" width="160" height="160" alt="Ghosthub app icon">
</p>

<h1 align="center">ghosthub-nightly</h1>

<p align="center">
  <a href="https://github.com/kenn-io/ghosthub/blob/main/Package.swift"><img src="https://img.shields.io/badge/Swift-6.2-F05138?logo=swift&amp;logoColor=white" alt="Swift 6.2"></a>
  <a href="https://github.com/kenn-io/ghosthub/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg" alt="License: Apache 2.0"></a>
  <a href="https://ghosthub.ai/docs/"><img src="https://img.shields.io/badge/Docs-ghosthub.ai-blue" alt="Docs"></a>
  <a href="https://discord.gg/fDnmxB8Wkq"><img src="https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&amp;logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://ghosthub.ai/docs/">Documentation</a> ·
  <a href="https://github.com/kenn-io/ghosthub/blob/main/docs/release.md#enrolling-in-and-leaving-nightly">Setup Guide</a> ·
  <a href="https://github.com/kenn-io/ghosthub-nightly/releases/latest">Latest Nightly</a>
</p>

**Automated nightly builds of Ghosthub, for trying changes before a stable release.**

[Ghosthub](https://github.com/kenn-io/ghosthub) is a native Mac hub for local
and remote terminal multiplexers such as tmux, Herdr, and Zellij. This
repository holds its nightly builds: signed Mac apps built from Ghosthub's
`main` branch, published as [releases](https://github.com/kenn-io/ghosthub-nightly/releases).
The source code lives in [kenn-io/ghosthub](https://github.com/kenn-io/ghosthub).

<p align="center">
  <img src="https://raw.githubusercontent.com/kenn-io/ghosthub/refs/heads/website-assets/hero.png" width="960" alt="Ghosthub showing local and remote tmux, Herdr, and Zellij sessions alongside tmux-backed worktrees">
</p>

> **Nightly builds are unsupported and may contain regressions.** For everyday
> use, install the
> [latest stable release](https://github.com/kenn-io/ghosthub/releases/latest).

## What you can do

- **Try changes early.** A scheduled job publishes a new build when `main` has
  moved since the last one. Each release links its source commit.
- **Stay up to date.** Once installed, Ghosthub Nightly gets its updates from
  this repository's [update feed](https://github.com/kenn-io/ghosthub-nightly/releases/latest/download/appcast.xml),
  separate from the stable one.
- **Go back to an earlier build.** Download an older DMG from
  [releases](https://github.com/kenn-io/ghosthub-nightly/releases), which keep
  the current build and up to 29 before it.
- **Check what you downloaded.** Each release includes SHA-256 checksums and a
  [`channel.json`](https://github.com/kenn-io/ghosthub-nightly/releases/latest/download/channel.json)
  with the source commit, build number, and build time. Checksums list the DMG
  under its dated name; the `latest` DMG is the same file.

## Install

You need an Apple Silicon Mac running macOS 15 or newer.

A nightly replaces the stable app and shares its settings and saved state.
Follow the [nightly setup guide](https://github.com/kenn-io/ghosthub/blob/main/docs/release.md#enrolling-in-and-leaving-nightly).
It lists what to back up after you quit Ghosthub, then gives a script that
downloads the [latest DMG](https://github.com/kenn-io/ghosthub-nightly/releases/latest/download/Ghosthub_Nightly_latest_macos_arm64.dmg)
and checks its signature before you copy the app to **Applications**.

To leave nightly, quit Ghosthub and reinstall the
[latest stable release](https://github.com/kenn-io/ghosthub/releases/latest).
Restore your backup only if the nightly changed your settings or saved state in
a way stable can't use; the setup guide explains how.

## Report a problem

File bugs in [Ghosthub's issues](https://github.com/kenn-io/ghosthub/issues) and
include the build date and revision shown in **About**.

## License

Ghosthub is licensed under the
[Apache License 2.0](https://github.com/kenn-io/ghosthub/blob/main/LICENSE).
Third-party components keep their own licenses; see
[the notices](https://github.com/kenn-io/ghosthub/blob/main/LICENSES/THIRD-PARTY-NOTICES.md).
