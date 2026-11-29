# Events

> **Feature location:** Events → Create

[[Home]]

## How to use

KWC Events are chat-native participation panels shared by WebChat and `/kchat game`.

- **First come** — winner count is capacity; filling every slot completes the event immediately. Cancellation is allowed only while still open.
- **Lottery** — participant capacity and winner count are separate; participants may withdraw before draw/finalization while open/ready.
- **Poll** — single/multi-select, optional per-voter maximum, and default-ON vote cancellation before close.
- **Recruitment** — operator-defined roles, per-role capacity, accepted/waiting state, optional multi-role application, and single/multiple confirmation policy.

Use the event detail/view action to inspect the complete event and the separate Join/Vote/Change/Cancel/Apply/Withdraw action to respond. Game users can start with `/kchat game list` and `/kchat game status [eventId]`.

The automatic-end controls may combine the event's natural capacity rule, a unique-response target, and an absolute end date/time. The first enabled condition reached finalizes the event once.

## Settings / operation

- Event creation/management requires the corresponding permission/delegated capability.
- First come has no separate participant-capacity field: winner count is capacity.
- Lottery configures participant capacity and winner count independently.
- Poll configures single/multi selection, maximum choices, cancellation policy, and optional unique-response auto-end.
- Recruitment configures roles/capacities, multiple-role application, and confirmation policy.
- Event Relay scope is topology-aware: it is shown only when an Event-capable Relay topology is configured; otherwise events stay local.
- Relevant settings include event permissions/delegation, `server-relay.sources.event`, and notifications.

Game-side management is under `/kchat game create`, `/kchat game autoend`, `/kchat game scope`, and finish/draw/close/delete actions.

## How it works

Event state is server-authoritative and persistent. Web and game operate on the same event state. The origin server retains management/finalization authority; Relay routes eligible remote actions back to that origin. Automatic-end evaluation is server-side and does not require an open browser. Poll response targets count unique responders, and First-come completion is not reopened by later cancellation.

## Troubleshooting

- Missing action: check event type/status, permission, and origin server.
- First-come cancellation is unavailable after capacity completion.
- Lottery withdrawal is unavailable after draw/finalization begins.
- Poll cancellation requires the event's cancellation policy to be enabled and the poll to remain open.
- Recruitment behavior depends on multi-role and confirmation policies.
- Relay scope is intentionally hidden when no Event-capable peer is configured.
