---
id: 20261208-show-dev-login-on-start
status: accepted
---

# Show the Development Login When `script/develop` Starts

## Context

[The development owner](20261129-offline-development-owner.md) gets a random password that only exists in
`config/.storage/dev_password`, a file agents may not read. Signing in to the UI therefore meant opening that file
first, on every fresh config directory.

## Decision

`script/develop` prints the account and its password before it starts Home Assistant, as "UI login as first created".
It stays silent when stdout is not a terminal, when `AI_AGENT` or `CLAUDECODE` marks the caller as an agent, and when
there is no `dev_password`. Keeping the password from agents is best effort, and the developer accepted that.

## Consequences

- This narrows one consequence of the record above. The password is still stored only in `dev_password`, but it is
  no longer "protected the same way" as the token: an agent without those two variables on a terminal, or one that can
  read the developer's terminal, sees it. The token still never appears in output.
- A new agent marker belongs in `ha_actor` in `script/.lib/output.sh`, which now also decides this.
- The line shows the password as first created and the first user of the auth store. After a password change or a
  deleted account in the UI it is wrong, because nothing updates `dev_password`.
- `blueprint-dev-instance` tells agents never to read or quote the login from the developer's terminal.

## Considered options

Printing nothing and pointing to the file keeps the old guarantee but sends the developer to the file again. A
`--show-login` option on `seed-auth` would keep the password out of every start, at the price of one more command to
remember.
