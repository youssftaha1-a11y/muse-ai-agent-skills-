---
name: github-troubleshooting
description: Diagnose GitHub repository, Git, web, and authentication problems using supported workflows.
---

# GitHub Troubleshooting

## Procedure
1. Capture the exact error text, URL, timestamp, and the action that triggered it.
2. Determine whether the issue is browser-side, Git client-side, network-side, permission-related, or GitHub service-side.
3. Check repository visibility, account access, organization policy, and token scopes without displaying secrets.
4. Inspect Git remote URLs and branch/status information using read-only commands first.
5. Check GitHub Status when an outage is plausible.
6. Propose the smallest reversible fix; back up or preserve local changes.
7. Re-test and provide root cause, changes, and remaining blockers.

## Safe commands
- `git status --short --branch`
- `git remote -v`
- `git branch --show-current`
- `git log -5 --oneline`

Do not print credentials embedded in remote URLs. Redact tokens and private data from logs.

