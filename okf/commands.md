---
type: Playbook
description: Commands to check and test the yt-multiselect userscript.
tags: [commands, testing]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check

```sh
node --check yt-multiselect.user.js && echo OK
```

Healthy output (verified 2026-12-07):

```text
OK
```

This checks syntax only, not live-site behavior.

## Live test (manual)

Install the script in ScriptCat or Tampermonkey. Open a YouTube search or playlist page. Click "☑ Multiselect". Test writes on a throwaway playlist first. Healthy result: the bar shows a status such as `✅ Added N to Watch Later.`
