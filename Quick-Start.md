# Quick Start

## BlueMap addon only

Keep the addon installer enabled and leave standalone disabled:

```yaml
enabled: true

web-addon:
  auto-install: true
  auto-patch-webapp-conf: true

standalone-web:
  enabled: false
```

## Standalone only

```yaml
enabled: true

web-addon:
  auto-install: false
  auto-patch-webapp-conf: false

standalone-web:
  enabled: true
  path: "/chat"
```

## BlueMap and standalone together

```yaml
enabled: true

web-addon:
  auto-install: true
  auto-patch-webapp-conf: true

standalone-web:
  enabled: true
  path: "/chat"
```

## Recommended public HTTPS layout

Run BlueMap and BlueMapWebChat internally over HTTP and expose them through a reverse proxy:

```yaml
http:
  host: "127.0.0.1"
  port: 8899
  path-prefix: "/api"
  cors-origin: "https://map.example.com"

web-addon:
  api-base-url: "/bmwc/api"
```

See [Caddy Example](https://github.com/KOKOTO-DEV/BlueMapWebChat/wiki/Caddy-Example) or [Nginx Example](https://github.com/KOKOTO-DEV/BlueMapWebChat/wiki/Nginx-Example).

## Login

Minecraft account linking uses:

```text
/bmchat auth <code>
```

A linked player can set a web password with:

```text
/bmchat password <newPassword>
```

## Enable DMs only after choosing a retention policy

```yaml
direct-message:
  enabled: true
```

For cross-server DMs, read the compatibility warning in [Direct Messages](https://github.com/KOKOTO-DEV/BlueMapWebChat/wiki/Direct-Messages) and [Server Relay](https://github.com/KOKOTO-DEV/BlueMapWebChat/wiki/Server-Relay).

## Apply changes

- Config-only changes: `/bmchat reload`
- JAR replacement: full server restart
- BlueMap web addon changes: `/bluemap reload` if necessary
- Browser JS/CSS: hard refresh if an old asset is cached
