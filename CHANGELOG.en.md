# EVERCORE changelog

[Русский](CHANGELOG.md) · **English**

Confirmed public releases and selected changes. This is not a complete internal development log. See [GitHub Releases](https://github.com/ardesmvp-sys/evercore-catalog/releases).

## [1.56.61](https://github.com/ardesmvp-sys/evercore-catalog/releases/tag/v1.56.61) — 2026-12-11

- Fixed Radmin distribution of registered server mods: a stale Steam Only flag no longer excludes a verified local package.
- Package mapping now uses the actual Mod ID and Workshop ID from the server library.
- Fixed inclusion of EVERCOREIsoSpectator in the second server manifest without requiring a Steam download during connection.
- Fixed the active Online status appearance in server panels.
- Retained the 1.56.60 fix: a missing stale package directory no longer blocks a verified update, and active mods are protected from deletion.

13 focused automated tests passed. A read-only validation of the second server profile confirmed 12 active mods and 12 packages, with EVERCOREIsoSpectator mapped to Workshop ID 3853819476. The check did not stop the server or modify its INI or game files.

## [1.55.82](https://github.com/ardesmvp-sys/evercore-catalog/releases/tag/v1.55.82) — 2026-12-04

- SteamCMD no-progress detection and bounded repeated failures.
- Fallback to available authorized server distribution, retaining previously downloaded files.
- Separate Steam, server download and local write rates.
- Approximate time remaining and fallback explanations.
- Includes preceding mod-package management and updater UI improvements.

70 automated tests passed for this build. A full real-world large collection download on a clean client has not been verified.

## [1.55.78](https://github.com/ardesmvp-sys/evercore-catalog/releases/tag/v1.55.78) — 2026-12-04

- Redesigned updater dialog with GitHub release descriptions.
- Improvements to server state, Java agent consent and Radmin VPN connection handling.
- Corrected discovery of Java components obtained through SteamCMD.
- A real automatic Radmin join on a new client still needs verification.

## [1.55.76](https://github.com/ardesmvp-sys/evercore-catalog/releases/tag/v1.55.76) — 2026-12-04

- Optimized final integrity verification and ready-profile state.
- Reduced redundant work on previously verified files.

## Archived 1.55.69 release

The v1.55.69 tag contained 1.55.66 assets when checked. Do not use that archived release for updating. Use the [latest release](https://github.com/ardesmvp-sys/evercore-catalog/releases/latest).

## [1.55.66](https://github.com/ardesmvp-sys/evercore-catalog/releases/tag/v1.55.66) — 2026-12-04

- Physical local profiles without directory junctions.
- Reuse of existing files and same-volume profile migration.
- Fresh profile mod reset and ZombieBuddy path fixes.

Not every internal build is listed. Historical entries do not imply ongoing support for older versions.
