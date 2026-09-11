# Chat Events

> KOKOTO WebChat **5.3.0** · operator-run first-come and lottery events

KWC can keep multiple events at the same time. An authorized ADMIN or delegated MODERATOR creates each event with its own ID, title, type, participant/winner settings, notification scope, status, participant list, and result. The Web UI localizes **First come** / **Lottery** instead of exposing the internal `firstcome` / `lottery` codes. Events are available from the Web event window and `/kchat game` in Minecraft.

## Event types

**First come** has one size only: the **winner count**. There is no separate participant-capacity field. Internally `maxParticipants` is normalized to `winnerCount`, including requests that bypass the Web form. Every accepted participant is immediately a winner. As soon as the configured winner count is reached, the event changes to `completed`, registration stops, and later join attempts are rejected. An operator may still use **Finish** to terminate the event early before every winner slot is filled.

**Lottery** keeps separate **participant limit** and **winner count** values. The Web form defaults participant capacity to **2**, and the server requires at least 2 participants; KWC does not impose the former fixed 500-participant product cap. Registration becomes `ready` when the participant limit is reached. Drawing/finalizing shuffles the current participants and selects up to the configured winner count. An operator may finish a lottery early; in that case only currently registered participants can be selected.

## Lifecycle

Creating an event publishes a notice into Web chat and an interactive notice into Minecraft chat. At creation time the operator chooses **Notification scope**: **Current server only** or **Current server + Relay servers**. The selected scope is persisted per event and applies to both the creation notice and the result notice.

Relay eligibility is additionally bounded by Relay configuration. `server-relay.sources.event` controls whether this server can publish event announcements at all. Each configured peer can independently allow or block `event` in its `send` and `receive` policies. Therefore choosing the Relay notification scope does not override a peer-level event block.

Participants may join an event once. For **First come**, reaching the winner count is terminal: `completed` is the finished state and no second Close action is required. Finished/completed/closed events remain in the event list and can be reopened for inspection until an authorized operator explicitly deletes them. Deletion removes the persisted event record and marks matching old chat **Open event** controls unavailable. A later attempt to resolve that deleted event returns the normal `game_not_found` application result instead of an HTTP 404, so stale announcements cannot disturb unrelated authentication/session state.

Participant and winner rows follow the global **Display name / Real name** mode. KWC stores the presentation label separately from the real Minecraft/account username when the participant joins, so both identity forms remain available after restart and through Relay. Display labels are presentation text only, and KWC removes Minecraft legacy/hex formatting codes, Markdown marker residue, and control characters before saving or announcing them. Result announcements begin with `🏆`; each winner is announced as `Display name (Real name)` when the two names differ, otherwise only the available name is shown.

## Commands and permissions

Use `/kchat game list`, `status [eventId]`, `participants [eventId]`, `join [eventId]`, `finish [eventId]`, `draw [eventId]`, `close [eventId]`, or `delete <eventId>`.

Creation syntax follows the event type:

```text
/kchat game create firstcome <winners> <title>
/kchat game create lottery <participants> <winners> <title>
```

Creation, draw/finalization, closure, and deletion require ADMIN or the delegated event-management capability. Joining and status remain available to eligible signed-in participants. Remote events may be viewed/joined through Relay when the `event` policy permits it, but management stays on the event's origin server.

## Announcement localization

The stored type remains `firstcome` or `lottery`, while Web/browser/Web Push presentation resolves it through `game.type.firstcome` / `game.type.lottery`. The selected notification scope is stored with each event, so restart/reload does not silently change where its creation and result notices are eligible to appear.
