# KOKOTO WebChat Wiki

> KOKOTO WebChat **5.3.1** · Minecraft **1.18–26.2** · server-side multi-platform web chat

KOKOTO WebChat runs on Bukkit/Paper/Spigot, Fabric, NeoForge and exact-target Forge builds. It can publish a standalone web client and can also integrate with supported map frontends. Core chat features do not require a client mod.

## Documentation layout

The Wiki is divided into **User**, **Installation & Operations**, and **Technical** sections. Start with the User pages for normal chat usage; administrators should use Installation/Operations for deployment, HTTPS, configuration, relay, permissions, backup and troubleshooting; implementation details are documented under the Architecture and technical reference pages.

## 5.3.1 highlights

- Chat Events now include **First come, Lottery, Poll, and role-based Recruitment**, with persisted automatic-end policies. First come always completes at winner capacity; Lottery can auto-draw at participant capacity; Poll can end at a unique-response threshold; Recruitment can end when all role slots fill; every type may also use an absolute end date/time.
- Minecraft `/kchat game` command completion is shared across Bukkit, Fabric, NeoForge, and Forge for Event actions, event IDs, Poll option numbers, Recruitment roles, automatic-end controls, and other supported command surfaces.
- Event announcement scope is shown only when an enabled Relay peer is configured for Event traffic. Multi-server topologies default to Relay and may select local-only; servers without an Event Relay topology are local-only and do not expose the redundant scope control.
- The mobile embedded-map Administrator control no longer loses taps to window dragging, and desktop Standalone DM/Group header buttons raise an existing covered private-chat list window.
- Font Awesome Free is bundled locally for common Web UI controls with third-party attribution, and public/private/audit icon geometry is synchronized across presentation modes.
- Product/runtime version is **5.3.1**. Configuration schema remains **5.3.0**, Relay Protocol remains **2.2**, and the deployable Minecraft target matrix remains **45 artifacts**.

See **[Chat Events](Chat-Events)** for Event lifecycle/Relay routing and **[Commands Permissions](Commands-Permissions)** for command completion and permissions.

## Safe configuration reload

`/kchat reload` validates edited YAML before replacing live services. Invalid YAML is rejected while the previous running configuration, language and services stay active. Use normal ASCII spaces for YAML indentation.

## Project links

- Modrinth: `https://modrinth.com/plugin/kokoto-webchat`
- CurseForge: `https://www.curseforge.com/minecraft/bukkit-plugins/kokoto-webchat`
- GitHub: `https://github.com/KOKOTO-DEV/KOKOTO-WebChat`

BlueMapWebChat was renamed to KOKOTO WebChat in 5.0.0. Existing BMWC data can still serve as migration input where documented, but Relay Protocol v1 is not compatible with the Relay v2 family.
