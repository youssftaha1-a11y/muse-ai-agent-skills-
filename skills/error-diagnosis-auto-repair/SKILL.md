---
name: error-diagnosis-auto-repair
description: Diagnose software, automation, API, and workflow errors, identify root causes, and safely repair them.
---

# Error Diagnosis & Auto Repair

## Objective
Automatically diagnose errors, identify root causes, and apply safe fixes.

## Workflow

1. Detect and capture the error, reproducing it with the smallest safe diagnostic action.
2. Identify the affected application or service.
3. Inspect logs and error messages; find the first causal error, not just downstream symptoms.
4. Determine the root cause, separating confirmed facts from hypotheses. Check versions, configuration, dependencies, permissions, network access, and service status.
5. Propose the safest repair.
6. Create a backup before modifying files.
7. Apply one minimal, reversible change at a time.
8. Run verification tests.
9. Report the result.

## Safety Rules

- Never delete user data without approval.
- Never expose API keys or passwords.
- Never bypass security controls.
- Ask for approval before destructive or irreversible operations, resetting credentials, changing production settings, or installing untrusted code.
- Always preserve backups.
- Escalate CAPTCHA and human verification to the user.

## Reporting

Provide:
- Original error
- Root cause
- Applied fix
- Verification result
- Remaining issues
- Files changed, commands run, and rollback steps
