# Deployment Modes


![KWC deployment modes](assets/deployment-modes.svg)

[PNG](assets/deployment-modes.png) · [SVG](assets/deployment-modes.svg)

> [!NOTE]
> The reverse proxy is optional, but public deployments should normally terminate HTTPS at a correctly configured proxy or equivalent TLS frontend.

> KOKOTO WebChat **5.3.0** · Minecraft **1.18–26.2** · shared/Bukkit Java **17** baseline · Fabric/NeoForge exact targets Java **17/21/25** · Forge exact targets Java **17/21/25**

## 5. Choose a Deployment Mode

### 5.1 BlueMap Addon

```yaml
adapters:
  bluemap:
    auto-install: true
    auto-patch-webapp-conf: true

frontend:
  standalone:
    enabled: false
```

On Bukkit, KWC installs web assets under the BlueMap web directory and updates `plugins/BlueMap/webapp.conf`. On Fabric/NeoForge, and on Forge 26.1.2/26.2 with BlueMap 5.21+, KWC uses BlueMapAPI 2.8.0 to obtain BlueMap's web root and register the KWC scripts/styles instead of patching `webapp.conf`. When BlueMap integration is active, `/kchat reload` requests `bluemap reload light` automatically so the registration is rebuilt from the new KWC settings.

### 5.2 Standalone Only

```yaml
adapters:
  bluemap:
    auto-install: false
    auto-patch-webapp-conf: false

frontend:
  standalone:
    enabled: true
    path: "/"
```

Direct HTTP example:

```text
http://server.example.com:8899/
```

### 5.3 Embedded and Standalone Together

The embedded panel and standalone page share the same accounts, history, notifications, and server-side settings.

```yaml
adapters:
  bluemap:
    auto-install: true
    auto-patch-webapp-conf: true

frontend:
  standalone:
    enabled: true
```
