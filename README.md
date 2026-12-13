<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/branding/pitools-banner-dark.svg">
    <img src="docs/branding/pitools-banner-light.svg" alt="Raspberry Pi Tools: everyday maintenance for a Raspberry Pi, one script each" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/MaymiPR/Raspberry-Pi-Tools/actions/workflows/shellcheck.yml"><img alt="ShellCheck" src="https://github.com/MaymiPR/Raspberry-Pi-Tools/actions/workflows/shellcheck.yml/badge.svg"></a>
  <img alt="Platform: Raspberry Pi OS" src="https://img.shields.io/badge/platform-Raspberry%20Pi%20OS-2a1d22">
  <img alt="Shell: bash" src="https://img.shields.io/badge/shell-bash-2a1d22">
  <img alt="Tested on: Bookworm" src="https://img.shields.io/badge/tested%20on-Bookworm-2a1d22">
  <a href="LICENSE"><img alt="License: AGPL v3" src="https://img.shields.io/badge/license-AGPL--3.0-C51A4A"></a>
  <a href="https://claude.com/claude-code"><img alt="Built with Claude Code" src="https://img.shields.io/badge/built%20with-Claude%20Code-D97757?logo=claude&logoColor=white"></a>
</p>

# Raspberry Pi Tools

Short Bash scripts for looking after a Raspberry Pi: update it, clean it, see how it is doing and manage its Docker
containers, one command each. Every tool is a single file you can read before you run it.

| Tool | What it does | Needs `sudo` |
|---|---|:---:|
| **[Pi Updater](Pi-Updater.sh)** | Updates packages (`full-upgrade`) and the bootloader EEPROM, cleans up, then offers to reboot | ✅ |
| **[Pi System Info](Pi-System-Info.sh)** | One screen: CPU temperature and usage, RAM, disk, uptime, LAN, Wi-Fi and public IP, hostname, OS | |
| **[Pi Port Scanner](Pi-Port-Scanner.sh)** | Listening ports with protocol, process and service, active connections, and a summary | ✅ |
| **[Pi Cleaner](Pi-Cleaner.sh)** | Removes unused packages, the apt cache, logs older than 7 days and old temp files, then reports the space freed | ✅ |
| **[Pi Docker Status](Pi-Docker-Status.sh)** | Running and stopped containers, and installed images | |
| **[Pi Docker Cleanup](Pi-Docker-Cleanup.sh)** | Removes stopped containers, unused images and unused volumes | |
| **[Pi Docker Restart](Pi-Docker-Restart.sh)** | Lists the containers and restarts the one you pick | |
| **[Pi Tools Installer](Pi-Tools-Installer.sh)** | Downloads every tool above into one folder and makes them executable | |

> Raspberry Pi Tools is an independent project. It is not affiliated with, endorsed by or sponsored by Raspberry Pi
> Ltd. Raspberry Pi is their name and only says which computers the tools are written for.

## How it was built

Raspberry Pi Tools is made with Claude (Anthropic's AI): the scripts and this documentation. Every script passes
[ShellCheck](https://www.shellcheck.net/), and a change to a tool runs on a Raspberry Pi before it is merged.

## Features

- **One file per tool.** Nothing to build and nothing to install beyond what Raspberry Pi OS ships.
- **Says what it is doing.** Each tool prints a banner and each step as it goes; the table above says which need
  `sudo`.
- **Install all or run one.** The installer puts every tool in one folder, or run any tool straight from GitHub.
- **Short enough to read.** No script is longer than 90 lines, so you can check one before you pipe it into `bash`.

## Quick start

On a Raspberry Pi, install every tool into `~/Documents/Pi-Tools`:

```bash
curl -fsSL https://raw.githubusercontent.com/MaymiPR/Raspberry-Pi-Tools/main/Pi-Tools-Installer.sh | bash
```

Check: run one of them.

```bash
~/Documents/Pi-Tools/Pi-System-Info.sh
```

To install somewhere else, set `INSTALL_DIR`:

```bash
curl -fsSL https://raw.githubusercontent.com/MaymiPR/Raspberry-Pi-Tools/main/Pi-Tools-Installer.sh | INSTALL_DIR="$HOME/pi-tools" bash
```

The installer always fetches the scripts from `main`, so running it again updates them.

## Usage

Run an installed tool from its folder, or any tool straight from GitHub without installing anything:

```bash
curl -fsSL https://raw.githubusercontent.com/MaymiPR/Raspberry-Pi-Tools/main/Pi-<Name>.sh | bash
```

with `<Name>` one of `Updater`, `System-Info`, `Port-Scanner`, `Cleaner`, `Docker-Status`, `Docker-Cleanup` or
`Docker-Restart`. Pi System Info, for example, prints:

```text
=============================
       PI SYSTEM INFO
=============================

CPU Temp:     48.2'C
CPU Usage:    3.1%
RAM Usage:    612Mi / 3.7Gi
Disk Usage:   9.8G / 29G (36% used)
Uptime:       up 3 days, 4 hours
LAN IP:       192.168.1.20
WLAN IP:      Not connected
Public IP:    203.0.113.42
Hostname:     raspberrypi
OS:           Debian GNU/Linux 12 (bookworm)

=============================
```

**Read before you pipe.** Piping a download into `bash` runs it with your permissions. To look first:

```bash
curl -fsSLO https://raw.githubusercontent.com/MaymiPR/Raspberry-Pi-Tools/main/Pi-Cleaner.sh
less Pi-Cleaner.sh
bash Pi-Cleaner.sh
```

What the tools remove or change:

| Tool | Removes or changes |
|---|---|
| Pi Updater | `apt full-upgrade` may install or remove packages to resolve dependencies; then offers a reboot |
| Pi Cleaner | Unused packages, the apt cache, logs older than 7 days, old temp files |
| Pi Docker Cleanup | `docker image prune -a` and `docker volume prune`: **every** image no container uses, and every unused volume with the data in it |
| Pi Docker Restart | Restarts the container you pick |

The Docker tools expect your user to be in the `docker` group; otherwise run them with `sudo`.

## Compatibility

| Raspberry Pi | OS | Notes |
|---|---|---|
| Any model | Raspberry Pi OS, or another Debian-based system | Tested on Raspberry Pi OS Bookworm |
| Raspberry Pi 4, 400, 5 and newer | the same | Only these have the bootloader EEPROM that Pi Updater updates (`rpi-eeprom-update`) |

You need `bash` and `curl` (both preinstalled on Raspberry Pi OS), `sudo` for the tools marked above, and
[Docker](https://docs.docker.com/engine/install/debian/) for the Docker tools.

## Contributing

Found a bug? Open an [issue](https://github.com/MaymiPR/Raspberry-Pi-Tools/issues/new/choose) with the tool, your Pi
model and your OS version. To change a tool or add one, read [CONTRIBUTING.md](CONTRIBUTING.md) for the style, the
check and how a new tool reaches the installer.

## Security

Several tools run with `sudo`, and the quick start pipes a download into `bash`. A way to make a tool delete, change
or run something it does not say it will, or to make the installer fetch something other than this repository's
scripts, is a security bug. Please report it privately, as described in [SECURITY.md](SECURITY.md), not in a public
issue.

## License

Raspberry Pi Tools is open source under the [GNU Affero General Public License v3](LICENSE). It ships no third-party
code.

Raspberry Pi is a trademark of Raspberry Pi Ltd and is used only to say which computers the tools are written for.
