> Maintained in [chirag127/yt-multiselect-userscript](https://github.com/chirag127/yt-multiselect-userscript). [Install](https://raw.githubusercontent.com/chirag127/yt-multiselect-userscript/main/yt-multiselect.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# ☑ YouTube Multiselect (API)

One button on **any** YouTube page (search, subscriptions, playlist, home) → load **ALL** results (incl. Shorts) via YouTube's InnerTube API and bulk **add to Watch Later / add to playlist / remove / export** — no per-video clicking, no scrolling.

## Install
First read the shared **[userscript install guide](https://github.com/chirag127/userscript-install-guide)** (how to set up ScriptCat/Tampermonkey). Then click:
**[Install yt-multiselect.user.js](https://raw.githubusercontent.com/chirag127/yt-multiselect-userscript/main/yt-multiselect.user.js)**

## Use
Click **☑ Multiselect** (bottom-right) → pick an action (hover for titles):
🔢 count · ⏳ Watch Later · ➕ playlist (paste ID/URL) · 🗑️ remove (playlist pages) · 📋 copy URLs · 💾 CSV · 🧾 JSON.

Actions apply to your **selected** videos. Use **Select all loaded** to select the current cards, or **Load entire page** to scroll and load more first. Uses your signed-in session; touches only your own account.

### Mark selected videos as Not interested

1. Click **☑ Multiselect**, then tick videos or choose **Select all loaded**.
2. Open **⋮ → Not interested in selected**.
3. Review the available-video count and confirm (when confirmation is enabled).

The script submits each recommendation's own **Not interested** feedback token with paced requests. It hides and deselects cards only after YouTube confirms that the feedback was processed. Failed, unconfirmed, and unresolved items stay selected; the final summary reports each count. Concurrent runs are blocked and navigation stops remaining requests.

This works where YouTube supplies that action, typically Home recommendations. Videos on other surfaces may be unavailable. The resolver recognizes the exact English menu label or YouTube's `NOT_INTERESTED` icon; unknown localized menu variants are skipped. **Don't recommend channel** is a separate action and is never substituted. No feedback token is guessed from a video ID.

## Settings — in the script menu, never on the page

There is **no settings overlay**. Open the ScriptCat popup (or the extension right-click menu), find
*YouTube Multiselect (API)*, and use:

| Entry | Effect |
|---|---|
| `Settings: action bar position…` | `bottom-center` or `bottom-right` (`bottom-left` is reserved for the YouTube Toolkit) |
| `Confirm before destructive actions: ON/OFF` | Toggles the confirm prompt; label shows current state |
| `Settings: show current setup` | Prints current settings |
| `About & links` | Author links |

Settings are stored via `GM_setValue`, so ScriptCat's cloud sync carries them across browsers.
The previous full-screen modal was removed on purpose — it overlapped YouTube's UI and other
scripts.

## This script owns removal

Bulk **removal** from a playlist lives here and nowhere else. `⋮ → Select unavailable / duplicates`
marks dead and duplicate rows, then `⋮ → Remove from this playlist` deletes them.
`yt-toolkit-userscript` detects the same rows but cannot delete them, so there is exactly one code
path that removes videos.

## License
[MIT](LICENSE) © 2026 chirag127

## Development

- Product: `yt-multiselect.user.js` (single file, no build, no deps).
- Syntax check: `node --check yt-multiselect.user.js`.
- Live test: install, open a search or playlist page, click **☑ Multiselect**, test writes on a throwaway playlist.

## Project layout

| Path | Purpose |
|---|---|
| `yt-multiselect.user.js` | The userscript |
| `AGENTS.md` | Agent rules and API notes |
| `okf/` | Knowledge bundle (architecture, commands, decisions) |
| `LICENSE` | MIT |
