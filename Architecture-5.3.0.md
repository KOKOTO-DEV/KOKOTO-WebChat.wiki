# Architecture 5.3.0

> [!NOTE]
> This page describes the current KWC 5.3.0 architecture. Historical 5.2.0 architecture notes remain available separately for migration/reference.

<details open>
<summary>Live Mermaid architecture diagram</summary>

```mermaid
flowchart LR
    Browser[Web browser] -->|HTTPS| Proxy[Optional Caddy / NGINX]
    Proxy --> Core[kwc-core / CoreHttpServer]
    Game[Minecraft server] --> Platform[Platform host / loader adapter] --> Core
    Discord[DiscordSRV] --> Core
    Core --> Services[Public / DM / group / reply / pins / presence / notifications]
    Services <--> DB[(SQLite WAL / configured stores)]
    Core <--> Relay[Relay Protocol 2.2]
    Relay <--> Peer[Configured peer servers]
    Core -. SSE .-> Browser
    Fragments[frontend/inner/ 18 ordered fragments] --> Bundle[Generated inner.js]
    Bundle --> Wrappers[8 generated embedded wrapper payloads]
    Wrappers --> Browser
```

</details>

## Module boundaries

`kwc-core` contains loader-neutral HTTP/SSE behavior, public chat, direct messages, group rooms, persistence, account/profile/security helpers, Web Push, presence policy and Relay Protocol 2.2. Bukkit, Fabric, Forge and NeoForge integrate native player/permission/thread/console/message APIs through host interfaces instead of importing loader APIs into core. Map adapters and the standalone frontend use the same core model.

Room-local group roles (`owner`, `admin`, `member`) are stored and authorized inside the group subsystem. They never grant KWC-global administrator privileges.

## Frontend source and generated compatibility artifacts

Maintainable frontend source is split into 18 ordered fragments under `frontend/inner/`. `frontend/inner/manifest.txt` is the deterministic bundle order. `tools/build-inner-bundle.js --write` concatenates those fragments into the compatibility `inner.js` artifact and synchronizes `KWC_EMBEDDED_INNER_TEXT` in all eight map/standalone wrapper `chat.js` files. `--check` rejects bundle/wrapper drift.

The fragments deliberately share one IIFE lexical scope; they are source fragments rather than standalone ES modules. Validation therefore checks the generated bundle and final wrappers, not each fragment as an independently executable script.

## HTTP, SSE and presence

REST-style endpoints handle configuration, history, authentication, sending, uploads, private chat, group management, search, pins and administration. Server-Sent Events use `SseHub`/`SseConnection`; authenticated stream setup uses short-lived tickets rather than putting the long-lived account token in the SSE URL.

KWC 5.3.0 derives two presence channels:

- **Game** from the Minecraft platform state;
- **Web** from live authenticated KWC Web connections.

Compact user lists expose one representative state with `Game > Web > Offline` priority. User profile details can show Game and Web independently. The account-level Offline privacy status is enforced by the server-side presence policy: other viewers receive Offline with underlying Game/Web state masked, including presence-sensitive list/count/SSE surfaces.

## Private chat persistence and deletion

DM and group search query retained server-side history rather than only the currently rendered page. Search itself does not mark the conversation read.

DM has no message-level “hide for me” and no message pinning. A user may delete only a DM message they sent. Deletion is server-authorized, removes the normal message view for both participants and scrubs surviving reply snapshots that referenced it. Historical hidden-state data from older releases is read-compatible only so previously hidden messages do not unexpectedly reappear.

Group rooms use real room-wide message deletion. Ordinary members may delete their own normal messages; room owner/admin can manage room messages. Room pins keep a snapshot so normal retention or explicit deletion of the source message does not erase the pinned display. An owner/admin must explicitly unpin the snapshot; deleting the room removes the room pins.

## Relay Protocol 2.2

Relay Protocol 2.2 is the fixed relay revision for KWC 5.3.0. It keeps protocol major `2` as the wire-compatibility boundary and advertises `public`, `dm`, `read`, `delete`, `reaction`, `reaction-authority`, `typing`, `game`, and `profile` capabilities. The 5.3.0 `delete`, `game`, and `profile` operations are capability-gated within revision 2.2 rather than creating new protocol revisions.

A relay group remains one symmetric trust boundary with one shared secret. `/relay/v2/message` derives directional 256-bit keys with HKDF-SHA256 and protects hop payloads using AES-256-GCM; responses are authenticated and replay/loop defenses cover timestamp skew, nonce, relay/receipt identifiers, origin and hop limits. Relay v2 is **hop-by-hop authenticated encryption, not E2EE**.

Cross-server DM deletion is targeted to the other participant server. The target validates sender/origin ownership and acknowledges deletion before the origin removes its local copy. Both participating peers must support the 2.2 `delete` capability; otherwise deletion fails safely. Group rooms remain local and are not relayed as rooms.

Each configured peer keeps `enabled` as its master switch and may additionally define independent `send` and `receive` policies. Each direction can allow or deny `public-chat`, `event`, `dm`, and `profile` traffic. Missing direction/class entries default to enabled for existing-config compatibility; a scalar `send: false` or `receive: false` disables the whole direction. Public reactions/typing follow `public-chat`; DM reactions/typing/read/delete follow `dm`. KWC Chat Event announcements use source `event`, separate from ordinary `system` notices.

## Configuration and migration

The current schema/reference is 5.3.0. Historical baselines remain immutable inputs to `PortableConfigMigration`. The retired `direct-message.confirm-hide` and `group-chat.confirm-hide` keys migrate to `confirm-delete` with their boolean values preserved.

The current canonical files are:

- `kwc-platform-bukkit/src/main/resources/config.yml`
- `kwc-platform-bukkit/src/main/resources/config-baselines/config-5.3.0.yml`
- `distribution/config-reference-5.3.0.yml`

## Release matrix

The distribution matrix contains 45 deployable artifacts: Bukkit 1, Fabric 16 exact targets, NeoForge 12 exact targets and Forge 16 exact targets. Java 17/21/25 is selected by Minecraft generation. Windows release validation collects the exact artifacts under `release-5.3.0/`.

## References

- [Server Relay](Server-Relay)
- [Direct Messages](Direct-Messages)
- [Group Chat](Group-Chat)
- [Replies and Pins](Replies-Pins)
- [History Search](History-Search)
- [Administration and Security](Administration-Security)
- [Updates and Migration](Updates-Migration)
- [KWC references and standards](References)

KWC 5.3.0 Protocol 2.2 includes a targeted `profile` capability for public cross-server user profile/presence lookup without relaying private account or moderation state.
