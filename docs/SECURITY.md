# Security and privacy / Безопасность и конфиденциальность

## Downloads

Use the [official project release page](https://github.com/ardesmvp-sys/evercore-catalog/releases/latest). Verify that the repository owner and release version are correct. Do not disable antivirus, Windows security controls or game ownership checks to run EVERCORE. Current portable builds may lack Windows Authenticode signing. The launcher's signed update manifest is a separate integrity mechanism.

## Data handling

EVERCORE uses local game/profile settings, server configuration, mod information and connection information to perform the requested operations. Participating servers and connected services have their own policies. Public catalog visibility must not be interpreted as permission to publish credentials, private invitations or player information.

The application has diagnostics and log-export features. Depending on the selected report, logs may contain game, launcher and Steam troubleshooting data, version information, local paths and technical identifiers. Some diagnostic paths apply redaction; automated redaction cannot guarantee removal of all sensitive information.

Review reports before sharing. Do not publish raw diagnostic archives in public issues. Never disclose passwords, account tokens, private keys, private network invitations, personal contact information or confidential server configuration. If reporting a sensitive security problem, first request a private reporting channel via a minimal issue without the sensitive details.

This is a user-facing security notice, not a comprehensive legally binding privacy policy. A full data-flow and retention audit is required before making claims about all data processing, retention and deletion.

## Third-party code and platform rules

- Project Zomboid, Steam, Radmin VPN and mods are separate products or projects.
- Mod authors retain their rights. Workshop availability does not automatically grant redistribution permission.
- Administrators must ensure authorization for server-file distribution and comply with applicable licenses and platform rules.
- Java integrations may execute code within the game process. Integrity checks are not a safety certification; use components from trusted authors and review their permissions.
- The optional Lua-only menu link opens a fixed public HTTPS project page only on user action. It neither downloads nor starts external programs and has no telemetry.
- The launcher does not confer game ownership or server authorization.

Official references: [Project Zomboid Modding Policy](https://projectzomboid.com/blog/modding-policy/), [Steam Subscriber Agreement](https://store.steampowered.com/subscriber_agreement/), [Steam Online Conduct](https://store.steampowered.com/online_conduct/).

## Reporting an issue

Use [Issues](https://github.com/ardesmvp-sys/evercore-catalog/issues). Include reproducible steps, versions, expected/actual behavior and redacted excerpts. For security-sensitive problems, request a private channel first. Do not include proof-of-concept details or secrets in a public issue.

## По-русски

Скачивайте EVERCORE только со страницы релизов этого проекта. Проверка подписанного манифеста обновления и SHA-256 не равнозначна сертификату подписи Windows. Не отключайте средства защиты ради запуска.

Диагностические отчёты могут содержать технические журналы, версии, пути и идентификаторы. Перед отправкой обязательно проверьте содержимое архива. Не размещайте приватные отчёты, пароли, токены, ключи и приглашения в публичных Issues.

Используйте Java-компоненты только из доверенных источников. Авторы сторонних модов сохраняют свои права. Администратор отвечает за наличие разрешений на распространение модификаций. Наличие сервера в каталоге не предоставляет доступ к его закрытой сети или игровому аккаунту.

Это информационное уведомление, а не окончательная юридическая политика конфиденциальности. Детальный аудит обработки и хранения данных ещё необходим.

[Вернуться к README](../README.md) · [Архитектура](ARCHITECTURE.md)
