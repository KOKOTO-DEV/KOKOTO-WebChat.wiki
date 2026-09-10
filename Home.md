# KOKOTO WebChat Wiki

> KOKOTO WebChat **5.3.0** · Minecraft **1.18–26.2** · server-side multi-platform web chat

KOKOTO WebChat runs on Bukkit/Paper/Spigot, Fabric, NeoForge and exact-target Forge builds. It can publish a standalone web client and can also integrate with supported map frontends. Core chat features do not require a client mod.

## Documentation layout

The Wiki is divided into **User**, **Installation & Operations**, and **Technical** sections. Start with the User pages for normal chat usage; administrators should use Installation/Operations for deployment, HTTPS, configuration, relay, permissions, backup and troubleshooting; implementation details are documented under the Architecture and technical reference pages.

## 5.3.0 highlights

- Chat Events support multiple simultaneous First come and Lottery events, Web and `/kchat game` management, local-or-Relay announcements, persisted results, and safe deletion/tombstone handling.
- DM and group conversations can search the full stored history with the public-search interaction pattern.
- DM message-level hide-for-me is removed: users may delete only messages they sent. Relay Protocol **2.2** adds a targeted `delete` capability for sender-owned cross-server DM deletion while keeping protocol major 2 compatibility.
- Group rooms use room-local `owner/admin/member` roles, support room pins visible to all members, and use real room-wide message deletion.
- Compact user lists show one representative presence state with **Game > Web > Offline** priority; profile details show Game and Web separately. Users can choose Online/Busy/Offline, and Offline masks the underlying states from other users server-side. Profile cards support a short introduction plus optional custom image or Minecraft Head.
- Public/DM/group use the same transparent edge-resize behavior without resize-lock controls. The 5.2.1 BlueMap refresh recovery, `@Mention` label fix and themed 12px emoji horizontal scrollbar are retained.
- Maintainable frontend source is split under `frontend/inner/`; generated `inner.js` and all eight wrappers are synchronized by `tools/build-inner-bundle.js`.

See **[Chat Events](Chat-Events)** for event lifecycle and Relay routing, and **[User Profiles](User-Profiles)** for profile-card, avatar, presence privacy, and DM-button behavior.

## Safe configuration reload

`/kchat reload` validates edited YAML before replacing live services. Invalid YAML is rejected while the previous running configuration, language and services stay active. Use normal ASCII spaces for YAML indentation.

## Project links

- Modrinth: `https://modrinth.com/plugin/kokoto-webchat`
- CurseForge: `https://www.curseforge.com/minecraft/bukkit-plugins/kokoto-webchat`
- GitHub: `https://github.com/KOKOTO-DEV/KOKOTO-WebChat`

BlueMapWebChat was renamed to KOKOTO WebChat in 5.0.0. Existing BMWC data can still serve as migration input where documented, but Relay Protocol v1 is not compatible with the Relay v2 family.
