---
type: Architecture
description: How the single-file yt-multiselect userscript is structured.
tags: [userscript, youtube, innertube, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- One file: `yt-multiselect.user.js` (version 3.8.0). No build, no dependencies.
- Runs on `https://www.youtube.com/*` at `document-idle`, `@noframes`.
- Grants: `GM_getValue`, `GM_setValue`, `GM_registerMenuCommand`.

## Parts

- Settings: `loadSettings` / `saveSettings`. Key `ytms.settings` in GM storage, mirrored to `localStorage` key `ytms`. Defaults `{pos: "bottom-center", confirm: true}`.
- InnerTube client `IT`: posts to `/youtubei/v1/<endpoint>` with a `SAPISIDHASH` header built from the `SAPISID` (or `__Secure-3PAPISID`) cookie. Falls back to a default key and `WEB` context when `window.ytcfg` is missing.
- Endpoints used: `browse/edit_playlist` (add/remove, batches of 50), `next` (video to channel), `subscription/subscribe`, `feedback` (Not interested), like endpoints via `likeVideos`.
- Writes go through `runPool` for bounded concurrency.
- UI: a floating "☑ Multiselect" button (`#yt-ms-fab`), per-card checkboxes (`.ytms-cb`), an action bar, and a `⋮` menu built in `toggleMenu`.
- Card detection: `cards()` / `cardVideoId`; on `/feed/channels` it also picks `ytd-channel-renderer`.

## Menu actions (from source)

Save to Watch later, Save to playlist, Like / Unlike selected, Not interested in selected, Subscribe to channels of selected, Select all channels, Subscribe / Unsubscribe SELECTED channels, Play all selected, Hide watched cards, Select with filter, Select unavailable / duplicates, Remove from this playlist (playlist pages only), Copy selected URLs, Export CSV / JSON, Load entire page.
