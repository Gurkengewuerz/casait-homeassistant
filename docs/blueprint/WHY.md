# Why this blueprint, and not a capable agent plus the Home Assistant docs

A fair question, and it got sharper in late 2026: the Home Assistant developer documentation is now published in a
form built for language models, and an agent like Claude or Codex can read all of it. So why start from a template at
all?

The short answer: reading the documentation gives an agent **knowledge**. It does not give it **constraints**, a
decided architecture, or anything that fails when it gets something wrong. That is what this repository is.

This document is blueprint-only. It argues the template's own case, so it is written for whoever maintains or
evaluates the blueprint — not for the integration built from it. `initialize.sh` deletes it.

## What changed in late 2026

Three facts, because the rest of this document rests on them.

- **Home Assistant Core is closed to new integrations.** From the developer blog on 2026-12-01: "Starting today, we
  are no longer accepting new integrations into Home Assistant Core", and "New integrations only come into Core
  through our own curation." The reason given is volume: "The simple truth is we can't keep up." Core still gains
  integrations, but the 2026.12 release post says they are "hand-picked and curated by us".
  ([developer blog](https://contributors.home-assistant.io/blog/2026/12/01/new-integrations-go-to-the-marketplace/))
- **The Marketplace is where integrations now live, and it is growing far faster than Core ever did.** It has been
  built into Home Assistant since 2026.11, and each release post reports how many community integrations were added
  since the previous one.
  ([release post](https://www.home-assistant.io/blog/2026/12/02/release-202612/))
- **The Integration Quality Scale does not grade custom integrations.** Its rules are grouped in four tiers —
  Bronze, Silver, Gold and Platinum — each including the rules of the tiers below it
  ([rules index](https://contributors.home-assistant.io/core/quality-scale/rules/)). A Core integration records its
  status per rule in `quality_scale.yaml`, which hassfest validates
  ([the file](https://contributors.home-assistant.io/core/quality-scale/quality-scale-file/)). For a custom
  integration there is no tier at all: "The integration quality scale has no tiers for custom integrations, but its
  rules are still a good guide."
  ([Marketplace guide](https://contributors.home-assistant.io/marketplace/guides/integrations/))

Put together: the path that used to discipline a custom integration — build it, polish it, submit it to Core — is
gone. A custom integration is the destination now, and nobody grades it.

## What the Marketplace actually checks

It is worth being precise, because "it passed the Marketplace checks" sounds like a quality statement and is not one.

| Gate                             | What it checks                                                                            |
| -------------------------------- | ----------------------------------------------------------------------------------------- |
| `hacs/action` on every push      | A set of skippable checks on repository structure, releases and metadata                  |
| hassfest                         | Required for integrations: the manifest, translations and `services.yaml` are well formed |
| The Marketplace, at install time | Domain format, who owns the domain, the minimum Home Assistant version, download size     |
| Catalog review (`hacs/default`)  | Automated checks including brands, manifest, releases and lint                            |

([validation reference](https://contributors.home-assistant.io/marketplace/reference/validation/),
[catalog guide](https://contributors.home-assistant.io/marketplace/guides/catalog/))

Every one of these answers "can this be installed". None of them reads `quality_scale.yaml`, and none asks whether the
coordinator is sound, whether the unique IDs survive a firmware change, or whether a failed poll makes entities
unavailable at the right moment. The quality bar for a custom integration is whatever its author imposes on
themselves.

That is the gap this blueprint fills, and it is the only claim it needs to make.

## Why documentation is not the same as constraints

An agent can read the developer docs — [`llms.txt`](https://contributors.home-assistant.io/llms.txt) indexes a
Markdown copy of every page, with per-area `llms.txt` and `llms-full.txt` files. That is genuinely useful, and this
repository points agents at it rather than duplicating it. What it does not supply:

**A decided architecture.** The docs describe the available APIs; they do not choose. This repository has already
chosen: entities read `coordinator.data` and never reach past it, the package list is fixed, one entity class per
file, service actions register in `async_setup()`. An agent handed a blank repository and good documentation invents a
structure per session, and two sessions invent two.

**Gates that fail.** Documentation advises; `script/lint`, `script/type-check`, `script/hassfest`, `script/test` and
`script/architecture-check` exit non-zero. `script/architecture-check` rejects a hardcoded `name=` on an entity
description, a `device_trigger.py`, an unscoped `async_get_device()` — three things the docs mention somewhere and an
agent forgets under pressure.

**Rules that arrive at the moment of editing.** The files under `.agents/instructions/` load when an agent reads the
file they govern, not when someone remembers to look them up. A rule nobody reads is worth nothing, and the reliable
moment to deliver one is the moment the file is opened.

**Deprecation facts checked against the installed source, not against a blog post.** The docs follow Home Assistant's
development branch and can be ahead of the pinned version, so the installed source decides what the code may use —
that is a rule here, with a procedure behind it.

The cost of not having that last one is concrete. For 2026.12, the announcement of the renamed `Undefined` sentinel
and the beta behaviour together suggested that `isinstance(x, UndefinedType)` now raises `TypeError`. In the released
2026.12.0, `homeassistant/helpers/typing.py` carries a `_UndefinedTypeMeta` whose `__instancecheck__` keeps exactly
that working, and the `DeprecatedAlias` names 2027.12 as the removal. The break existed in 2026.12.0b2 and was
repaired before release. Several integrations raised their minimum Home Assistant version over it. An agent reading
announcements draws the wrong conclusion; an agent told to grep the installed source does not.

**A price tag on decisions that are expensive to reverse.** The docs explain what a unique ID is. They do not say that
choosing an IP address for one costs every user a registry migration later, that changing the shape of `entry.data`
needs `async_migrate_entry` and a `VERSION` bump, or that renaming an entity ID breaks automations the author cannot
see. The warn-first list in `AGENTS.md` and the decision records in `docs/development/decisions/` exist because those
costs are invisible at the moment the choice is made.

## The part the agent cannot bring with it

The argument above is about knowledge against constraints, and it is incomplete, because a gate can only fail if the
tool behind it exists — in the same version, in whatever place the work happens. That is the other half of this
repository, and it is the half a prompt cannot supply.

- **One pinned toolchain everywhere.** `mise.toml` fixes Python and every command-line tool the scripts use, and the
  same pins apply in the dev container, in CI, on a maintainer's machine and in an agent's cloud session. A finding
  that appears in one of those appears in all of them, which is what makes a gate worth arguing with.
- **Every gate is one command, and the command sets itself up.** Each `script/*` applies the tool environment itself
  rather than expecting the caller to have it, so "run the checks" is four commands an agent can be told once instead
  of a setup an agent has to reconstruct per session.
- **A running Home Assistant the agent can read.** `script/ha` reports config entries, entity states, diagnostics and
  the log, and walks a config flow, from the terminal. Without it an agent has to ask the developer to open the UI
  and read a value back — the slowest possible loop, and the one where a misremembered answer silently becomes a
  wrong fix.
- **Several Home Assistant versions side by side.** `script/ha-env` switches between the minimum the project
  promises, the latest release, the current beta and a pinned one, each with its own Python, fixtures and state. "Does
  this still work on the version we claim to support" becomes a command rather than a guess.
- **A session that sets itself up unattended.** The session-start hook installs the agent plugins and runs the
  bootstrap in the background, and reports its progress in a file an agent can wait on. A cloud session or a fresh
  worktree is therefore productive without anybody configuring it.

None of this is exotic, and that is the point: it is the work somebody has to do once per project, and an agent asked
to do it from scratch will do it differently each time and have nothing to check its own output with until it is
finished.

## When this blueprint is the wrong answer

It is a real template with real weight: a dev container, six `script/` gates, four agent configurations, a release
pipeline, a weekly sync. That is not free.

- ⚠️ **For one sensor reading one REST field**, the blueprint is more structure than the problem has. A single
  `sensor.py` with a coordinator is the honest answer, and the Quality Scale rules that matter can be read directly.
- ⚠️ **For an integration that will never be published**, most of what this repository automates — the catalog gates,
  the brands, the release ZIP, the changelog — never gets used.
- ⚠️ **For someone who wants to learn how a Home Assistant integration works**, the template answers questions before
  they are asked. Reading Core's own integrations teaches more.

The blueprint earns its weight when an integration is meant to be installed by other people, kept for years, and
worked on with agents.

## What this blueprint does not claim

- It is **not** affiliated with or endorsed by Home Assistant, the Open Home Foundation, HACS or the Marketplace.
- It does **not** confer a Quality Scale tier. There is no tier for custom integrations; the scale is used here as a
  yardstick a project holds itself to.
- It does **not** make an integration good. It makes a class of mistakes harder and some of them impossible, which is
  a different and smaller claim.
- It does **not** license autonomous contributions to Open Home Foundation repositories. Their AI policy is explicit —
  "Autonomous agents are not allowed" — and [`AI_POLICY.md`](../../AI_POLICY.md) carries that through.
  ([AI policy](https://contributors.home-assistant.io/start/ai-policy/))

## Sources

Everything quoted above, in one place, so a future reader can check whether it still holds:

- [New integrations go to the Marketplace](https://contributors.home-assistant.io/blog/2026/12/01/new-integrations-go-to-the-marketplace/) — 2026-12-01
- [Home Assistant 2026.12 release notes](https://www.home-assistant.io/blog/2026/12/02/release-202612/) — 2026-12-02
- [Integration Quality Scale rules](https://contributors.home-assistant.io/core/quality-scale/rules/)
- [The `quality_scale.yaml` file](https://contributors.home-assistant.io/core/quality-scale/quality-scale-file/)
- [Marketplace: custom integrations](https://contributors.home-assistant.io/marketplace/guides/integrations/)
- [Marketplace: validation](https://contributors.home-assistant.io/marketplace/reference/validation/)
- [Marketplace: the catalog](https://contributors.home-assistant.io/marketplace/guides/catalog/)
- [Open Home Foundation AI policy](https://contributors.home-assistant.io/start/ai-policy/)
- [`llms.txt` for the developer documentation](https://contributors.home-assistant.io/llms.txt)
