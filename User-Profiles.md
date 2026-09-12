# User Profiles

KOKOTO WebChat 5.3.1 user profiles are opened by clicking a user name in public chat, DM, group chat, or member/user lists. Your own profile is opened from the account/user menu; presence and blocked-user controls are no longer duplicated inside Chat Settings.

## Profile card

A signed-in account can store:

- a short **About / status message** (maximum 280 characters),
- a custom profile image, with **Minecraft Head as the default avatar**,
- **Online / Busy / Offline** visible status.

The About/status text is visible when other users open the profile. Only the profile owner can edit it.

Custom images accept PNG, JPEG, or WebP up to 2 MiB. Image metadata is stripped before the file is stored. Profile images use dedicated account storage and are not removed by ordinary chat-upload retention cleanup.

By default KWC displays the account's Minecraft head. The current 5.3.1 implementation uses `mc-heads.net` when a usable Minecraft UUID is available and sends no referrer header. If no usable head information exists or the external image cannot be loaded, KWC falls back to its bundled local default Minecraft-style head instead of leaving a broken/blank image. A custom uploaded image overrides the Minecraft head until the user switches back or the custom image is deleted.

An administrator, or a moderator explicitly delegated the **Profile image delete** capability, can remove a user's custom profile image. Removing it returns that profile to the Minecraft-head/default-head fallback. This does not grant permission to edit the user's About text or presence setting.

## Name display, DM, and personal blocking

The profile contains one toggle for **Display name / Real name**. This is the same viewer preference used by chat identities.

When viewing another user and DM is enabled, **Send DM** opens or creates the corresponding DM conversation. The compact **Game/Web** presence badge is also a direct DM shortcut; inside another user's profile, clicking the Game or Web presence row closes the profile and opens that DM immediately. Clicking the user's name/identity continues to open the profile instead.

Every signed-in user, regardless of USER/MODERATOR/ADMIN role, can personally **Block** or **Unblock** another account from that user's profile. The block button is shown beside the profile identity/name area. Personal blocking is a viewer-level privacy feature, not an administrator punishment: it hides/suppresses that account's public/DM/group presentation, mention suggestions, and attention notifications for the blocker without deleting the source messages for everyone else.

The owner's own profile contains the blocked-user list with **Unblock** controls. A successful Block/Unblock updates the currently rendered public, DM, group, DM-thread, mention-candidate, notification and profile UI immediately; a page reload is not required. Administrators and moderators have the same personal block feature as ordinary users; it is separate from server-wide moderation restrictions.

## Presence privacy

- **Online**: normal visible presence.
- **Busy**: remains visible but is marked Busy.
- **Offline**: appears Offline to other users and the real Game/Web connectivity is masked.

Accounts choosing Offline are excluded from the normal online count and online-user list. An administrator can optionally include known offline accounts in the administrator list. That view does not reveal whether an Offline entry is truly disconnected or is using Offline privacy.

Your own profile may still show your actual Game/Web connectivity so you can verify the current account state.

## Role and moderation controls

The profile displays the account role without adding role prefixes to ordinary chat messages. An ADMIN viewing another local account can change its role between **USER / MODERATOR / ADMIN** from the profile. Self role changes are rejected server-side to avoid accidentally removing the current administrator's own authority.

Operational account restrictions are grouped under Web Admin **Blocks / restrictions** rather than a separate User restrictions tab. That operations panel combines guest/IP mutes with signed-in account chat/upload restrictions. High-level administration (Summary, Settings, Accounts/Sessions, Moderator permissions) is visually separated from day-to-day operations (Blocks/Restrictions, Filter, Emojis).
