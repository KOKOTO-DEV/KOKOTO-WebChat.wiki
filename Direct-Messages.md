# Direct Messages


For the private Reply validation and relay-identity diagram, see [[Replies-Pins]].

> [!IMPORTANT]
> Reply sender/preview metadata is derived from stored server data. A client-supplied display snapshot is never the authorization source.

> KOKOTO WebChat **5.3.2** · Minecraft **1.18–26.2** · Java **17** baseline


![Private conversation message, read, typing, relay and archive flow](assets/private-conversation-flow.svg)

[PNG](assets/private-conversation-flow.png) · [SVG](assets/private-conversation-flow.svg)

This summary separates persisted private messages/replies from ephemeral typing state and shows where cross-server DM relay, read acknowledgement, and personal archive snapshots attach to the same conversation service.

## 15. Direct Messages

DM is disabled by default.

```yaml
direct-message:
  enabled: true
  storage: "auto"
  retention-days: 0
  max-messages-per-thread: 0
  max-message-length: 500
  allow-web-send: true
  allow-game-send: true
  capture-game-whispers: true
  notify-on-login: true
  notify-on-message: true
  web-unread-badge: true
  confirm-delete: true
```

Recipients must be known by UUID. In addition to local join and linked-account records, a relayed game or linked-web message with `playerUuid` registers the sender's display name and real Minecraft name in the new-conversation recipient search. This allows a remote-server sender seen in public chat to be found through the normal DM search and sent through the existing DM path. The latest identity is retained in `known-display-names.yml` and remains searchable after restart. Guest and Discord messages without a player UUID are not registered. With `storage: auto`, DM uses JSONL only when public chat storage is JSONL; otherwise it uses SQLite. You may explicitly select `sqlite` or `jsonl`.

Game commands:

```text
/kchat dm
/kchat dm list [pageSize]
/kchat dm unread [pageSize]
/kchat dm list next
/kchat dm list prev
/kchat dm <player> <message>
/kchat dm read <player> [pageSize]
/kchat dm next
/kchat dm prev
/kchat dm delete <messageId>
```

Permission:

```text
kwc.dm
```

### 15.0.1 Web mention autocomplete

The DM Web composer uses the shared `@` autocomplete UI, but the server limits candidates to the current DM peer rather than exposing the general known-player directory. Keyboard, mouse, touch, and IME behavior matches public chat. The selected mention prefers the peer's real Minecraft name when available.

### 15.1 Capture Minecraft Whispers

When `capture-game-whispers: true`, the following commands are copied into the same KWC DM thread:

```text
/w /msg /tell /whisper /m /pm /message /t
```

KOKOTO WebChat does not replace a normal same-server Minecraft whisper. It records a copy for both sender and recipient. For a remote target, use `name@server-id`; the same aliases are rewritten to `/kchat dm name@server-id <message>` and sent through the signed cross-server DM relay. An unqualified `/kchat dm <name>` resolves only to a player on the current server. `/r` and `/reply` are not intercepted because they contain no target and remain owned by the server's existing whisper plugin.

### 15.2 Delivery and read status

Normal successful delivery is not labeled. `Sending` appears only while a local send request is pending, and `Failed · Retry` appears only when delivery cannot be confirmed. These compact states are displayed beside the message timestamp. Read status is shown beside the timestamp for every DM message: `Unread` means the single recipient has not read the message yet, and `✓` means the recipient has read it. Group chat remains count-based. For cross-server DMs, the recipient server returns the read acknowledgement through the authenticated relay so the same status is reflected on the message origin. The latest acknowledgement is idempotent and is re-sent when the conversation is viewed, allowing a transient relay or HTTP failure to repair on a later view.
### 15.3 Reply metadata

Web DM messages support a real reply relationship, not only command routing. Selecting Reply records the target message, the server verifies that it belongs to the same DM thread, stores a canonical sender/preview snapshot, renders the reference in the conversation, and lets the browser jump to the original message when that local original is available. Reply metadata survives restart. For cross-server DMs, KWC transports a stable relay message ID rather than a server-local database ID; the receiving server resolves that stable ID to its own local message row. If retention later removes the original, the stored sender/preview snapshot can still be displayed.


### 15.4 Stored-history search and message deletion

The DM search control searches the full retained thread, not only the currently rendered page, and can jump to an older matching message. Search itself does not mark messages read.

There is no DM message-level **hide for me** operation in 5.3.0. A user can delete only a message they sent; messages from the other participant have no delete control and the server rejects direct delete requests from non-owners. Deletion removes the message from both participants and scrubs surviving Reply snapshots that referenced it. For a cross-server DM, the target server must acknowledge the sender-authoritative Relay Protocol 2.2 `delete` request before the origin copy is removed. Both participating peers need the 5.3.0 delete extension; mixed-version peers fail safely and keep the origin message visible.

In **Standalone desktop mode** on a sufficiently large viewport, the DM list can remain open while multiple DM conversations use independent movable/resizable child windows beside public chat or group conversations. Embedded map-adapter presentation keeps the single-pane private-chat flow. Narrow layouts continue to use the full available window. Reply and reaction controls use the common hover presentation, while the permission-aware delete action is the circular button at the far right.

### 15.5 Presence

Compact DM lists use one representative presence state with **Game > Web > Offline** priority. Opening the user profile shows Game and Web separately. If the target account chooses Offline, other viewers receive Offline with the underlying Game/Web flags masked server-side; the account owner can still see their own actual states.

## Typing indicator

Typing state is ephemeral and event-driven. The server administrator controls Open chat, DM, and Group chat independently in Web Admin **Settings** or `chat.typing-indicator.*`; defaults are Open chat OFF, DM ON, and Group chat ON. `chat.typing-indicator.user-display-control` defaults OFF. When enabled by the administrator, signed-in users get one account-stored **Typing indicators** preference; turning it off hides incoming typing indicators on that viewer’s screen only and does not suppress that user’s own typing transmission. The first input activity starts a five-second indicator window; additional keystrokes inside that window do not create more network traffic. No polling or persistent typing record is used. The sender never sees their own typing state. The rounded high-opacity indicator floats above the composer, follows the normal display-name/original-name toggle, strips formatting tags from shown names, and scales to about 80% of the user chat font without going below the base UI font. Group chat shows names only while they fit on one line and falls back to a localized participant count for multiple long names. Public and remote-DM typing use Relay Protocol 2.2 when applicable.


## Saved conversations

When `chat.conversation-archive.enabled: true` (default), use the conversation **Settings** menu to start saving a range or open **Saved conversations**. When the server disables it, those controls are not rendered and the archive API is unavailable. Select the first and last message; KWC validates the range against the server-side conversation store before creating the private snapshot. Administrator lock/deletion policy takes precedence. Attachments are not duplicated; printable/PDF output uses an original image only while it remains available, keeps other attachments as links, and marks missing originals unavailable. Server owners can bound storage with `max-archives-per-user`, `max-messages-per-archive`, and `max-messages-per-user` under `chat.conversation-archive`; saved snapshots do not otherwise expire through normal chat retention.
