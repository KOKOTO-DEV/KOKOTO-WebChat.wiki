# Guest Chat

> BlueMapWebChat **4.7.0** · Minecraft **1.18–26.2** · Java **17** baseline

## 12. Guest Chat and Captcha

```yaml
guest:
  enabled: true
  allow-custom-name: true
  name-prefix: "Guest-"
  cooldown-seconds: 6
  max-messages-per-minute: 50
  block-player-name-spoofing: true
```

`block-player-name-spoofing` prevents guests from using known player names. Add protected administrative names to `blocked-names`.

Captcha:

```yaml
captcha:
  mode: "math"
  expire-seconds: 120
  require-on-each-message: false
  pass-valid-minutes: 120
```

Guest/IP moderation commands:

```text
/bmchat guest mute guest <name> [minutes] [reason]
/bmchat guest mute ip <address> [minutes] [reason]
/bmchat guest unmute guest <name>
/bmchat guest unmute ip <address>
/bmchat guest list
```
