# Notifications Web Push


![Web Push flow](assets/web-push-flow.svg)

[PNG](assets/web-push-flow.png) · [SVG](assets/web-push-flow.svg)

> [!NOTE]
> Account notification preferences are server-side, while a browser push subscription endpoint remains device-specific.

> KOKOTO WebChat **5.1.0** · Minecraft **1.18–26.2** · Java **17** baseline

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
  notify-system: true
  notify-keywords: true
  show-message-preview: true
```

Since 5.0.0, signed-in users store notification-type and keyword choices at account level, so the same choices are reused across browsers/devices; guests remain browser-local. A server-side `false` cannot be overridden by the user. Web Push endpoints remain device-local. When the current device already has an active KWC Web Push subscription, the live page suppresses its duplicate OS Notification while keeping the in-app notification entry and Push delivery to other devices. The browser-local notification inbox keeps recent events, and notification clicks can navigate to a public message, reply, DM thread, or group room when a target is available.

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
