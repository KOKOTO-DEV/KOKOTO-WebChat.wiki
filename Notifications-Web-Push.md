# Notifications Web Push



Reaction additions use the same author-only principle as reply-style attention: after the message-origin server commits a changed addition, the original player author receives a private Minecraft notice plus the Web notification inbox/Web Push path when applicable. The single **Reactions** Chat-settings checkbox gates the Web/browser + Web Push side only; the Minecraft private notice is separate. Self-reactions, removals and system messages do not generate an author notification. See [Public Message Reactions](Reactions) for the decision diagram.


![Reaction author notification routing](assets/reaction-notification-routing.svg)

[PNG](assets/reaction-notification-routing.png) · [SVG](assets/reaction-notification-routing.svg)

![Web Push flow](assets/web-push-flow.svg)

[PNG](assets/web-push-flow.png) · [SVG](assets/web-push-flow.svg)

> [!NOTE]
> Account notification preferences are server-side, while a browser push subscription endpoint remains device-specific.

> KOKOTO WebChat **5.3.0** · Minecraft **1.18–26.2** · Java **17** baseline

## 23. Browser Notifications and Web Push

```yaml
notifications:
  enabled: true
  only-when-hidden: true
  notify-normal-chat: true
  notify-dm: true
  notify-group-chat: true
  notify-mentions: true
  notify-replies: true
  notify-reactions: true
  notify-system: true
  notify-keywords: true
```

Since 5.0.0, signed-in users store notification-type and keyword choices at account level, so the same choices are reused across browsers/devices; guests remain browser-local. **Reactions** uses one shared Chat-settings checkbox for both live browser notifications and background/mobile Web Push, and each browser/device uses only the delivery methods it supports. **@Mention** requires an explicit `@` followed by a registered real/display name. At each `@`, KWC selects the longest matching registered name; all accounts sharing that exact display name are targeted, which also permits team-style mentions. A server-side `false` cannot be overridden by the user. Message preview is built in for eligible browser notifications and Web Push and has no separate user or administrator checkbox. Web Push endpoints remain device-local, but private-conversation attention is account-wide. A private conversation is treated as **actively viewed** only when at least one signed-in KWC page for that account is visible and focused, the chat window is not minimized, the DM/group modal is actually open, and its current thread/room ID exactly matches the incoming message target. KWC reports this browser/tab state to the server with a short-lived heartbeat even if that viewing browser does not itself subscribe to Web Push. While any active client is reading the exact conversation, every connected KWC tab for that account suppresses live browser notifications and browser-local notification-inbox insertion for that DM/group target, and all Web Push subscriptions for the account are suppressed before delivery. If no active client satisfies those conditions—another room is open, the modal is closed, the page is hidden/unfocused, or the chat is minimized—the message becomes notification-eligible again. The browser-local notification inbox keeps recent events that were actually notification-eligible, and notification clicks can navigate to a public message, reply, DM thread, or group room when a target is available.

Web Push:

```yaml
web-push:
  vapid-public-key: ""
  vapid-private-key: ""
  subject: "mailto:admin@example.com"
  notification-title: ""
  ttl-seconds: 300
```

When VAPID keys are empty, the plugin creates persistent keys. Use a real administrator email or site URL for `subject`.

Platform notes:

- Android and desktop browsers: supported when HTTPS and Push API are available
- iOS/iPadOS: usually requires opening an installed Home Screen web app

## Standards and references

- [KWC references and standards](References)
- [RFC 8291 — Message Encryption for Web Push](https://www.rfc-editor.org/info/rfc8291/)
- [RFC 8292 — VAPID for Web Push](https://www.rfc-editor.org/info/rfc8292/)
