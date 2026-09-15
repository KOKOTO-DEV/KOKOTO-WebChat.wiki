# Updates Migration


![Configuration language migration](assets/config-language-migration.svg)

[Animated GIF](assets/config-language-migration.gif) · [PNG](assets/config-language-migration.png) · [SVG](assets/config-language-migration.svg)

> [!TIP]
> Changing `ui.language` changes the **presentation language** of config/reference/migration output while preserving parsed operator values.

<details>
<summary>Live Mermaid configuration reconstruction flow</summary>

```mermaid
flowchart LR
    Existing[Existing config.yml] --> Parse[Parse YAML values]
    Parse --> Lang{ui.language}
    Lang --> EN[EN template]
    Lang --> KO[KO template]
    Lang --> JA[JA template]
    Lang --> ZH[ZH-CN template]
    EN --> Overlay[Overlay operator values]
    KO --> Overlay
    JA --> Overlay
    ZH --> Overlay
    Overlay --> Config[Localized config.yml]
    Overlay --> Ref[Localized config-reference]
    Overlay --> Report[Localized semantic migration report]
```

</details>


## 5.3.2 upgrade notes

5.3.2 upgrades directly from the 5.3.1 release line without a config-schema or Relay-protocol bump. Keep `config-version: "5.3.0"`, existing databases, Relay 2.2 trust/policy state, and other operator values; replace only the runtime JAR/mods with the matching 5.3.2 artifacts.

After upgrade, verify Poll single/multi-select persistence, Recruitment application/confirmation policy, Android/iOS public/DM/Group/admin-emoji multi-file picker snapshots, minimized drag/non-persistence/normal-position restore and scroll-anchor stability, mobile software-keyboard geometry restore, personal-block typing/history behavior, account emoji-Favorites refresh stability, and intentional removal of the DM/Group cleanup-preview counter workflow. Mobile PiP remains unsupported; required presentation coverage is desktop map add-on + PiP, desktop Standalone + PiP, mobile map add-on, and mobile Standalone.

## 5.3.0 upgrade notes

5.3.0 is based on the 5.2.1 hotfix line. Back up the KWC data directory before upgrading. Current migration output uses `config-reference-5.3.0.yml`, `config-migration-5.3.0.yml`, and `config-version: "5.3.0_auto_migration"` until the operator selects exact `5.3.0`. Existing 5.2.x operator values are retained; `direct-message.confirm-hide` / `group-chat.confirm-hide` are renamed to `confirm-delete` with their boolean values preserved.

KWC 5.3.0 keeps Relay Protocol 2.2 for the entire release line. Within that revision, capability negotiation provides targeted cross-server DM deletion (`delete`), targeted event requests (`game`), and targeted public profile/presence lookup (`profile`). Both participant peers need the relevant 5.3.0 capability for the optional operation. Group rooms remain server-local and add room-local owner/admin/member roles, room pins and room-wide message deletion. Presence now distinguishes Game/Web and supports account-level Offline privacy masking.

## 5.2.0 upgrade notes

A normal 5.1.0 → 5.2.0 migration preserves existing Relay v2 group/secret/peer values. Relay Protocol 2.1 separates protocol revision from the KWC product version and adds optional reaction/typing capabilities. New persistent data can include `conversation-archives.db` (only when Saved conversations is enabled), `public-reactions.jsonl`, and administrator reaction-picker state in `reaction-catalog.json`; include them in backups. Saved-conversation attachments are not copied. Administrator source deletion/room deletion and private-room lock policy remain authoritative.

## 5.1.0 relay migration

5.1.0 retires Relay Protocol v1. The first migration from a pre-5.1.0 config does not guess v2 group membership from old flat relay peers/secrets. Old relay trust/forwarding keys are retired and `server-relay.enabled` is reset to `false`. Define explicit `server-relay.groups`. For a new group, leave `shared-secret: ""` on one server, start/reload KWC and copy the generated value to the other members; existing non-empty values are preserved and short manual values remain invalid. Configure reciprocal peers with that same group secret, then enable relay again. Legacy relay endpoints return HTTP 426.

Starting with 5.2.0, the updater queries only canonical Modrinth `kokoto-webchat`; legacy BMWC project addresses are no longer active update sources. Historical 5.0.0 instructions below remain the bridge-release context.

> KOKOTO WebChat **5.3.2** · Minecraft **1.18–26.2** · Java **17** baseline

## 4. Configuration Upgrade and Migration Fragment

KOKOTO WebChat preserves existing configured values by rebuilding an active-migration config from the current bundled `config.yml` and overlaying those values. Old comments/order/whitespace/indentation are discarded; current bundled comments and layout are authoritative.

The complete current reference is always written as:

```text
plugins/KOKOTO-WebChat/config-reference-5.3.0.yml
```

It is an administrator-readable copy of the current default rendered in the same built-in language selected by `ui.language`; unsupported/custom UI languages use English. It is not migration input. `/kchat reload` validates YAML before any live service is stopped; invalid YAML leaves the previous running configuration active.

When `config-version` is missing or differs from the running plugin version, KWC performs one migration pass on the real `config.yml`:

- The current bundled `config.yml` is copied as a fresh template.
- Existing configured values are overlaid onto that template; removed settings are not copied back.
- Old comments, ordering, whitespace, indentation, and duplicate textual copies are not carried forward.
- If the old version marker is not `*_auto_migration`, the original `config.yml` is backed up before a real version upgrade.
- Existing defaults that changed in the new version are **not** silently replaced; they stay review items.
- The real file is marked `config-version: "5.3.0_auto_migration"`.

KWC then writes:

```text
plugins/KOKOTO-WebChat/config-migration-5.3.0.yml
```

This is a **review report**, not a copy/paste file for missing settings. It records the automatic insertion count, changed defaults that still need an operator decision, the exact final confirmation marker, and a semantic current-vs-reference setting diff. Difference blocks compare parsed YAML path/value pairs; comments, blank lines, indentation, quote style, line positions, and key order are ignored. Each block prints only the YAML value block for the changed setting, without duplicating the setting comments.

Decision rules:

| Physical `config.yml` state | Behavior |
|---|---|
| `config-version` missing or older/different | Perform the migration, write `5.3.0_auto_migration`, and generate/update the migration report |
| `config-version: "5.3.0_auto_migration"` | Automatic migration enabled; rebuild from the latest same-version bundled `config.yml`, overlay current values, and refresh the migration report/diff |
| `config-version: "5.3.0"` | Automatic migration disabled for the current version; skip same-version migration/backfill and remove stale same-version migration guidance |

The marker controls migration behavior rather than review status:

```yaml
# Keep same-version automatic migration enabled, even after you have reviewed the config
config-version: "5.3.0_auto_migration"

# Disable same-version automatic migration
config-version: "5.3.0"
```

A later real plugin-version upgrade enters the new version's `_auto_migration` state again.

## 5.0.0 upgrade

5.0.0 completes the KOKOTO WebChat identity transition and modular split. The repository uses `kwc-core`, `kwc-standalone-frontend`, `kwc-adapter-bluemap`, and `kwc-platform-bukkit`; existing BlueMapWebChat 4.x data/config are imported by the legacy migration layer, while Relay Protocol v1 keeps its `X-BMWC-Relay-*` wire headers for peer compatibility.

`/kchat reload` validates YAML before stopping live services. Invalid YAML, tab/full-width-space indentation, or invalid `message-tokens.custom` structure rejects the reload and keeps the previous running config and UI language.

5.0.0 introduced the KWC configuration surface described by that release, including content-filter and Web Admin live-safe settings. In the 5.0.0 release, an actual version migration backed up a fixed older-version config, rebuilt from the bundled 5.0.0 `config.yml`, overlaid existing values, and marked the migrated file `5.0.0_auto_migration`. Exact `5.0.0` was the fixed same-version state; `5.0.0_auto_migration` kept same-version bundled-default reconstruction enabled on startup/reload.

Bundled UTF-8 starter filter lists under `filter-lists/` are initialized once whenever `.kwc-defaults-initialized` is absent, including on a data directory that predates the feature. Existing or disabled list files are preserved, and starter lists deleted after initialization are not recreated.

For the historical 5.0.0 release, disabling same-version automatic migration used:

```yaml
config-version: "5.0.0"
```

Its complete reference was `config-reference-5.0.0.yml`, and `config-migration-5.0.0.yml` was the corresponding 5.0.0 migration report. The localized `ui.language` presentation and parsed-value semantic Difference behavior described above are **5.1.0 behavior**, not a claim about the historical 5.0.0 report format.

## 4.7.0 upgrade

4.7.0 expands the conservative Bukkit/Spigot compatibility baseline to Minecraft 1.18, adds administrator custom-emoji multi-file upload, and adds configurable colon-delimited message tokens.

## Compatibility

- Conservative supported Minecraft range: **1.18 through 26.2**
- Java requirement: **Java 17**
- `plugin.yml`: `api-version: '1.18'`
- Maven compile API: `spigot-api:1.18.2-R0.1-SNAPSHOT`
- Paper `AsyncChatEvent` remains reflection-detected; Bukkit `AsyncPlayerChatEvent` remains the hard-linked fallback.
- Minecraft 1.17 and older are not claimed by this release.

## Custom emoji multi-upload

Emoji upload now follows the same picker flow as normal chat file upload. The visible Upload button opens a hidden multi-file input. As soon as the picker returns a selection, KOKOTO WebChat copies the selected files, clears the native input, and immediately starts sequential uploads. There is no second Upload confirmation step and no file-picker focus/visibility workaround. Progress and active-transfer cancel remain available. The existing server endpoint still performs per-file validation, storage accounting, unique-name allocation, audit logging, and PNG-sidecar generation.

## Message tokens

The default aliases are English-only and can be replaced or extended in any language. `:enter:`, `:newline:`, `:nextline:`, `:linebreak:`, and `:br:` insert a newline; `:blankline:`, `:emptyline:`, and `:paragraphbreak:` insert an empty line; `:tab:` and `:indent:` insert configurable spaces. Printable custom substitutions such as `:separator:` are also configurable. Unknown tokens are left unchanged so custom/image emoji tokens continue to work.

## Configuration

4.7.0 adds the `message-tokens` section. Existing setting defaults outside this new section are unchanged. The review marker changes to:

```yaml
config-version: "4.7.0"
```

A reviewed 4.6.3 configuration therefore receives the new `message-tokens` section plus the 4.7.0 review marker in `config-migration-4.7.0.yml`. Older and unversioned configs are also compared against the current defaults rather than being restricted to a 4.6.3-only upgrade path. Use `config-reference-4.7.0.yml` when you need the complete current configuration and comments. Empty maps such as `message-tokens.custom: {}` are retained as real missing settings.

## 5.0.0 project listing transition

5.0.0 is the bridge release from BlueMapWebChat to KOKOTO WebChat. Publish it on the existing BMWC listing first so 4.7.0 update checks can see the version. KWC 5.0.0 itself uses a new-project-first / legacy-project-fallback Modrinth lookup.

Legacy transition addresses: `https://modrinth.com/plugin/bluemapwebchat`, `https://www.curseforge.com/minecraft/bukkit-plugins/bluemapwebchat`, `https://github.com/KOKOTO-DEV/BlueMapWebChat`. Target canonical names after activation: `https://modrinth.com/plugin/kokoto-webchat`, `https://www.curseforge.com/minecraft/bukkit-plugins/kokoto-webchat`, `https://github.com/KOKOTO-DEV/KOKOTO-WebChat`. If seamless rename is unavailable, keep the BMWC listing as a retirement/migration page rather than deleting it.
