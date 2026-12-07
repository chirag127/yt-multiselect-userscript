---
type: Reference
description: Design decisions recorded in AGENTS.md and the source of yt-multiselect.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Settings live only in the userscript menu (`GM_registerMenuCommand`). The old full-screen modal was removed because it covered YouTube's UI.
- Settings are saved to GM storage for ScriptCat cloud sync, and to `localStorage` as a migration fallback.
- Bulk playlist removal is owned by this script only, not `yt-toolkit-userscript`.
- Use the InnerTube API, not simulated clicks.
- The `subscribed` flag from `next` lags; it is a hint, never a gate.
- The action bar uses `bottom-center` or `bottom-right`. `bottom-left` belongs to `yt-toolkit-userscript`.
- Not interested uses only the card's own feedback token; none is guessed from a video ID.
