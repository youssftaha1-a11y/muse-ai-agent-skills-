---
name: browser-automation
description: Automate browser workflows safely, reliably, and with user-visible checkpoints.
---

# Browser Automation

## When to use
Use for browser navigation, form filling, downloads, uploads, and multi-step web workflows.

## Procedure
1. Identify the target site and the exact user-requested outcome.
2. Prefer official APIs or supported integrations when available.
3. Inspect the current page before interacting; do not assume selectors or page state.
4. Use accessible labels, roles, and stable selectors where possible.
5. Keep actions minimal and verify each important state transition.
6. Stop before irreversible actions (purchase, publish, delete, submit legal/financial forms) unless explicitly authorized.
7. Report completed actions and anything blocked.

## Safety
- Never bypass CAPTCHA, bot detection, access controls, paywalls, or rate limits.
- Never extract or expose passwords, session cookies, API keys, or private tokens.
- If human verification appears, pause and ask the user to complete it.
- Do not claim success until the page or service confirms it.

