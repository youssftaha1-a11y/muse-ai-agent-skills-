---
name: repository-management
description: Manage Git repositories safely, including inspection, branching, commits, and documentation.
---

# Repository Management

## Procedure
1. Inspect repository state before editing: `git status --short --branch`.
2. Read project instructions and existing conventions.
3. Make changes only within the requested scope.
4. Do not overwrite or discard uncommitted user work.
5. Run relevant tests, linting, and formatting checks.
6. Review the diff for secrets, generated files, unrelated changes, and accidental deletions.
7. Commit only when explicitly authorized; push only when explicitly authorized.
8. Report changed files, tests, and any actions requiring user approval.

## Security
- Never commit `.env`, credentials, private keys, tokens, or personal data.
- Use `.gitignore` for local secrets and generated artifacts.
- Do not change repository visibility, branch protection, collaborators, or permissions without approval.

