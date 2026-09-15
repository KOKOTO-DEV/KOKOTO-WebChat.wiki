# Appearance UI

> KOKOTO WebChat **5.3.2** · Minecraft **1.18–26.2** · Java **17** baseline

## 7. Web UI Basics

Main interface areas include:

- Public message list
- Message composer
- Login and logout controls
- DM and group-chat menus
- Search
- Pinned messages
- Emoji picker
- File upload
- Notification settings
- Moderation and administration panels

Since 5.0.0, signed-in users can store multiple visual profiles with their KWC account, so Windows/mobile/etc. can use separate theme/font/size/color/opacity/shadow/language presets. The current browser remembers only the selected profile. Window position/size, minimized state and Web Push registration remain device-local. Signed-in keyword/notification choices are account-level; guests continue to use browser-local preferences. A browser-local notification inbox keeps recent notification-worthy events.

Default UI settings:

```yaml
ui:
  language: "en-US"
  language-fallback: "en-US"
  time-zone: "local"
  theme: "system"
  opacity: 0.92
  resizable: true
  remember-window-size: true
```

Supported languages:

- `en-US`
- `ko-KR`
- `ja-JP`
- `zh-CN`

Supported themes:

- `system`
- `dark`
- `light`
- `high-contrast`

## 24. PWA and Picture-in-Picture

Standalone app naming:

```yaml
frontend:
  standalone:
    app-name: "Web Chat"
    app-short-name: "Web Chat"
```

A previously installed Home Screen app may need to be reinstalled after a name change.

Picture-in-Picture:

```yaml
ui:
  picture-in-picture:
    enabled: false
```

Browser and operating-system support is required. External window controls are owned by the browser/OS.

## 29. Web Fonts and Visual Configuration

```yaml
web-fonts:
  enabled: false
  directory: "fonts"
  items: []
```

Example:

```yaml
web-fonts:
  enabled: true
  items:
    - family: "Pretendard"
      file: "Pretendard.woff2"
      weight: 400
      style: "normal"
```

Supported extensions: WOFF2, WOFF, TTF, OTF.

Visual defaults:

```yaml
ui:
  font-size: 13
  message-font-size: 13
  input-font-size: 13
  text-color: ""
  ui-text-color: ""
  input-background-color: ""
  text-shadow-mode: "auto"
```

Empty colors follow the selected theme.

## 30. Virtual Scrolling and Performance

```yaml
ui:
  virtual-scroll:
    enabled: true
    overscan-screens: 0.75
    min-rendered-messages: 30
  history-preload:
    screens: 0.7
    min-px: 200
```

Virtual scrolling reduces browser rendering cost for long histories. Only the current message range and a small visible guard are kept in the DOM; child content types do not receive separate retention windows.

Resume refresh:

```yaml
ui:
  resume-refresh:
    enabled: true
    min-interval-seconds: 5
    skip-unchanged: true
```

This refreshes missed messages after returning to a mobile or backgrounded page. Public-chat virtualization is content-type agnostic: images, video, audio, link previews, YouTube, and other iframes all use the same message-range and height-tracking rules.

## 31. Shared Web UI Icons

KWC 5.3.2 uses selected **Font Awesome Free 6.7.2** SVG artwork for primary Web UI controls. The icon registry is bundled into the shared generated `inner.js`, so desktop/mobile map add-ons, Standalone, and PiP render the same icon shapes without a CDN or platform emoji font dependency.

Presentation wrappers do not carry separate icon settings or icon catalogs. Theme color is inherited through `currentColor`, while sizing/alignment is normalized by the shared `chat.css`.

Attribution and license information is retained in `THIRD_PARTY_NOTICES.md`, `frontend/vendor/fontawesome-free-6.7.2/`, and JAR `META-INF`.
## Minimized resize behavior (5.3.2)

When public chat is minimized, KWC leaves only the compact restore (`+`) control and the supported move/drag interaction. Resize is disabled for the minimized state: Standalone transparent resize zones are hidden with pointer events disabled, and embedded map adapters receive `resizable: false` until the window is restored. This prevents an invisible resize hit target from covering any part of the restore button. Desktop PiP continues to follow its host/browser capability; mobile PiP is not part of KWC's supported validation matrix.

