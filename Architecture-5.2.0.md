# Architecture 5.2.0


![KOKOTO WebChat 5.2.0 architecture](assets/architecture-5.2.0.svg)

[PNG](assets/architecture-5.2.0.png) · [SVG](assets/architecture-5.2.0.svg)

> [!NOTE]
> The figure is a visual index. The sections below remain the authoritative KWC-specific description.

<details>
<summary>Live Mermaid architecture diagram</summary>

```mermaid
flowchart LR
    Browser[Web browser] -->|HTTPS| Proxy[Optional Caddy / NGINX]
    Proxy --> Core[kwc-core / CoreHttpServer]
    Game[Minecraft server] --> Adapter[Platform + map adapters] --> Core
    Discord[DiscordSRV] --> Core
    Core --> Services[Public chat / DM / group / reply / uploads / emoji / notifications]
    Services <--> DB[(SQLite WAL)]
    Core <--> Relay[Relay Protocol 2.1]
    Relay <--> Peer[Configured peer servers]
    Core -. SSE .-> Browser
```

</details>

## Module boundaries

`kwc-core` contains loader-neutral chat behavior, HTTP/SSE services, persistence, account/profile/security helpers, Web Push and Relay Protocol 2.1. Bukkit, Fabric, Forge and NeoForge integrate their native player/permission/thread/console/message APIs through adapter/host interfaces instead of importing loader APIs into core. Map adapters and the standalone frontend share the same core model.

## HTTP and live updates

The embedded service uses JDK `HttpServer` through `CoreHttpServer`. REST-style endpoints handle configuration, history, authentication, sending, uploads, private chat and administration. Server-Sent Events use `SseHub`/`SseConnection`; authenticated API requests use bearer authorization and stream setup uses short-lived tickets rather than the long-lived account token in the SSE URL.

## Security and persistence

Password hashing is PBKDF2-HMAC-SHA256 with per-password salt/iterations. Public history, direct messages, group chat and personal saved-conversation snapshots use SQLite with WAL journaling. Public-message reactions use their dedicated persistent reaction store. Group-room membership notices are persisted as a per-room `group_rooms.membership_events_enabled` switch plus `group_messages.event_type` values for actual member joins/leaves; schema upgrades add these columns to existing databases. Web Push is JDK-only with VAPID, push-destination validation, HKDF and AES-GCM content encryption.

## Relay Protocol 2.1

A relay group is one symmetric trust boundary with one shared secret. An empty secret on one server is provisioned at startup/reload as a cryptographically secure 32-byte URL-safe value and written to `config.yml`; operators copy that generated value to the other group members. Non-empty manual secrets must still be 32+ characters. Peers have `id`, `url`, `enabled` only. The same peer ID cannot appear in multiple local groups and reciprocal membership in the same group is mandatory.

`/relay/v2/message` is the direct transport path. It derives directional 256-bit keys using HKDF-SHA256 and protects hop payloads with AES-256-GCM (12-byte IV, 128-bit tag); group/from/to/timestamp/nonce/IV are GCM AAD. Responses are HMAC-authenticated and replay/loop defenses cover clock skew, request nonce, relay/receipt IDs, origin and hop limits. `/relay/v2/handshake` is a separate stateless diagnostic identity/health probe and creates no routing state.

Forwarding is same-group and filtered per peer: traffic received from a configured HTTP peer is not forwarded onward, and an HTTP peer is never selected as the next forwarding hop. Other HTTPS peers in the same group remain eligible. Direct HTTP remains possible with encrypted/authenticated payloads and a warning. Relay Protocol 2.1 keeps the Relay v2 trust/encryption model and is **hop-by-hop authenticated encryption, not E2EE**: a forwarding server decrypts and re-encrypts as a trusted participant.

### Reaction authority

Public reactions treat the message-origin server as the authoritative writer. A mirror sends a desired-state request to that owner (directly when possible, otherwise through the normal HTTPS forwarding path); only the owner commits and emits the resulting reaction event. See [Public Message Reactions](Reactions) for direct, multi-hop, outbox and notification diagrams.

## 5.2.0 live-state and archive additions
Public-message reactions use stable relay message IDs and Relay Protocol 2.1 reaction envelopes. Public and remote-DM typing use the same 2.1 relay family when relayed; group typing remains local to the room and all typing state is ephemeral. When enabled, personal saved conversations are immutable message snapshots in `conversation-archives.db`; normal source retention does not remove them, while administrator source deletion/room lock policy takes precedence. Archive count, per-snapshot message count, and per-account saved-message total are independently bounded by the three `chat.conversation-archive.max-*` settings.

## Release matrix

The distribution matrix contains 45 deployable artifacts: Bukkit 1, Fabric 16 exact targets, NeoForge 12 exact targets and Forge 16 exact targets. Java 17/21/25 is selected by Minecraft generation. Windows helpers run a build-path preflight before expensive toolchain work.
## Private reply identity
DM/group replies persist canonical reply metadata. Local authorization resolves the referenced message inside the same DM thread or group room; client-supplied sender/preview fields are not authoritative. Cross-server DM reply linkage uses a stable relay message ID and the destination maps it to its own local database row, so local numeric IDs are never treated as globally portable identifiers.

## Configuration presentation
5.2.0 bundles EN/KO/JA/ZH config comment templates. `ui.language` selects config/reference/migration presentation, while parsed operator values remain authoritative. Migration Difference output compares parsed path/value pairs and intentionally ignores presentation-only YAML changes.

## References

- [KWC references and standards](References)
- [Oracle Java SE 17 `HttpServer`](https://docs.oracle.com/en/java/javase/17/docs/api/jdk.httpserver/com/sun/net/httpserver/HttpServer.html)
- [WHATWG Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [SQLite WAL](https://sqlite.org/wal.html)
- [RFC 2104 — HMAC](https://www.rfc-editor.org/rfc/rfc2104.html)
- [RFC 5869 — HKDF](https://www.rfc-editor.org/info/rfc5869/)
- [NIST SP 800-38D — GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final)


## Related visual flows

- [Public message lifecycle](Public-Chat)
- [Reaction authority, outbox and notification routing](Reactions)
- [Private DM/group flow](Direct-Messages)
- [History search/navigation](History-Search)
- [Administration/security boundary](Administration-Security)
- [System announcements](System-Announcements)
- [Saved-conversation lifecycle](Backup-Maintenance)
