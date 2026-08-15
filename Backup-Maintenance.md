# Backup Maintenance

> BlueMapWebChat **4.7.0** · Minecraft **1.18–26.2** · Java **17** baseline

## 33. Data Files and Backup

Common files:

```text
plugins/BlueMapWebChat/config.yml
plugins/BlueMapWebChat/history.db
plugins/BlueMapWebChat/direct-messages.db
plugins/BlueMapWebChat/group-messages.db
plugins/BlueMapWebChat/web-push-subscriptions.jsonl
plugins/BlueMapWebChat/emojis/
plugins/BlueMapWebChat/uploads/
plugins/BlueMapWebChat/audit/
```

Names can differ when customized.

Recommended backup scope:

- `config.yml`
- SQLite and JSONL stores
- `emojis/`
- uploads that must be retained
- Web Push subscriptions and VAPID key files

Copy SQLite databases after a clean server shutdown whenever possible.

## 34. Reload Versus Restart

Usually reloadable with `/bmchat reload`:

- Most configuration changes
- HTTP service and relay reinitialization
- UI default changes

Requires a server restart:

- JAR replacement
- Java code changes
- Plugin load-order changes
- Some port-lock or web-resource conditions

If only BlueMap web assets appear stale, also run `/bluemap reload`.
