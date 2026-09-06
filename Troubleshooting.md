# Troubleshooting

> KOKOTO WebChat **5.2.0** · Minecraft **1.18–26.2** · Java **17** baseline

## 35. Troubleshooting Quick Reference

### Page Does Not Open

- Confirm `enabled: true`
- Check `http.host` and `http.port`
- Check for a port conflict
- Confirm reverse-proxy upstream points to `127.0.0.1:8899`
- Enable `frontend.standalone.enabled` when a standalone page is required

### No BlueMap Chat Button

- Enable `adapters.bluemap.auto-install`
- Enable `adapters.bluemap.auto-patch-webapp-conf`
- Check BlueMap paths
- Read installation/patch log messages
- `/kchat reload` normally triggers `bluemap reload light`; run `/bluemap reload light` manually only if needed
- Refresh browser cache

### Login Fails

- Check HTTPS domain and cookie path
- Confirm link code expiration
- Check login lockout logs
- Verify `auth.password-login`
- Check administrator IP restrictions

### Web Chat Does Not Reach Game

- Set `chat.send-web-chat-to-game: true`
- Confirm players are online
- Check chat-format plugin conflicts
- For relay messages, confirm `server-relay.delivery.game: true`

### Game Chat Does Not Reach Web

- Set `chat.broadcast-ingame-chat-to-web: true`
- Check player permissions and event cancellation
- Check whether another chat plugin exclusively consumes the event

### Reply Click Does Not Work

- Enable `reply.game-click.enabled`
- For local game messages, enable `local-game-chat`
- Check chat-format plugin conflicts
- URL parts opening a link instead of replying is expected

### Emoji Token Is Shown as Text

- Confirm the KWC emoji file exists
- Check ImageEmojis-Bero shared folder and permission
- Enable `replaceInCommands`
- Run `/emojis reload` and `/emojis update`
- Confirm matching emoji files on every relay server

### Relay Returns 403

- Confirm both servers list each other in the same relay group
- Confirm the peer ID exactly matches the remote `server-id`
- Direct relay authenticates each request independently. Confirm reciprocal same-group peer entries and the same shared secret; for forwarding, confirm the incoming peer and selected next-hop peer both use HTTPS
- Reload both sides after changing relay configuration

### Relay Returns 401

- Compare the group IDs and group shared secrets on both servers
- Confirm both sides use the exact same group secret. For first setup, generate it by leaving the value empty on one server and copy the generated value; do not generate independently on both servers. A manually supplied non-empty secret must be at least 32 characters
- Confirm the proxy does not modify signed relay headers/body
- Check server clock synchronization and replay/nonce diagnostics

### Discord Prefixes Are Duplicated

- Confirm every server runs the same fixed build
- Check for another plugin reposting relay messages
- Keep `game-relay-mode: "discordsrv"` when DiscordSRV already forwards game chat

### Web Push Does Not Work

- Confirm HTTPS
- Check notification permission
- Check Service Worker and Push API support
- On iOS, use an installed Home Screen web app
- Check VAPID subject and key files

## Installation troubleshooting reference

## Requirements

- Bukkit/Spigot/Paper-compatible server or compatible fork
- Java 17 or newer for build/runtime
- BlueMap plugin and a working BlueMap webroot
- The chat API port must be reachable by the browser. Default: `8899/tcp`
- DiscordSRV is optional and only needed when enabling the Discord bridge

## Build

```bash
mvn clean package
```


> `validate-release-windows.bat` and its required PowerShell helpers are included in the source archive. The separate `KWC-5.2.0-validation-tools.zip` contains development-only browser regression tooling and is not required to run release builds.

On Windows, `validate-release-windows.bat --bukkit` builds only the Bukkit/Paper artifact. Add `--fast` to skip `clean` and reuse build outputs/caches during development. Use `--parallel` to preserve clean/fast semantics while building Bukkit first (when selected) and then running the remaining selected loaders concurrently; `validate-release-windows.bat --parallel` is still a clean 45-JAR release gate. The main console shows aggregate live target progress; `--parallel` also opens a separate live build window for each active platform, and detailed logs remain under `validation-logs/`.

Output:

```text
kwc-platform-bukkit/target/KOKOTO-WebChat-5.2.0-Bukkit-1.18-26.2.jar
```

## Install or upgrade

1. Stop the Minecraft server.
2. Replace the old KOKOTO WebChat jar in `plugins/` with the new jar.
3. Start the server.
4. Check `plugins/KOKOTO-WebChat/config.yml`.
5. Run `/kchat reload` or restart if you changed important paths.
6. `/kchat reload` requests `bluemap reload light` automatically after changing the BlueMap webapp integration. If that dispatch fails, run `/bluemap reload light` manually.
7. Hard-refresh the browser.

## Verify web addon registration

```bash
grep -R "bluemap-web-chat" -n /opt/minecraft/server/plugins/BlueMap/webapp.conf
```

The entries should include the current version query, for example:

```text
addons/kokoto-web-chat/config.js?v=5.2.0-<cache-token>
addons/kokoto-web-chat/chat.js?v=5.2.0-<cache-token>
addons/kokoto-web-chat/chat.css?v=5.2.0-<cache-token>
```

Also verify the actual web files were updated:

```bash
find /opt/minecraft/server -path "*addons/kokoto-web-chat/chat.js" -printf "%p  %TY-%Tm-%Td %TH:%TM\n"
```

## BlueMap webroot mismatch

If `/api/config` works but the chat panel does not appear, BlueMap may be serving a different webroot than the one configured in KOKOTO WebChat.

Check BlueMap's `webapp.conf` and make sure these match your setup:

```yaml
adapters:
  bluemap:
    bluemap-web-root: "bluemap/web"
    bluemap-webapp-conf: "plugins/BlueMap/webapp.conf"
    addon-path: "addons/kokoto-web-chat"
```

## Browser cache

When testing web UI changes, open DevTools, enable **Network -> Disable cache**, then hard-refresh the page.

You can also check the loaded version in the console:

```js
[...document.scripts]
  .filter(s => s.src.includes("bluemap-web-chat"))
  .map(s => s.src)
```

## BlueMap still loads an older addon version

If BlueMap still loads an older KOKOTO WebChat addon version after updating, run `/kchat reload` once more or restart the server, then hard-refresh the browser.

## HTTPS reverse proxy

For public servers, use HTTPS through Caddy or nginx. See:

- `docs/en/CADDY_HTTPS.md` and `examples/caddy/Caddyfile`
- `docs/en/NGINX_HTTPS.md` and `examples/nginx/kwc.conf`
