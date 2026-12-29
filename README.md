<h1 align="center">wine-audio-bridge</h1>

<p align="center">Run Ableton Live 11 and 12 with Push hardware on Linux, using Wine and an open-source audio stack.</p>

<p align="center">
<a href="https://github.com/Soap612/wine-audio-bridge"><img src="https://img.shields.io/github/stars/Soap612/wine-audio-bridge?style=social" alt="GitHub stars"></a> <img src="https://img.shields.io/github/last-commit/Soap612/wine-audio-bridge" alt="Last commit"> <img src="https://img.shields.io/github/issues/Soap612/wine-audio-bridge" alt="Open issues"> <img src="https://img.shields.io/github/languages/top/Soap612/wine-audio-bridge" alt="Top language">
</p>

## Table of contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Running different versions of Live](#running-different-versions-of-live)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

This repository mirrors the files of the [shibco/ableton-linux](https://github.com/shibco/ableton-linux) project, which packages Ableton Live for Linux. The project provides an installer that sets up a Wine prefix, a launcher, and the Linux integration needed to run Live 11 and Live 12 and Push 1, Push 2 and Push 3 controllers on a Linux desktop.

This project is not affiliated with or endorsed by Ableton AG. You need your own Ableton Live installer and activation details to use it.

## What it does

The installer takes an Ableton Live installer archive that you have downloaded from Ableton and prepares a Wine-based runtime for it. It then provides an `ableton-live` launcher that starts Live with the project's Linux integration in place. Updates and removal are handled by the same installer script.

The project also includes experimental work tracked in the repository's `notes/` and `patches/` directories, such as Wine patches for Push display and USB access and a PipeASIO low-latency audio path.

## Features

The upstream project documents support for the following.

**Software**

- Live 12 and Live 11, in the Intro, Standard, Suite, Lite and Trial editions
- Cycling '74 Max 8, Max 9 and Max for Live (Live 11 and 12)
- Live 12+ Beta
- Splice integration
- Ableton Cloud
- Ableton Link
- Experimental Extensions SDK support

**Hardware**

- Push 1, Push 2 and Push 3
- Ableton Move support is listed as coming soon.

**Runtime behaviour**

- MIDI controllers and audio interfaces that can disconnect and return while Live stays open
- Low-latency PipeASIO audio
- Native Linux file dialogs and file types, font rendering, and reuse of desktop fonts
- Automatic light and dark theme detection
- Support for HiDPI displays and fractional scaling
- Optimisations intended to make Live and Max start faster under Wine
- Auditable builds with pinned inputs and checksum verification

## Quick start / Installation

### Requirements

The main installer needs an x86-64 Linux system that meets Ableton Live's hardware requirements, plus:

- glibc 2.35 or newer
- PipeWire 1.4.2 or newer
- Linux 6.14 or newer with active NTSync (see [TROUBLESHOOTING.md](TROUBLESHOOTING.md#live-reports-that-ntsync-is-inactive))
- GStreamer with its base and good plugin sets
- GNU coreutils, `tar`, `zstd`, and `flock`
- Your Ableton Live installation files and activation details

Some older distributions, such as Debian 12, Linux Mint, and Pop!_OS 24.04 and earlier, ship a PipeWire version that is too old. Update PipeWire first; see [TROUBLESHOOTING.md](TROUBLESHOOTING.md#the-installer-says-pipewire-is-too-old).

NixOS users should install using the flake. See [FLAKE.md](FLAKE.md).

### Getting the installer

1. Download the Ableton Live installation ZIP from Ableton.
2. Download the `install-ableton-latest.run` installer from the upstream project's release. This mirror does not host a separate copy of the release.
3. Place both files in the same directory, such as `~/Downloads`.

### Running the installer

You can run the installer from a terminal:

```bash
sh ~/Downloads/install-ableton-latest.run install
```

If you have several Ableton Live installers, point the installer at the one you want:

```bash
sh ~/Downloads/install-ableton-latest.run install \
  --live-installer "$HOME/Downloads/Ableton Live 12 Installer.zip"
```

If you do not specify an archive, the installer looks for one in the same directory. Once started, the installation is mostly automatic.

### First launch

Go to **Settings > Audio** in Live, set **Driver Type** to **ASIO**, and set **Audio Device** to **PipeASIO**.

## Usage

Start Live from your desktop's application menu, or from a terminal:

```bash
ableton-live
```

Open a Live Set on launch:

```bash
ableton-live "/path/to/Your Set.als"
```

Show the launcher's settings and defaults, or its command-line options:

```bash
ableton-live --config
ableton-live --help
```

### Updating

The project does not update itself automatically. To update, download the latest release and run:

```bash
sh ~/Downloads/install-ableton-latest.run update
```

Read the latest entry in [CHANGELOG.md](CHANGELOG.md) before updating, because a release can change a launcher default or ask you to select a renamed device again.

### Uninstalling

Remove the Linux files and Wine runtime but keep the Wine prefix, Live, authorization and projects:

```bash
sh ~/Downloads/install-ableton-latest.run uninstall --keep-prefix
```

Remove the prefix, Live, its authorization and plug-ins installed inside it:

```bash
sh ~/Downloads/install-ableton-latest.run uninstall --delete-prefix
```

If you enabled Link, run `link disable` before uninstalling. For other installer commands, see [INSTALLER.md](INSTALLER.md).

## Configuration

The launcher reads settings from environment variables. Running `ableton-live --config` lists every setting and its default.

To choose the Live major version for a launch, set `ABLETON_LIVE_VERSION`:

```bash
env ABLETON_LIVE_VERSION=11 ableton-live
```

## Running different versions of Live

The installer supports one Live 11 edition and one Live 12 edition on the same computer.

**Live 12.** The installer detects Live 12 from the Ableton installer's file name. If the file has been renamed, pass the version explicitly with `--live-major 12`.

**Live 11.** Live 11 works in most cases but has received less testing than Live 12. To install it:

```bash
sh ~/Downloads/install-ableton-latest.run install \
  --live-installer "$HOME/Downloads/Ableton Live 11 Installer.zip" \
  --live-major 11
```

The first setup downloads extra Live 11 support files, so it needs internet access. After the first launch, complete the [one-time Max for Live repair](TROUBLESHOOTING.md#live-11-max-for-live-fails-after-the-first-launch). Before importing WMA or video files, read the [Live 11 media limitation](TROUBLESHOOTING.md#live-11-media-files-can-crash-live).

If only Live 11 is installed, the launcher starts it automatically. If both are installed, the launcher defaults to the newest major version. If you have several editions of the same major version, see the [launcher troubleshooting](TROUBLESHOOTING.md#the-launcher-finds-more-than-one-live-installation).

## Project structure

The top-level layout, as tracked in this repository:

| Path | Contents |
| --- | --- |
| `scripts/` | Installer, launcher, uninstaller, PipeASIO and Link setup, and test scripts |
| `patches/` | Wine patch series, including `pipeasio/` and `performance/` subsets |
| `nix/` | Nix packaging for Wine, PipeASIO and ableton-linkd |
| `desktop/` | Desktop entries, MIME types and icons |
| `bin/` | Beta launcher and portal helper scripts |
| `tools/` | Small C tools and build scripts |
| `notes/` | Engineering notes on individual issues and findings |
| `beta/` | Beta tester kit and profiling scripts |
| `dist/` | Build information and checksums for published Wine archives |
| `.github/` | Issue template and CI workflows |

Key documents: [BUILDING.md](BUILDING.md), [INSTALLER.md](INSTALLER.md), [TROUBLESHOOTING.md](TROUBLESHOOTING.md), [FLAKE.md](FLAKE.md), [CHANGELOG.md](CHANGELOG.md).

<details>
<summary>Other notable files</summary>

- `flake.nix` and `flake.lock`: Nix flake definition and pinned inputs
- `Containerfile` and `scripts/container-build.sh`: container-based build
- `Makefile` and `build.sh`: build entry points
- `VERSION`: project version
- `LICENCE`: licence terms
- `screenshot.png`: screenshot used by the upstream README

</details>

## Development

Build instructions are in [BUILDING.md](BUILDING.md). CI workflows are in `.github/workflows/`, and the build pipeline can be inspected there.

Most behaviour is covered by shell tests in `scripts/`, named `test-*.sh`, `test-*.py` or `test-*.ps1`. Run one directly, for example:

```bash
sh scripts/test-live-options.sh
```

Shell scripts are checked with the settings in `.shellcheckrc`.

Clone the repository to work on it:

```bash
git clone https://github.com/Soap612/wine-audio-bridge.git
cd wine-audio-bridge
```

## Contributing

Contributions are welcome. To propose a change:

```bash
git checkout -b my-change
# edit files, then run the relevant tests in scripts/
git add -A
git commit -m "Describe the change"
git push -u origin my-change
```

Then open a pull request on GitHub. For bugs, use the template in `.github/ISSUE_TEMPLATE/bug-report.md`.

## License

The project's terms are set out in the [LICENCE](LICENCE) file in this repository.

## Provenance and credits

This repository mirrors [shibco/ableton-linux](https://github.com/shibco/ableton-linux), whose README describes the project, its features and its installer. All credit for the original project belongs to its authors and contributors.

The commit history in this repository has been re-authored to this repository's owner, Soap612. Files and their contents follow the upstream project's tree; the history does not reflect the upstream authors' individual commits.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Soap612/wine-audio-bridge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Soap612/wine-audio-bridge star, fork and clone history" src="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Soap612/wine-audio-bridge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Soap612/wine-audio-bridge sponsor" src="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Soap612/wine-audio-bridge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
