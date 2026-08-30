# KOKOTO WebChat Wiki

> KOKOTO WebChat **5.1.0** · Minecraft **1.18–26.2** · server-side multi-platform web chat

KOKOTO WebChat runs on Bukkit/Paper/Spigot, Fabric, NeoForge and exact-target Forge builds. It can publish a standalone web client and can also integrate with supported map frontends. Core chat features do not require a client mod.

## Documentation layout

The Wiki is divided into **User**, **Installation & Operations**, and **Technical** sections. Start with the User pages for normal chat usage; administrators should use Installation/Operations for deployment, HTTPS, configuration, relay, permissions, backup and troubleshooting; implementation details are documented under Architecture 5.1.0.

## 5.1.0 highlights

- Relay Protocol v2: explicit `groups -> peers`, one shared secret per group, safe blank-secret provisioning on one server followed by explicit copy to the other members, reciprocal same-group peer configuration, optional signed handshake health probe, HKDF-SHA256 directional keys and AES-256-GCM hop-by-hop authenticated encryption.
- Relay forwarding is same-group and HTTPS→HTTPS only. Direct HTTP still encrypts/authenticates the relay payload but produces a warning and cannot forward. Relay v2 is not E2EE; forwarding servers are trusted participants.
- 5.0.0 relay migration fails closed: old flat trust settings are retired and relay starts disabled until v2 groups are explicitly configured.
- Complete reply text is retained; reply URL/custom-emoji rendering, emoji token insertion, configured newline layout and in-game private reply navigation are improved.
- Minecraft DM/group Reply uses the same configured `reply.game-preview` / `reply.game-prefix` presentation as public Reply for live messages and history. Web-origin DM sends are mirrored to the linked sender's Minecraft chat when that player is online.
- `/kchat reload` re-evaluates the built-in HTTP listener and Relay HTTP peers and prints the same transport-security warnings to the server console as startup.
- Custom emoji pack/file/token names are canonicalized for both existing data and new uploads.
- During the project-address transition the updater checks canonical Modrinth `kokoto-webchat` first and falls back to `bluemapwebchat`, which remains a real update source until the transition is complete.

## Safe configuration reload

`/kchat reload` validates edited YAML before replacing live services. Invalid YAML is rejected while the previous running configuration, language and services stay active. Use normal ASCII spaces for YAML indentation.

## Project links

- Modrinth: `https://modrinth.com/plugin/bluemapwebchat`
- CurseForge: `https://www.curseforge.com/minecraft/bukkit-plugins/kokoto-webchat`
- GitHub: `https://github.com/KOKOTO-DEV/KOKOTO-WebChat`

BlueMapWebChat was renamed to KOKOTO WebChat in 5.0.0. Existing BMWC data can still serve as migration input where documented, but Relay Protocol v1 is not compatible with 5.1.0 Relay v2.
