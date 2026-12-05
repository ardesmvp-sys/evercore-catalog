# EVERCORE — technical overview / Архитектура

This document describes the public-facing design, not confidential infrastructure or the complete implementation.

## Components

| Component | Purpose |
| --- | --- |
| Windows desktop client | Electron-based interface with a Node.js service layer. |
| Server management | Controls locally managed dedicated-server lifecycle, configuration and registered mod packages. |
| Catalog | Publishes server discovery information. Visibility does not grant authorization. |
| Profile manager | Prepares isolated local game data and mod profiles for supported servers. |
| Synchronization | Compares expected files, reuses local candidates, attempts SteamCMD downloads, and requests authorized missing files from the server. |
| Java integration checks | Checks required supported components and requests consent as appropriate. Java mods are third-party software and have their own risks and compatibility constraints. |
| Updater | Retrieves release metadata and validates an Ed25519-signed manifest, SHA-256 digest and expected file length before applying a launcher update. |
| Diagnostics | Provides troubleshooting information and user-controlled diagnostic reporting. |

## Connection flow

1. Select a server and establish any required authorized network access.
2. Check game compatibility and required Java integrations.
3. Retrieve and verify the server's expected mod manifest.
4. Find existing files and try to obtain missing Workshop packages.
5. On stalled or repeatedly failing SteamCMD operations, defer unavailable packages to the available server file-transfer route.
6. Verify matching files and copy or reuse them in the isolated local profile; obtain only required missing or differing files where supported.
7. Save preparation state and launch the installed game through the supported launch mechanism. The game performs its own multiplayer connection and authentication.

A signed manifest checks provenance against the applicable trusted identity and verifies content consistency. It does not certify third-party mods as harmless or guarantee that a publisher has redistribution rights.

SteamCMD progress is based on available Steam logging; remaining time is an estimate, not a guarantee. A fallback route can be slower than Steam, especially with limited server upload bandwidth. The client does not guarantee all stages can be completed without user action.

## Update model

Release assets include the Windows x64 executable and an update manifest. The signature authenticates the manifest against the public key embedded in the updater; the digest and length bind the expected executable. This does not constitute a Windows Authenticode certificate, a complete source audit, or an endorsement by Valve or The Indie Stone.

## Operational boundaries

- Administrative actions are distinct from public catalog visibility and player access.
- Mod changes and integration changes may require an offline server.
- Steam and game authentication remain separate from the EVERCORE profile.
- Network access is governed by the server's configuration; Radmin VPN remains an external dependency for servers that use it.
- Third-party content may be redistributed only with applicable permission and in compliance with platform terms.
- Current compatibility is version-dependent; tests are not exhaustive across hardware, Windows versions and mod combinations.

## Кратко по-русски

EVERCORE — настольное приложение для Windows x64 на Electron/Node.js. Управление сервером отделено от игрового профиля клиента. Каталог публикует сведения для обнаружения серверов, но не предоставляет доступ к закрытым сетям или учётным записям.

При подключении лаунчер получает ожидаемый манифест, проверяет локальные файлы, пытается получить недостающие пакеты через SteamCMD, а при повторных ошибках использует доступную разрешённую раздачу сервера. Подходящие файлы повторно используются, а не скачиваются заново. Проверка целостности и подготовка локального профиля выполняются перед запуском установленной игры.

Обновление лаунчера проверяется по подписи манифеста Ed25519, размеру и SHA-256. Это не сертификат Authenticode для EXE. Полная совместимость всех модов и всех сетевых конфигураций не гарантируется.

[Back to README](../README.md) · [Security and privacy](SECURITY.md)
