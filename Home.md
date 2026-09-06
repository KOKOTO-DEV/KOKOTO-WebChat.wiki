# KOKOTO WebChat Wiki

> KOKOTO WebChat **5.2.0** · Minecraft **1.18–26.2** · server-side multi-platform web chat

KOKOTO WebChat runs on Bukkit/Paper/Spigot, Fabric, NeoForge and exact-target Forge builds. It can publish a standalone web client and can also integrate with supported map frontends. Core chat features do not require a client mod.

## Documentation layout

The Wiki is divided into **User**, **Installation & Operations**, and **Technical** sections. Start with the User pages for normal chat usage; administrators should use Installation/Operations for deployment, HTTPS, configuration, relay, permissions, backup and troubleshooting; implementation details are documented under the Architecture and technical reference pages.

## 5.2.0 highlights

- Relay Protocol **2.1** separates the protocol revision from the KWC product version while keeping Relay v2 group trust and authenticated encryption. Protocol major 2 remains the compatibility boundary; 2.1 advertises public/DM/read/reaction/typing capabilities.
- Logged-in users can add Unicode/KWC custom-emoji reactions to public, DM, and normal group messages. Public relay reactions use stable relay IDs; cross-server DM reactions are targeted only to the participant server; reaction updates replace only the reaction bar.
- DM/group `typing...` is event-driven with a five-second window, no polling/persistence, self exclusion, and count fallback for multiple long group names.
- **Saved conversations** can snapshot a validated public/DM/group range and export a KWC-styled printable/PDF view. Administrator source deletion/room deletion and private-room lock policy remain authoritative; attachment bytes are not copied.
- Private-room headers keep member count, Settings and Leave stable while long titles ellipsize; Invite, saved conversations, hide and management actions are consolidated under Settings according to permission.
- Public/DM/group bottom-follow uses a 32 px threshold. Compose-panel layout movement preserves the viewport and does not itself force an immediate jump to the bottom.
- Security hardening covers guest-disabled history/SSE visibility, trusted-proxy client-IP resolution, exact leaf API routing and minimized unauthenticated config projection.
- Current update/download addresses use KOKOTO WebChat only; BMWC addresses are historical migration references.

## Safe configuration reload

`/kchat reload` validates edited YAML before replacing live services. Invalid YAML is rejected while the previous running configuration, language and services stay active. Use normal ASCII spaces for YAML indentation.

## Project links

- Modrinth: `https://modrinth.com/plugin/kokoto-webchat`
- CurseForge: `https://www.curseforge.com/minecraft/bukkit-plugins/kokoto-webchat`
- GitHub: `https://github.com/KOKOTO-DEV/KOKOTO-WebChat`

BlueMapWebChat was renamed to KOKOTO WebChat in 5.0.0. Existing BMWC data can still serve as migration input where documented, but Relay Protocol v1 is not compatible with the Relay v2/2.1 family.
