# EVERCORE

![EVERCORE — Project Zomboid community launcher](assets/evercore-banner.svg)

[Русский](README.md) · **English**


**An independent community launcher and server management tool for Project Zomboid.**

[![Download latest release](https://img.shields.io/badge/Download-latest%20release-bb3447?style=for-the-badge)](https://github.com/ardesmvp-sys/evercore-catalog/releases/latest) [![Windows x64](https://img.shields.io/badge/Windows-x64-444444?style=for-the-badge)](https://github.com/ardesmvp-sys/evercore-catalog/releases) [![Project Zomboid](https://img.shields.io/badge/Project%20Zomboid-Build%2042-444444?style=for-the-badge)](https://projectzomboid.com/)

[Download](https://github.com/ardesmvp-sys/evercore-catalog/releases/latest) · [Technical overview](docs/ARCHITECTURE.en.md) · [Privacy and security](docs/SECURITY.en.md) · [Report an issue](https://github.com/ardesmvp-sys/evercore-catalog/issues) · [Discord](https://discord.gg/KusxkE46aY)


[FAQ](docs/FAQ.en.md) · [Changelog](CHANGELOG.en.md) · [Roadmap](ROADMAP.en.md)

## What is EVERCORE?

EVERCORE helps players connect to supported modded multiplayer servers and gives administrators a single interface for common dedicated-server tasks. Its aim is to make complex mod collections easier to prepare, without requiring players to manually copy hundreds of files.

EVERCORE is optional and unofficial. You need a legitimate copy of Project Zomboid. It does not replace Steam, game ownership, server access permissions, or the game's multiplayer authentication.

## Application interface

[View current interface screenshots](docs/SCREENSHOTS.md)

![Server management — EVERCORE 1.55.82](assets/screenshots/server.png)

## Features

### For players

- Browse participating servers and choose a server to join.
- Prepare the required mod files in an isolated local server profile.
- Reuse existing compatible files, obtain missing Workshop items through SteamCMD, and, where available and authorized, obtain required files from the server.
- Verify file integrity and display preparation progress, download speed and disk-write speed.
- Check supported Java integrations, with user consent where required.
- Launch the installed game and pass the connection request to it.
- Create diagnostic reports to help investigate failures.

### For administrators

- Configure and start or stop a locally managed dedicated server.
- Review server packages, Workshop updates and selected mod changes.
- Maintain server settings, registered mods and supported integrations.
- Manage catalog visibility and share server information with players.
- Distribute permitted server files and review diagnostic information.

## Getting started

1. Install Project Zomboid through Steam. Keep your game version compatible with the server you want to join.
2. Open the [latest release](https://github.com/ardesmvp-sys/evercore-catalog/releases/latest).
3. Download **EVERCORE.v&lt;version&gt;-x64.exe** from Assets. The separate `evercore-update.json` is used by the launcher update system; players normally do not need to download it.
4. Save the EXE to a folder you control and run it. Follow the in-app profile and setup prompts.
5. For multiplayer, select a supported server, review any required network or Java-component permissions, and follow the preparation steps. Once the launcher reports readiness, choose **Play**.
6. If a server uses Radmin VPN, you need authorized access to its network. A catalog entry does not grant network or server access.

**Requirements:** 64-bit Windows, a legitimate installed copy of Project Zomboid, internet access, sufficient free disk space for the selected mod collection, and any network requirements of the selected server. Build 42 compatibility depends on the game patch, mods and integrations. Windows is the current launcher target; Linux and macOS launchers are not advertised as supported.

The first connection can take a long time for large collections. Later connections may reuse verified local files. Steam availability, network capacity, disk performance and the server's setup all affect preparation time.

## How it works

The client obtains the server's expected mod list, checks local files and tries to prepare a matching profile. Files are verified against the expected manifest. If SteamCMD stalls or repeatedly fails, the current client can defer unavailable packages to the server's file-transfer route, provided that route is available and the files may be redistributed. Existing matching files are reused rather than downloaded again.

Launcher updates are distributed through GitHub Releases. The updater validates a signed update manifest and the expected file size and SHA-256 digest before applying an update. This is separate from Windows Authenticode signing.

For a more technical explanation, see [Architecture](docs/ARCHITECTURE.en.md). For privacy, third-party components, known limitations and responsible reporting, see [Security and privacy](docs/SECURITY.en.md).

## Optional in-game menu link

A separate Lua-only **EVERCORE — Menu Link** mod is being prepared for Build 42. It adds a small optional link in the main menu to this GitHub project page. It does not install or run the external launcher, download executables, collect data, change gameplay or require a server-side component. Downloading and running EVERCORE remains a separate, voluntary action.

The Workshop version has not yet been published. Its public availability depends on compatibility testing and the applicable Steam and Project Zomboid rules.

## Status and limitations

EVERCORE is actively developed. It is not a guarantee of successful connection to every server or compatibility with every mod. The current network integration depends on server configuration, and some tasks may require user confirmation. SteamCMD, external services and unsupported Java mods can fail independently of the launcher. Please review the release notes and report reproducible issues.

Planned directions include improved adaptive downloads, alternative connectivity options, deeper mod management, self-diagnostics and server monitoring. These are future goals, not promises of currently available features.

## Support and community

[![Discord](https://img.shields.io/badge/Discord-Support-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/KusxkE46aY)

[**Discord — EVERCORE support and the developer's server**](https://discord.gg/KusxkE46aY)

Join our Discord for help installing and using EVERCORE, questions for the developer, troubleshooting and feedback. The same community is home to Project Season, a Project Zomboid server run by the developer of EVERCORE.

Joining the community and game server is optional; access is subject to the server's rules.

Use [GitHub Issues](https://github.com/ardesmvp-sys/evercore-catalog/issues) for reproducible non-sensitive problems. Include launcher and game versions, the stage where the issue occurred, and a short description of expected and actual behavior. Do not post passwords, network invitations, account tokens, personal information or raw private logs. Review and redact diagnostics before sharing.
---

Project Zomboid belongs to The Indie Stone. Steam is a service of Valve. Radmin VPN and third-party mods retain their respective ownership and terms. EVERCORE is an independent community project. This repository hosts public catalog data, documentation and release assets; it is not the complete launcher source repository.
