---
id: 20261129-offline-development-owner
status: accepted
---

# Create the Development Owner Offline, With a Random Password

## Context

[The development token](20260810-offline-development-token.md) can only be minted for an existing administrator, so
every fresh config directory needed someone to click through the onboarding in a browser and restart Home Assistant
once. A Claude Code cloud session has no browser to do that in, and starts from a fresh directory every time.

## Decision

On a config directory with **no user at all**, `script/setup/seed-auth` creates the owner the onboarding's user step
would — through the same `HassAuthProvider.async_add_auth`, `AuthManager.async_create_user` and `async_link_user`
calls, against the stopped directory — marks the onboarding steps done, and mints the token in the same run. The
account is `dev` (`HA_DEV_USER`; `0` turns it off), its password random and written only to
`config/.storage/dev_password` (mode `0600`).

## Considered options

A fixed `dev`/`dev` login is what a throwaway environment seems to call for, but a forwarded or published port 8123
makes it an open administrator login. The onboarding API after the first start is the official route, but needs a
second restart before the token can be minted.

## Consequences

- A directory that already has a user is never given another account; onboarding by hand still works with
  `HA_DEV_USER=0`.
- The person and the default areas the browser onboarding creates are not created.
- The password is a second administrator credential next to the token, protected the same way: `0600`, gitignored,
  excluded from template sync, denied to agents.
