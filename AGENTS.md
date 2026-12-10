# yt-multiselect

Single-file userscript. `yt-multiselect.user.js` at repo root IS the product. No build, no deps.

## Settings live in the context menu ONLY

There is **no settings overlay, modal or floater**. Settings are `GM_registerMenuCommand` entries
that open native `prompt`/`alert` dialogs; the previous full-screen modal (`openSettings()`) was
deleted because it covered YouTube's UI and collided with other scripts.

This is why the script now declares grants instead of `@grant none`:

```
@grant GM_getValue   @grant GM_setValue   @grant GM_registerMenuCommand
```

Settings are written to **both** `GM_setValue` (so ScriptCat cloud sync carries them across
browsers) and `localStorage` (the pre-3.2.0 key `ytms`, kept as a migration fallback). Do not move
them back to `localStorage` only — that breaks sync.

## Removal is owned here

Bulk playlist removal lives in this script and nowhere else. `⋮ → Select unavailable / duplicates`
selects dead and duplicate rows; `⋮ → Remove from this playlist` deletes them.
`yt-toolkit-userscript` used to duplicate that path and its removal code was deleted. If a new
feature needs to delete videos, add it **here**.

## Implementation constraints

- **API over UI.** Reach for `youtubei/v1/*` before simulating clicks. Clicking a menu that a
  designer may reorder next month is the fallback, never the first choice.
- **Documented surfaces over internals.** `getAvailableQualityLevels()` is stable;
  reaching into a minified player field is not.
- **Batch and de-duplicate.** Never send the same request twice for one user action. Resolve
  once, memoise, then write.
- **Pace writes.** Anything that mutates account state gets staggered, jittered requests with
  bounded concurrency. A burst is indistinguishable from abuse.
- **Resolve before writing.** Show the user exactly what will change, then change it.
- **Say what actually failed.** Report `failed` / `unresolved` counts separately from success.
  Never let a partial failure read as a clean run.

### When refactoring existing code to meet this bar

Do it, but keep the diff reviewable: change one concern at a time, keep the public behaviour
identical unless the behaviour itself was the bug, and re-verify with the live test procedure
below before claiming it works. "I rewrote it to be better" without a re-test is not a fix.

## Method (best method — do not revert to UI clicking)
YouTube **InnerTube API** (`youtubei/v1/*`) using the page's signed-in session (SAPISIDHASH auth header from the SAPISID cookie).
- Enumerate: `search` (search pages) or `browse` (feeds; playlists via `browseId:"VL"+listId`), following `continuationCommand.token`.
- Edit: `browse/edit_playlist` with `ACTION_ADD_VIDEO`/`ACTION_REMOVE_VIDEO_BY_VIDEO_ID` (batched 50). Watch Later = playlistId `WL`.
- Resolve video → channel: `next` with `{videoId}`, then walk the response for
  `subscribeButton.subscribeButtonRenderer` (gives `channelId` **and** `subscribed` in one call).
  Do not add a second `player` round trip.
- Subscribe: `subscription/subscribe` with `{channelIds:[...]}`. `subscription/unsubscribe` is the inverse.
  **Always de-duplicate channel ids first** — one search page routinely holds several videos per creator.

### Learned the hard way

- The `subscribed` flag returned by `next` is **cached server-side and lags by minutes**. Treat it
  as a hint for the confirmation summary, never as a gate: filtering writes on it silently skips
  channels the user selected. Subscribing twice is idempotent; skipping is not recoverable.
- Verify a subscribe happened on the **channel page** (`#subscribe-button` text), not by re-reading
  `next` — the cached read will tell you it failed when it actually succeeded.
- `subscription/subscribe` returns HTTP 200 with an `actions` array whether or not it took effect.
  Status code alone is not evidence.

## Rules
- One file, zero deps. Bump `@version`; keep `@updateURL`/`@downloadURL` on raw `main`.
- Grants are intentional: `GM_getValue`, `GM_setValue`, `GM_registerMenuCommand`. Do not remove them —
  the settings surface depends on the menu command.
- The action bar is `bottom-center` / `bottom-right`. `bottom-left` belongs to `yt-toolkit-userscript`;
  verify no overlap before moving it.
- Act only on the signed-in user's own account. Confirm destructive ops.
- Keep catching all video types in `collect()`: `*VideoRenderer.videoId`, `lockupViewModel.contentId` (new playlist items), `reelWatchEndpoint.videoId` (Shorts).

## Install docs
Shared guide: https://github.com/chirag127/userscript-install-guide — link it, never duplicate install steps.

## Test
Install the reviewed artifact through the normal approval flow, open a search/playlist page, click ☑ Multiselect. Verify writes on a throwaway playlist first.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check yt-multiselect.user.js` from this repository. This checks syntax, not installed or live-site behavior.
