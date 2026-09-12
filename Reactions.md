# Public Message Reactions

> KOKOTO WebChat **5.3.1** · Relay Protocol **2.1** reaction-authority extension


## Visual overview

![Reaction authority routing](assets/reaction-authority-routing.svg)

[PNG](assets/reaction-authority-routing.png) · [SVG](assets/reaction-authority-routing.svg)

![Reaction pending/outbox lifecycle](assets/reaction-outbox-lifecycle.svg)

[PNG](assets/reaction-outbox-lifecycle.png) · [SVG](assets/reaction-outbox-lifecycle.svg)

![Reaction author-notification routing](assets/reaction-notification-routing.svg)

[PNG](assets/reaction-notification-routing.png) · [SVG](assets/reaction-notification-routing.svg)

The static figures are quick summaries; the sequence/state diagrams below show the same rules in protocol order.

Reactions on public, DM, and normal group-chat messages are persistent message state, not a second chat message. Group membership events are excluded. Public relayed messages use origin authority; cross-server DM reaction mutations are targeted only to the other participant server. The server that originally created a public message is the **reaction authority** for that message. Mirrors may request a change, but only the origin server validates and commits it.

## Local message

```mermaid
sequenceDiagram
    participant U as Signed-in user
    participant W as KWC Web/API
    participant O as Message-origin server
    participant S as Reaction store
    participant A as Original author
    U->>W: Add or remove reaction
    W->>O: POST /reactions
    O->>O: Check feature, catalog, actor and message
    O->>S: Apply authoritative state
    S-->>O: changed / unchanged
    O-->>U: Reaction SSE update
    alt changed addition and actor is not author
        O-->>A: Private game notice
        O-->>A: Web notification inbox / Web Push
    end
```

A local change is committed immediately because the current server owns the message. Removal and self-reaction do not create author notifications.

## Direct cross-server reaction

If Server 1 has a direct configured route to the message's origin Server 3, there is no need to fan the mutation through unrelated peers.

```mermaid
sequenceDiagram
    participant U as User on Server 1
    participant S1 as Server 1 mirror
    participant S3 as Server 3 origin / authority
    participant A as Original author
    U->>S1: React to Server 3 message
    S1->>S3: reaction-request(eventId, relayId, desired state)
    S3->>S3: Validate and persist
    S3-->>S1: committed response
    S3-->>S1: authoritative reaction event
    S3-->>A: Author-only notice if eligible
    Note over S1,S3: Server 1 does not pre-commit the count
```

## Multi-hop reaction authority

For a topology such as `1 → 2 → 3`, Server 2 forwards the request. It does not become the owner and does not generate the author's notification.

```mermaid
sequenceDiagram
    participant S1 as Server 1
    participant S2 as Server 2 forwarder
    participant S3 as Server 3 origin
    S1->>S2: reaction-request target=3
    S2->>S3: forward same eventId
    S3->>S3: Validate message + settings + state
    S3->>S3: Persist authoritative reaction
    S3-->>S2: committed reaction event
    S2-->>S1: forward committed event
    S3-->>S2: request committed
    S2-->>S1: request committed
    Note over S1,S3: Multi-hop forwarding follows the normal Relay v2 HTTPS forwarding policy
```

The stable event ID is reused for retries and the resulting commit. This makes delivery idempotent and prevents a lost HTTP response from creating duplicate state or duplicate author notifications.

## Origin server unavailable

A mirror never turns an unreachable remote request into a fake confirmed reaction. The desired state is kept in a bounded outbox and retried.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Pending: origin route unavailable
    Pending --> Pending: retryable transport/route failure
    Pending --> Pending: same actor/message/reaction changes desired state
    Pending --> Committed: origin accepts and commits
    Pending --> Failed: origin permanently rejects
    Pending --> Expired: five-minute request lifetime ends
    Committed --> [*]
    Failed --> [*]
    Expired --> [*]
```

Turning the local reaction feature off also discards queued local mutation requests so they are not replayed after an administrator has disabled the feature.

The outbox key is effectively **target server + message relay ID + actor UUID + reaction value**. A newer desired state replaces the older one for that key, so an offline add followed by an offline remove does not later produce a stale add notification.

## Author notification decision

```mermaid
flowchart TD
    C[Origin commits reaction mutation] --> D{State actually changed?}
    D -- No --> X[No notification]
    D -- Yes --> E{Addition?}
    E -- No / removal --> X
    E -- Yes --> F{Message has player author?}
    F -- No / system or guest-like source --> X
    F -- Yes --> G{Actor is author?}
    G -- Yes --> X
    G -- No --> H[Send author-only notifications]
    H --> I[Private Minecraft notice]
    H --> J[Web notification inbox]
    H --> K[Web Push when configured]
```

System announcements may carry reactions, but they have no player author, so no administrator or substitute recipient is notified.

## Browser state and layout

When no reaction exists and the signed-in user may react, KWC uses a **10 px** empty-reaction spacer in addition to the normal **8 px** message margin. The `+` control is **32 × 16 px**; it begins 1 px below the current message and leaves 1 px before the next message, so it does not cover either text line while still avoiding a full 22 px reaction row. If reactions are disabled, or no add control can be rendered, the empty reaction container is omitted and the original 8 px spacing remains unchanged. Once one or more reactions exist, KWC switches to the normal in-flow reaction row.

The picker keeps the screen position where it opened when categories/search rerender its contents. Outside-click dismissal remains attached to the picker container rather than to the replaced category/grid children. Unicode catalog entries remain stored as emoji characters. Search combines the literal character, server-generated Unicode names, and administrator-managed aliases. The alias editor uses one `emoji = search words` entry per line and persists the runtime list to `reaction-search-aliases.txt`; packaged defaults seed the initial list. New Unicode icons can therefore receive localized search words without changing frontend JavaScript. Search aliases are picker-search-only and do not create or replace chat `:token:` syntax. Custom emoji are searched by ID/name/pack as before.

## Administration

Reaction configuration is under **Admin → Emojis → Reaction icons**. There is no administrator button in the picker and no standalone top-level Reactions tab.

Administrators can:

- enable or disable the reaction feature as a whole;
- independently allow or disallow KWC custom emoji in reactions;
- enable/disable and reorder the Unicode reaction catalog/categories;
- edit per-emoji search aliases (`emoji = search words`) without changing frontend code.

The two reaction behavior toggles use the same rounded themed Admin setting rows as the rest of Web Admin, with each checkbox inside its row. Disabling the feature preserves stored reaction data and existing reaction chips in read-only form; additions and removals are both blocked until the feature is enabled again.

## Related pages

- [Public Chat](Public-Chat)
- [Server Relay](Server-Relay)
- [Notifications / Web Push](Notifications-Web-Push)
- [Architecture 5.3.0](Architecture-5.3.0)
