# Server Relay — Protocol 2.2


![Relay Protocol v2 flow](assets/relay-v2-flow.svg)

[Animated GIF](assets/relay-v2-flow.gif) · [PNG](assets/relay-v2-flow.png) · [SVG](assets/relay-v2-flow.svg)

> [!WARNING]
> Relay v2 is **hop-by-hop authenticated encryption, not end-to-end encryption**. Every forwarding KWC server is a trusted participant.

<details>
<summary>Live Mermaid direct-message flow and optional probe</summary>

```mermaid
sequenceDiagram
    participant A as Server 1
    participant B as Server 2
    A->>B: /relay/v2/message + AES-GCM + request metadata
    B-->>A: authenticated response
    Note over A,B: Each direct message request authenticates independently
    opt Optional diagnostics only
        A->>B: /relay/v2/handshake + HMAC + timestamp + nonce
        B-->>A: stateless identity/health result
    end
```

</details>

KOKOTO WebChat 5.3.0 uses **Relay Protocol 2.2**, the fixed relay revision for the entire 5.3.0 line. Protocol major `2` remains the wire-compatibility boundary. Revision 2.2 advertises `public`, `dm`, `read`, `delete`, `reaction`, `reaction-authority`, `typing`, `game`, and `profile`; product version is diagnostic only. The 5.3.0 `delete`, `game`, and `profile` operations are capability-gated within revision 2.2. Group-chat rooms remain local.

## Reaction request vs committed state

Relay 2.1 introduced the `reaction-authority` capability in addition to `reaction`; current 5.3.1 Relay 2.2 retains both. A remote reaction is a targeted request to the message-origin server, not an optimistic fan-out mutation. The origin validates/persists it and then emits the committed state. If the owner cannot be reached, the requesting server keeps a bounded pending/outbox request rather than showing an unconfirmed count. See [Public Message Reactions](Reactions) for direct and multi-hop sequence diagrams.

## Trust model

A relay **group is the security boundary**. Each group contains:

- one group `id`;
- one `shared-secret` used by every member relationship in that group;
- a group-local `forwarding.enabled` switch;
- a list of peers containing `id`, `url`, and `enabled`, with optional per-direction `send` / `receive` policy for `public-chat`, `event`, `dm`, and `profile`.

There is no `peers[].secret` in protocol v2. This deliberately prevents a peer entry from being paired with a secret belonging to the wrong group.

The same peer ID may not be registered in multiple local groups. If KWC detects that configuration, every registration for that duplicated peer ID is disabled and a diagnostic is logged.

`shared-secret` must ultimately be at least **32 characters**, but you do not need to invent one manually. On first setup, leave `shared-secret: ""` on **one** server and start/reload KWC. KWC generates a cryptographically secure 32-byte URL-safe value, writes it to that server's `config.yml`, and does not print the value to the console. Copy that exact generated value to all other servers in the same group. Do not leave every server empty independently, because each would generate a different secret. Existing non-empty secrets are preserved; non-empty manual values shorter than 32 characters remain invalid/fail-closed. Rotate the secret on every group member if it is exposed.

## Configuration

### Generate on one server, then copy

1. Configure the group on server 1 with `shared-secret: ""`.
2. Start KWC or run `/kchat reload`.
3. Reopen server 1 `config.yml`; KWC has replaced the blank with a secure random value.
4. Copy that exact value to the same group on server 2/3/... and configure reciprocal peers.
5. Enable Relay only after the group ID, copied secret and peer IDs match on every side.

KWC never sends this initial group secret to another server and never prints it in the console.


```yaml
server-relay:
  enabled: true
  server-id: "server-1"
  server-name: "Server 1"
  connect-timeout-seconds: 5
  request-timeout-seconds: 10
  max-clock-skew-seconds: 60
  dedupe-seconds: 300
  max-hops: 8

  sources:
    game: true
    web: true
    guest: true
    discord: false
    system: false
    event: true

  delivery:
    web: true
    game: true

  game-format: "&8[&b{server}&8] &f{sender}&7: &f{message}"

  groups:
    - id: "main"
      shared-secret: ""
      forwarding:
        enabled: false
      peers:
        - id: "server-2"
          url: "https://server2.example.com/api"
          enabled: true
          send:
            public-chat: true
            event: true
            dm: true
            profile: true
          receive:
            public-chat: true
            event: true
            dm: true
            profile: true
```

Configure the reverse relationship on `server-2` with the same group ID and group secret:

```yaml
server-relay:
  enabled: true
  server-id: "server-2"
  server-name: "Server 2"
  groups:
    - id: "main"
      shared-secret: "<copy-the-generated-secret-from-server-1>"
      forwarding:
        enabled: false
      peers:
        - id: "server-1"
          url: "https://server1.example.com/api"
          enabled: true
```

## Request authentication and optional identity probe

Direct relay uses 5.0.0-style request-by-request authentication. Each `/relay/v2/message` request is independently authenticated/encrypted. The remote server must still list the sender in the same group with the same shared secret so the request can be authenticated and decrypted. `/relay/v2/handshake` is a stateless diagnostic identity/health probe only and never creates, retains, enables, or disables a direct route. The optional probe request binds:

- protocol major `2` plus protocol revision `2.2`; product version is diagnostic only;
- `group-id`;
- sender server ID;
- target server ID;
- timestamp;
- nonce;
- the sender's actual configured outbound transport (`http` or `https`).

The receiver verifies that the group exists, the sender is a peer in that group, the target ID is itself, the timestamp is fresh, the nonce is not replayed, and the HMAC matches the group's shared secret. One-sided peer configuration therefore cannot become usable in either direction.

Endpoints:

```text
/relay/v2/handshake
/relay/v2/message
```

Legacy v1 endpoints (`/relay/handshake`, `/relay/receive`, `/relay/dm/receive`, `/relay/dm/read`) return **HTTP 426** and advertise protocol major `2` / revision `2.2`.

## Protocol revision and capabilities

`X-KWC-Relay-Version: 2` is the major wire-compatibility family. `X-KWC-Relay-Protocol: 2.2` and `X-KWC-Relay-Capabilities` advertise the current revision and optional extensions. Common v2 public/DM/read traffic remains the compatibility baseline. Reaction, reaction-authority, and typing were introduced as 2.1 extensions; KWC 5.3.0 keeps revision 2.2 and capability-negotiates `delete`, `game`, and `profile` within that same revision. Both participating peers must advertise a capability before that extension is used; unsupported extensions fail safely. Product version is diagnostic only.

### Event relay routing (2.2)

The `game` capability does not broadcast event actions to every peer. Event announcements retain the event ID and origin server ID. Opening or joining a relayed event sends a targeted `game-request` only toward that origin server, using an allowed forwarding route when necessary. If the origin event is unavailable, KWC must not substitute a local event; an unsupported/older peer fails safely or the UI displays only the announcement snapshot.

## Message encryption and authentication

Relay v2 derives a **directional 256-bit key** with HKDF-SHA256 from the group secret, group ID, sender ID, and receiver ID. Each request uses AES-256-GCM with a random 12-byte IV and a 128-bit authentication tag.

The following values are GCM Additional Authenticated Data (AAD):

```text
group-id
from-server-id
to-server-id
timestamp
nonce
IV
```

Changing any of those values causes authentication to fail. The encrypted payload contains the message kind (`public`, `dm`, or `read`) and the corresponding relay envelope.

Successful and error responses from a known peer are also authenticated with HMAC-SHA256. The response signature binds the group, responder, requester, response timestamp, request nonce, HTTP status, and response body. This prevents an unauthenticated intermediary from forging a successful HTTP response.

## Replay and loop defenses

Relay v2 enforces:

- timestamp skew limits (`max-clock-skew-seconds`);
- per-request nonce replay rejection;
- relay ID / receipt ID deduplication;
- origin-server loop detection;
- `max-hops` for forwarded traffic.

## HTTP versus HTTPS

Direct one-hop HTTP peers remain permitted. **The relay payload itself is still AES-256-GCM encrypted and authenticated**, so it is not sent as plaintext as in relay v1. KWC nevertheless logs a localized warning because HTTPS still provides transport-layer confidentiality for metadata, standard server identity validation, and defense in depth.

HTTP is never allowed as a forwarding hop.

For forwarding to occur:

1. the source group must have `forwarding.enabled: true`;
2. the incoming peer entry configured on this server must use HTTPS;
3. the selected next-peer entry must use HTTPS;
4. the next peer must belong to the same group.

HTTP filtering is **per peer**, not per group. An `http://` peer still supports direct relay, but traffic received from it is not forwarded onward and it is not selected as a forwarding next hop. Other HTTPS peers in the same group remain eligible.

## Group isolation

A message received in one group is never forwarded into another group. Forwarding candidates are selected only from the **same incoming group**. This applies equally to public chat, DMs, and DM read receipts.

Local messages may be published to each group that the local server explicitly belongs to; that is an operator-defined bridge at the originating server, not cross-group forwarding of a received message.

## Hop-by-hop, not end-to-end encryption

Relay v2 is **hop-by-hop authenticated encryption**, not end-to-end encryption. A forwarding KWC server decrypts the incoming payload, validates and processes the relay envelope, then encrypts it again for the next peer using the directional key for that next hop.

A forwarding server is therefore a trusted participant and can see the relayed payload. Do not describe Relay v2 as E2EE.

## Upgrade from 5.0.0 / relay v1

Before a rolling upgrade, disable Relay on the remaining 5.0.0 servers (`server-relay.enabled: false`) and reload them. A 5.0.0 node otherwise keeps retrying Relay v1 against an already-upgraded 5.1.0 peer, which correctly returns HTTP 426 and can cause repeated WARN lines on the old server. Upgrade/configure all peers for Relay v2 before enabling Relay again.

5.1.0 intentionally does **not** infer v2 groups from old flat relay configuration. During the first 5.0.0 → 5.1.0 migration:

- `server-relay.shared-secret` is retired;
- flat `server-relay.peers` is retired;
- `server-relay.forward-received-public-chat` is retired;
- the old top-level forwarding setting is not carried into a guessed group;
- `server-relay.enabled` is reset to `false`;
- the operator must define explicit v2 groups and then enable relay again.

This avoids silently assigning the wrong peer to the wrong trust group.

## Operational diagnostics

At startup/reload, check for:

- `Server relay protocol v2 enabled`;
- optional identity/health probe results (diagnostic only);
- duplicate peer ID diagnostics;
- group secret length diagnostics;
- HTTP peer warnings;
- forwarding HTTPS-block warnings.

If the optional identity/health probe fails, confirm the group ID, both server IDs, reciprocal peer entries, group secret, API base URL, clock synchronization, and network reachability. Direct message delivery is independent of probe state.

## Standards and references

- [KWC references and standards](References)
- [RFC 2104 — HMAC](https://www.rfc-editor.org/rfc/rfc2104.html)
- [RFC 5869 — HKDF](https://www.rfc-editor.org/info/rfc5869/)
- [NIST SP 800-38D — GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)

### Remote profile lookup (2.2)

The `profile` capability performs a targeted `profile-request` to the user’s origin server and returns only public profile/presence data. Sessions, restrictions, and administrator-only data are never included in the relay response.
