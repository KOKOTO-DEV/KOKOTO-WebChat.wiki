# Administration Security

> KOKOTO WebChat **5.3.2** · Minecraft **1.18–26.2** · Java **17** baseline


![Administration and HTTP security boundary](assets/admin-security-boundary.svg)

[PNG](assets/admin-security-boundary.png) · [SVG](assets/admin-security-boundary.svg)

The administration UI is only the presentation layer. HTTP boundary checks, client-IP resolution, session/role authorization, handler policy, persistence, and audit logging remain server-side enforcement points.

## 28. Administrator and Moderator Features

Depending on role and configuration, the web administration UI provides:

- Message deletion and public pin/delete action controls
- Pin management
- Guest and IP mutes
- Per-user chat and upload restrictions
- Forced removal of custom profile images
- Per-moderator delegated moderation capabilities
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

### 28.1 Per-user restrictions and moderator delegation

ADMIN accounts can apply or release account-specific **Chat banned** and **Upload banned** restrictions and can forcibly delete a user's custom profile image. Chat bans are enforced on KWC public, DM, and group send paths; upload bans cover ordinary uploads and custom profile-image uploads. ADMIN accounts themselves cannot be targeted by these account restrictions, preventing accidental administrator lockout.

Moderator authority is delegated **per moderator account** instead of being one all-or-nothing role. Web Admin exposes independent checkboxes for these moderation capabilities:

- View online/offline user administration list
- Delete public messages
- Guest/IP mute and unmute
- Manage public pinned messages
- Apply/release USER chat and upload restrictions
- Delete USER custom profile images

The existing `allow-moderator-message-delete` and `allow-moderator-guest-mute` config values remain server-wide ceilings. A per-moderator checkbox cannot re-enable a capability disabled globally. Moderator delegation never grants ADMIN-only server settings, account-role changes, session administration, or the ability to restrict/delete profile images for MODERATOR/ADMIN targets.

These server-wide restrictions are separate from **personal user blocking**. Every signed-in USER, MODERATOR, and ADMIN can block another account for their own view and can remove that block from Chat Settings; personal blocking does not delete or globally moderate the other user's content.

### 28.2 Private-Chat Metadata Super Administrators

```yaml
private-chat-super-admins:
  - "ExactMinecraftName"
  - "00000000-0000-0000-0000-000000000000"
```

The metadata view shows room/thread titles and participants, message counts, approximate storage usage, retention state, locks/exclusions, and the remaining metadata-management actions. The old cleanup-preview counter workflow is removed in 5.3.2.

`direct-message.admin-audit.enabled` is a separate, default-off DM-body audit switch. Even when enabled, DM bodies are available only to exact accounts also listed in `private-chat-super-admins`. The DM audit view is read-only: it cannot send, reply, delete messages, or change read state, and each page read is recorded as `admin.dm-audit-read` without copying message bodies into the audit log. `group-chat.admin-audit.enabled` independently controls read-only group-body auditing.

### 28.3 Audit Log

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

Web Admin separates high-level administration (**Summary / Settings / Accounts & Sessions / Moderator permissions**) from day-to-day operations (**Blocks / restrictions / Filter / Emojis**). The **Blocks / restrictions** panel combines guest/IP mutes with signed-in account chat/upload restrictions instead of exposing a second standalone User restrictions tab.

ADMIN accounts can use Web Admin **Filter** and **Settings**. Filter manages content-filter scopes, anti-evasion controls, rule CRUD, and no-send testing. Settings exposes live-safe guest/CAPTCHA, authentication/session, upload/content-filter values, 5.0.0 user-profile limits, server-wide typing-indicator policy plus the optional account-level display-control gate, and administrator Discord keyword-alert policy. Discord network/bot topology itself (credentials/normal relay wiring), server relay, HTTP, and map-adapter topology remain config-file only. Bukkit/NeoForge expose dedicated `kwc.admin.filter` and `kwc.admin.settings` permissions, while the main `kwc.admin` permission covers these operations for normal administrator use.

