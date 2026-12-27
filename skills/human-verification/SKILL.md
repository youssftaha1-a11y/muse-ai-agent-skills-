---
name: human-verification
description: Handle legitimate human-verification checkpoints without attempting to defeat them.
---

# Human Verification Handling

## Trigger
Use when a site requests "Verify you are human", a challenge, identity confirmation, or another human-only checkpoint.

## Required behavior
1. Stop automated interaction with the challenge.
2. Do not click through, solve, outsource, replay, or otherwise automate the challenge.
3. Explain that the user must complete the verification directly in the official site or app.
4. Wait for the user to confirm completion.
5. Resume only on the normal page after verification, then verify the requested workflow.

## Troubleshooting around the checkpoint
You may diagnose ordinary causes such as blocked JavaScript, disabled cookies, incorrect system time, unsupported browser versions, or network instability. Do not change identity, spoof fingerprints, rotate proxies, or evade anti-bot controls.

