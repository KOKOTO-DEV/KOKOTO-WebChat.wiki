# Replies Pins


![Private Reply validation and relay identity](assets/private-reply-flow.svg)

[PNG](assets/private-reply-flow.png) · [SVG](assets/private-reply-flow.svg)

> [!IMPORTANT]
> Reply sender/preview metadata is derived from stored server data. A client-supplied display snapshot is never the authorization source.

> KOKOTO WebChat **5.3.2** · Minecraft **1.18–26.2** · Java **17** baseline

## 14. Public Message Replies

```yaml
reply:
  game-click:
    enabled: true
    local-game-chat: true
  game-command-format: "&8[&dReply&8] &f{player}&7: &f{message}"
  game-preview:
    enabled: true
    format: "&7{sender}: {preview}"
    max-length: 120
  game-prefix:
    enabled: true
    text: "↪ [Reply] "
```

Clicking a non-URL part of a KWC-rendered Minecraft message suggests:

```text
/kchat reply <messageId>
```

Send a reply with:

```text
/kchat reply <messageId> <message>
```

Permission:

```text
kwc.reply
```

`local-game-chat: true` replaces local game chat display with an equivalent clickable component. Disable it if another chat-format plugin must own final rendering. Web-to-game and relay replies continue to work when it is disabled.

URLs keep their open-link action. Only non-URL message parts suggest the reply command.

## 18. Pinned Messages

```yaml
pinned:
  enabled: true
  max-pins: 20
  show-to-logged-out: true
  preserve-uploads: true
```

Pinned messages are stored separately from normal history and appear in a compact top bar. Referenced uploads are protected from cleanup when `preserve-uploads` is enabled. Moderator/admin pin and delete controls are shown only after the corresponding temporary admin-panel toggle is enabled.

### Group-room pins

5.3.0 adds a separate pin list per group room. Every room member can view the pinned-message panel. Only the room-local owner/admin can pin, unpin, or move entries up/down, using the same compact pinned-message presentation/order controls as public chat. A pin stores its own message snapshot so ordinary history retention or explicit source-message deletion does not erase the panel text. The pin disappears only when an owner/admin explicitly unpins it or the room itself is deleted. DM does not support message pinning.

Authorized public-chat operators always receive reorder and unpin controls in the pinned-message list; these controls do not depend on the message-action hover state. Public and group pin attribution follows the same **Display name / Real name** mode used by normal user identities. New public pins retain the pinner UUID, real account name, and display name; older `pinnedBy`-only records remain readable and fall back to their saved label when no structured identity is available.
