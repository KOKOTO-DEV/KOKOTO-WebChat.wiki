# Administration Security

> KOKOTO WebChat **5.2.0** · Minecraft **1.18–26.2** · Java **17** baseline


![Administration and HTTP security boundary](assets/admin-security-boundary.svg)

[PNG](assets/admin-security-boundary.png) · [SVG](assets/admin-security-boundary.svg)

The administration UI is only the presentation layer. HTTP boundary checks, client-IP resolution, session/role authorization, handler policy, persistence, and audit logging remain server-side enforcement points.

## 28. Administrator and Moderator Features

Depending on role and configuration, the web administration UI provides:

- Message hide/delete controls
- Pin management
- Guest and IP mutes
- Session review and revoke
- Custom emoji folder/file management
- Upload and storage usage information
- Private-chat metadata administration
- Server console command panel

```yaml
moderation:
  enabled: true
  allow-web-admin-panel: true
  allow-moderator-message-delete: true
  allow-moderator-guest-mute: true
  default-mute-minutes: 60
```

These five `moderation.*` policy keys are **config.yml-only**. They are intentionally not exposed as editable settings in Web Admin; change them in `config.yml` and reload KWC. They govern whether the web moderation surface is available and what moderators may do.

### 28.1 Private-Chat Metadata Super Administrators

```yaml
private-chat-super-admins:
  - "ExactMinecraftName"
  - "00000000-0000-0000-0000-000000000000"
```

The metadata view shows room/thread titles and participants, message counts, approximate storage usage, retention state, cleanup previews, locks/exclusions, and metadata-management actions.

`direct-message.admin-audit.enabled` is a separate, default-off DM-body audit switch. Even when enabled, DM bodies are available only to exact accounts also listed in `private-chat-super-admins`. The DM audit view is read-only: it cannot send, reply, hide messages, or change read state, and each page read is recorded as `admin.dm-audit-read` without copying message bodies into the audit log. `group-chat.admin-audit.enabled` independently controls read-only group-body auditing.

### 28.2 Audit Log

```yaml
audit:
  enabled: true
  directory: "audit"
```

Administrative actions are appended to dated files under `plugins/KOKOTO-WebChat/audit` by default. Audit records are not displayed in the web UI.

## Operations security

This document summarizes settings to review for public deployments or HTTPS reverse-proxy setups.

## Recommended public deployment

For public servers, keep the KOKOTO WebChat HTTP server behind Caddy/Nginx instead of exposing it directly.

```yaml
http:
  host: "127.0.0.1"
  port: 8899
  path-prefix: "/api"
  cors-origin: "https://map.example.com"
  trusted-proxies:
    - "127.0.0.1"
    - "::1"
  log-client-ip-resolution: false
```

For direct HTTP use, keep `trusted-proxies: []`. In that mode, client-supplied `X-Forwarded-For` is ignored and the direct socket IP is used.

## Checking client IP resolution logs

When `http.log-client-ip-resolution: true` is enabled, the plugin writes lines like this to the server console and Minecraft server log:

```text
[KOKOTO WebChat] Client IP resolved: socket=127.0.0.1, trustedProxy=true, xForwardedFor=203.0.113.10, result=203.0.113.10, path=/api/config
```

Where to check:

```text
Server console
logs/latest.log
```

On Linux:

```bash
grep "Client IP resolved" logs/latest.log
```

For live checking:

```bash
tail -f logs/latest.log | grep "Client IP resolved"
```

Turn `log-client-ip-resolution` back to `false` after checking. Requests such as `/stream`, `/config`, and `/history` may produce many log lines.

## Expected trusted-proxies behavior

When Caddy/Nginx runs on the same host:

```text
socket=127.0.0.1
trustedProxy=true
xForwardedFor=<real user IP>
result=<real user IP>
```

When `trusted-proxies` is empty or the proxy IP is not listed:

```text
trustedProxy=false
result=<socket IP>
```

Rate limits, login failure limits, mute/ban, and admin IP restrictions use the result value.

## Command feature

The web command feature is powerful. For public deployments, prefer:

```yaml
commands:
  enabled: true
  allow-all: false
  min-role: ADMIN
  require-confirm: true
```

`allow-all: true` is not recommended outside private networks or personal servers because a compromised web admin account may lead to console command execution.

## SSE connection limits

`/stream` is a long-lived SSE connection kept open by browsers.

```yaml
security:
  max-sse-connections-per-ip: 10
  max-sse-connections-total: 500
```

Set either value to `0` to disable that limit. Limited clients receive `too_many_stream_connections`.

## Known stability trade-offs

The following areas are intentionally left unchanged for stability:

```text
- token query/header/body transport
- request body cache/limit
- pin / unpin / delete flow
- command execution flow
```

Previous experiments in these areas caused pinned-state issues or repeated first-message behavior, so avoid mixing them with small security patches unless doing a larger refactor.

## Filter and live Settings panels

ADMIN accounts can use Web Admin **Filter** and **Settings**. Filter manages content-filter scopes, anti-evasion controls, rule CRUD, and no-send testing. Settings exposes live-safe guest/CAPTCHA, authentication/session, upload/content-filter values, 5.0.0 user-profile limits, server-wide typing-indicator policy plus the optional account-level display-control gate, and administrator Discord keyword-alert policy. Discord network/bot topology itself (credentials/normal relay wiring), server relay, HTTP, and map-adapter topology remain config-file only. Bukkit/NeoForge expose dedicated `kwc.admin.filter` and `kwc.admin.settings` permissions, while the main `kwc.admin` permission covers these operations for normal administrator use.

