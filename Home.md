# KOKOTO WebChat Wiki

> KOKOTO WebChat **5.3.2** · Minecraft **1.18–26.2** · server-side multi-platform web chat

KOKOTO WebChat runs on Bukkit/Paper/Spigot, Fabric, NeoForge and exact-target Forge builds. It can publish a standalone web client and can also integrate with supported map frontends. Core chat features do not require a client mod.

## Documentation layout

The Wiki is divided into **User**, **Installation & Operations**, and **Technical** sections. Start with the User pages for normal chat usage; administrators should use Installation/Operations for deployment, HTTPS, configuration, relay, permissions, backup and troubleshooting; implementation details are documented under the Architecture and technical reference pages.

## 5.3.2 highlights

- **Poll** supports single-select and duplicate-safe multi-select voting, including an optional per-voter maximum and restart-safe persisted selections.
- **Recruitment** uses operator-defined roles with omitted capacity defaulting to 1. Multiple-role application is blocked by default, may be enabled explicitly, and is independent from single-confirm versus multi-confirm behavior. Same-role duplicates remain blocked and role-specific withdrawal/wait-queue rebalance is supported.
- On **Android/iOS**, public-chat, DM, Group, and administrator-emoji multi-file picker selections are snapshotted before sequential upload so later provider-backed files are not silently lost. Mobile map add-ons also restore the exact pre-keyboard iframe geometry after software-keyboard close.
- **Minimized public chat** remains draggable but not resizable. Minimized coordinates are transient, restore returns to the pre-minimize normal position, and the public-history scroll anchor is preserved across repeated minimize/restore.
- **Personal blocking** now suppresses public/DM/Group typing indicators and keeps public-history layout stable across block/unblock. Account-backed **emoji Favorites** also survive ordinary config/SSE refreshes and transient preference-read failures.
- The unreliable **DM/Group cleanup-preview** counter workflow is removed while retention, locking, actual cleanup, and automatic-delete exclusion remain available.
- Product/runtime version is **5.3.2**. Configuration schema remains **5.3.0**, Relay Protocol remains **2.2**, and the deployable Minecraft target matrix remains **45 artifacts**. Mobile PiP remains outside the supported presentation matrix.

See **[Chat Events](Chat-Events)** for Poll/Recruitment behavior, **[Uploads / Emojis / Previews](Uploads-Emojis-Previews)** for mobile picker handling, and **[Commands Permissions](Commands-Permissions)** for command completion and permissions.

## Safe configuration reload

`/kchat reload` validates edited YAML before replacing live services. Invalid YAML is rejected while the previous running configuration, language and services stay active. Use normal ASCII spaces for YAML indentation.

## Project links

- Modrinth: `https://modrinth.com/plugin/kokoto-webchat`
- CurseForge: `https://www.curseforge.com/minecraft/bukkit-plugins/kokoto-webchat`
- GitHub: `https://github.com/KOKOTO-DEV/KOKOTO-WebChat`

BlueMapWebChat was renamed to KOKOTO WebChat in 5.0.0. Existing BMWC data can still serve as migration input where documented, but Relay Protocol v1 is not compatible with the Relay v2 family.
