---
name: captcha-detection
description: Detect CAPTCHA or anti-bot checkpoints and route the workflow to a safe human handoff.
---

# CAPTCHA Detection

## Detection signals
Look for visible text or UI indicating CAPTCHA, reCAPTCHA, hCaptcha, "Verify you are human", bot checks, challenge pages, or access denied due to automated traffic.

## Response
1. Classify the page as a verification checkpoint.
2. Stop automated clicks, typing, screenshot-based solving, and challenge interaction.
3. Tell the user which site is requesting verification and what action they should take manually.
4. After user confirmation, continue only if the site returns to its ordinary authenticated workflow.

## Do not
- Solve or bypass challenges.
- Use CAPTCHA-solving services.
- Spoof browser fingerprints or rotate IPs to evade detection.
- Repeatedly retry in a way that may trigger additional security controls.

