# Group Chat


For the private Reply validation and relay-identity diagram, see [[Replies-Pins]].

> [!IMPORTANT]
> Reply sender/preview metadata is derived from stored server data. A client-supplied display snapshot is never the authorization source.

> KOKOTO WebChat **5.2.0** · Minecraft **1.18–26.2** · Java **17** baseline

## 16. Group Chat

```yaml
group-chat:
  enabled: true
  allow-web-send: true
  allow-public-rooms: true
  allow-room-passwords: true
  retention-days: 30
  max-messages-per-room: 1000
  max-message-length: 500
  max-rooms-per-user: 20
  max-members-per-room: 50
  max-room-name-length: 32
  invite-expire-hours: 72
  sqlite-file: "group-messages.db"
```

Web features include public/private room creation, optional room passwords stored as PBKDF2 hashes, invites, accept/reject, leave, hide/restore, room settings, unread tracking, per-user message hiding, member kick/block/unblock, and ownership transfer.

Each room has a **Show member join/leave notices** setting. When enabled, real membership changes are stored as `member_join` / `member_leave` events and appear in Web/history and game notices. Join/invite acceptance creates an entry event; leave/kick/ban creates an exit event. Closing the group-chat modal, switching rooms, or hiding a room does not change membership and therefore creates no event. Membership events are informational and cannot be selected as Reply targets.

Every group message shows its recipient read state. The number is the count of current room members who were already members when the message was sent and have not yet read it; the message sender is not a recipient. When the unread-recipient count reaches zero, the number changes to `✓`. Normal successful delivery itself is not labeled.

Game commands:

```text
/kchat group
/kchat group list
/kchat group rooms
/kchat group <room|id> <message>
/kchat group send <room|id> <message>
/kchat group read <room|id> [pageSize]
/kchat group next
/kchat group prev
```

Alias:

```text
/kchat gc ...
```

Permission:

```text
kwc.group
```
### 16.1 Reply metadata

Web group messages also store reply metadata. Reply selection is accepted only when the referenced message belongs to the same room and the sender is a current member; the server derives the canonical sender/preview from the stored target instead of trusting client-supplied display data. The reply reference is rendered in the group conversation and can jump to the original when it is present in local history. Metadata persists in the SQLite group store across restart.


## Typing indicator

Typing state is ephemeral and event-driven. The server administrator controls Open chat, DM, and Group chat independently in Web Admin **Settings** or `chat.typing-indicator.*`; defaults are Open chat OFF, DM ON, and Group chat ON. `chat.typing-indicator.user-display-control` defaults OFF. When enabled by the administrator, signed-in users get one account-stored **Typing indicators** preference; turning it off hides incoming typing indicators on that viewer’s screen only and does not suppress that user’s own typing transmission. The first input activity starts a five-second indicator window; additional keystrokes inside that window do not create more network traffic. No polling or persistent typing record is used. The sender never sees their own typing state. The rounded high-opacity indicator floats above the composer, follows the normal display-name/original-name toggle, strips formatting tags from shown names, and scales to about 80% of the user chat font without going below the base UI font. Group chat shows names only while they fit on one line and falls back to a localized participant count for multiple long names. Public and remote-DM typing use Relay Protocol 2.1 when applicable.


## Saved conversations

When `chat.conversation-archive.enabled: true` (default), use the conversation **Settings** menu to start saving a range or open **Saved conversations**. When the server disables it, those controls are not rendered and the archive API is unavailable. Select the first and last message; KWC validates the range against the server-side conversation store before creating the private snapshot. Administrator lock/deletion policy takes precedence. Attachments are not duplicated; printable/PDF output uses an original image only while it remains available, keeps other attachments as links, and marks missing originals unavailable.
