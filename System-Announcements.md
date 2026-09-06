# System Announcements

> KOKOTO WebChat **5.2.0** · Minecraft **1.18–26.2** · Java **17** baseline


![System announcement lifecycle](assets/system-announcement-flow.svg)

[PNG](assets/system-announcement-flow.png) · [SVG](assets/system-announcement-flow.svg)

System/event messages can participate in public history, SSE and configured Relay delivery. They may carry reaction state, but because there is no player author UUID, a reaction does not create an author notification or redirect it to an administrator.

## 17. System and Event Announcements

```yaml
announcements:
  broadcast-to-web-chat: true
```

Enabled by default:

- Player join
- Player quit
- First join
- Death
- Advancement
- Server start
- Server stop

Disabled by default:

- World change
- Game-mode change
- Level change
- Bed enter
- Web login
- Web logout

Configured messages are fallback/custom text. When an i18n key exists, the web UI can display the event in the selected language.
