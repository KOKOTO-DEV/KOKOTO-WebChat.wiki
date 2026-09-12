# Chat Events

> KOKOTO WebChat **5.3.1** · first-come, lottery, poll, and role-recruitment events

The Web creation form is type-specific: **Poll options** appear only for Poll, **Recruitment roles** only for Recruitment, and First come/Lottery never reuse the Recruitment-role field.

KWC can keep multiple events at the same time. An authorized ADMIN or delegated MODERATOR creates each event with its own ID, title, type, participant/winner settings, notification scope, status, participant list, and result. The Web UI localizes **First come**, **Lottery**, **Poll**, and **Recruitment** instead of exposing the internal event codes. Events are available from the Web event window and `/kchat game` in Minecraft. KWC 5.3.1 keeps Relay Protocol revision 2.2 and carries the new event responses through the existing `game` capability.

## Event types

**First come** has one size only: the **winner count**. There is no separate participant-capacity field. Internally `maxParticipants` is normalized to `winnerCount`, including requests that bypass the Web form. Every accepted participant is immediately a winner. As soon as the configured winner count is reached, the event changes to `completed`, registration stops, and later join attempts are rejected. An operator may still use **Finish** to terminate the event early before every winner slot is filled.

**Lottery** keeps separate **participant limit** and **winner count** values. The Web form defaults participant capacity to **2**, and the server requires at least 2 participants; KWC does not impose the former fixed 500-participant product cap. Registration becomes `ready` when the participant limit is reached. Drawing/finalizing shuffles the current participants and selects up to the configured winner count. An operator may finish a lottery early; in that case only currently registered participants can be selected.

**Poll** accepts two or more ordered options. Each account has one vote and may change that choice while the event remains open. The event detail shows live option totals and marks the current viewer's selection. Finishing a poll freezes further voting and preserves the final count. Polls do not use participant-capacity or winner-count fields.

**Recruitment** defines one or more `role:capacity` entries. An applicant selects one role. If that role still has capacity, the applicant is **accepted**; otherwise the applicant enters that role's **waiting** queue. Queue order follows application order. When an accepted applicant withdraws or changes roles, the oldest waiting applicant for the vacated role is promoted automatically. Applicants may change roles or withdraw while recruitment is open. Finishing recruitment freezes the accepted and waiting lists.

## Automatic end

KWC 5.3.1 adds persisted automatic-end policies to every event type. The Web create form shows the conditions that apply to the selected type. **First come** always completes when its winner slots fill. **Lottery** can optionally draw/finalize as soon as participant capacity is reached. **Poll** can optionally finish after a configured number of unique voters have responded. **Recruitment** can optionally finish when every role's accepted capacity is filled; waiting applicants do not count toward that condition.

Every type may also set an absolute **end date/time**. A server-side lifecycle task evaluates timed events once per second, so an event does not depend on an open browser window to finish. If a count/capacity condition and a time condition are both enabled, the first condition reached wins and the event is finalized only once. The policy, target time, completion time, and completion reason are persisted and restored across restart.

## Lifecycle

Creating an event publishes a notice into Web chat and an interactive notice into Minecraft chat. **Notification scope is topology-aware.** If this server has at least one enabled Relay peer whose send policy allows `event` traffic, the scope control is shown and defaults to **Current server + Relay servers**; the operator may switch it to **Current server only**. If no Event-capable Relay peer is configured, the scope control/command is hidden and the server stores the event as local-only. This decision is based on configured topology, not momentary peer connectivity, so a transient disconnect does not make the control appear/disappear. The selected scope persists per event and applies to creation/result announcements.

Relay eligibility is additionally bounded by Relay configuration. `server-relay.sources.event` controls whether this server can publish event announcements at all. Each configured peer can independently allow or block `event` in its `send` and `receive` policies. Therefore choosing the Relay notification scope does not override a peer-level event block.

First-come/Lottery participants may join an event once. Poll voters use the vote action, and Recruitment applicants use role application/withdrawal actions. For **First come**, reaching the winner count is terminal: `completed` is the finished state and no second Close action is required. Finished/completed/closed events remain in the event list and can be reopened for inspection until an authorized operator explicitly deletes them. Deletion removes the persisted event record and marks matching old chat **Open event** controls unavailable. A later attempt to resolve that deleted event returns the normal `game_not_found` application result instead of an HTTP 404, so stale announcements cannot disturb unrelated authentication/session state.

Participant, voter, applicant, and winner rows follow the global **Display name / Real name** mode. KWC stores the presentation label separately from the real Minecraft/account username when a user responds, so both identity forms remain available after restart and through Relay. Display labels are presentation text only, and KWC removes Minecraft legacy/hex formatting codes, Markdown marker residue, and control characters before saving or announcing them. First-come/Lottery winner announcements begin with `🏆`; each winner is announced as `Display name (Real name)` when the two names differ, otherwise only the available name is shown. Poll results summarize option counts, while Recruitment results summarize accepted and waiting totals.

## Commands and permissions

Use `/kchat game list`, `status [eventId]`, `participants [eventId]`, `join [eventId]`, `vote`, `apply`, `withdraw`, `autoend`, `finish [eventId]`, `draw [eventId]`, `close [eventId]`, or `delete <eventId>`. When Event Relay topology exists, `/kchat game scope` is also available. Tab completion is shared across Bukkit/Fabric/NeoForge/Forge and suggests event actions, matching event IDs, Poll option numbers, Recruitment roles, automatic-end conditions, and Relay/local scope where applicable.

Player response syntax:

```text
/kchat game vote <eventId> <optionNumber>
/kchat game apply <eventId> <role>
/kchat game withdraw [eventId]
```

Creation syntax follows the event type:

```text
/kchat game create firstcome [relay|local] <winners> <title>
/kchat game create lottery [relay|local] <participants> <winners> <title>
/kchat game create poll [relay|local] <title> | <option1> | <option2> [| ...]
/kchat game create recruitment [relay|local] <title> | <role>:<count> [| ...]

/kchat game autoend <eventId> capacity <on|off>
/kchat game autoend <eventId> responses <count|off>
/kchat game autoend <eventId> time <off|ISO-8601>
/kchat game scope <eventId> <relay|local>
```

Creation, draw/finalization, closure, and deletion require ADMIN or the delegated event-management capability. Joining, voting, recruitment application/withdrawal, and status remain available to eligible signed-in participants. For Relay events, those participant actions are routed to the origin server through the existing Relay `game` capability when the `event` policy permits it. Management stays on the event's origin server.

## Announcement localization

The stored type is `firstcome`, `lottery`, `poll`, or `recruitment`, while Web/browser/Web Push presentation resolves it through the corresponding `game.type.*` localization key. `[relay|local]` and `/kchat game scope` are offered only when Event Relay topology exists; otherwise creation is local-only. The selected scope and automatic-end policy are stored with each event, so restart/reload does not silently change lifecycle or delivery behavior.
