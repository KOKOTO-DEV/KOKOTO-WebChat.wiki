# Group Chat


For the private Reply validation and relay-identity diagram, see [[Replies-Pins]].

> [!IMPORTANT]
> Reply sender/preview metadata is derived from stored server data. A client-supplied display snapshot is never the authorization source.

> KOKOTO WebChat **5.1.0** · Minecraft **1.18–26.2** · Java **17** baseline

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
