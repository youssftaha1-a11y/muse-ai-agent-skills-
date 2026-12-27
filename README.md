# Muse AI Agent Skills

A collection of practical skills for Muse AI and other agents that support the Agent Skills `SKILL.md` convention: browser automation, GitHub troubleshooting, human verification handling, CAPTCHA detection, OAuth authentication, error diagnosis and repair, and repository management.

## Skills

| Skill | Description |
|---|---|
| [`browser-automation`](skills/browser-automation/SKILL.md) | Browser workflows with user-visible checkpoints |
| [`github-troubleshooting`](skills/github-troubleshooting/SKILL.md) | GitHub, Git, and authentication problems |
| [`human-verification`](skills/human-verification/SKILL.md) | Handing human-only checkpoints to the user |
| [`captcha-detection`](skills/captcha-detection/SKILL.md) | Detecting CAPTCHA and anti-bot pages |
| [`authentication-oauth`](skills/authentication-oauth/SKILL.md) | OAuth and sign-in flow diagnosis |
| [`error-diagnosis-auto-repair`](skills/error-diagnosis-auto-repair/SKILL.md) | Root-cause analysis and reversible repairs |
| [`repository-management`](skills/repository-management/SKILL.md) | Safe inspection, branching, and commits |

## Install

Copy the folders under `skills/` into the skills directory configured for your agent. Keep each folder name and its `SKILL.md` file together. Restart or reload the agent's skill index, then ask it to list the installed skills.

The exact install path depends on your Muse AI setup; check the agent's configured skills directory first.

## Safety

These skills support legitimate troubleshooting and automation. They do not bypass CAPTCHA, human verification, MFA, OAuth consent, access controls, or anti-bot protections. Human-only checkpoints must be completed by the user.
