---
name: authentication-oauth
description: Diagnose OAuth and sign-in flows while protecting credentials and respecting provider security.
---

# Authentication & OAuth

## Procedure
1. Identify the identity provider, client application, redirect URI, and exact failure stage.
2. Check redirect URI consistency, HTTPS requirements, app registration status, requested scopes, and consent state.
3. Check whether the user is signed into the intended account.
4. Inspect error codes and redacted logs; never request passwords or one-time codes.
5. Verify token expiry and refresh behavior through supported SDKs or provider APIs.
6. Ask the user to complete any interactive login, consent, MFA, or human-verification step.
7. Test the callback and report the outcome.

## Security
- Never ask the user to paste passwords, MFA codes, access tokens, refresh tokens, or cookies into chat.
- Store secrets only in the approved secret manager or environment configuration.
- Request least-privilege scopes.
- Do not disable MFA or weaken provider security settings to make automation work.

