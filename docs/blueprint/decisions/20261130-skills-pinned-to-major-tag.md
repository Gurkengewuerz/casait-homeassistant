---
id: 20261130-skills-pinned-to-major-tag
status: accepted
supersedes: 20261123-optional-skills-as-plugins
---

# Pin the Agent Plugins to Their Major Tag

## Context

[The optional skills ship as plugins](20261123-optional-skills-as-plugins.md) from
[ha-custom-integration-skills](https://github.com/jpawlowski/ha-custom-integration-skills), pinned to one release tag.
Every fix there reached a project only through a Renovate pull request that raised the tag in four settings files,
plus a `script/haci-vendor` run for the rules copied into `.agents/instructions/`. A project that left that pull
request open kept working with skills already known to be wrong. A marketplace ref is exact; a version range like
npm's `^1` does not exist.

## Decision

The skills repository moves its major tag with every release, as GitHub Actions do, and from 1.0.0 the blueprint pins
that tag, `v1`, in the same four files. Everything else from the earlier record stands: one plugin per unit a developer
turns off, `.claude/settings.json` the one source of the pin, `script/setup/agent-plugins` checking the four agree.

Since the name `v1` stays the same when it moves, the commit decides. The session-start hook compares the commit `v1`
points at with the installed marketplace and updates the plugins in the background. `script/haci-vendor` resolves `v1`
to the release on that commit and names it in the marker. A weekly workflow opens a pull request when the copied rules
fall behind, and Renovate proposes only the next major tag.

## Consequences

- A new skill release reaches every project with no pull request, so a breaking one has to be `v2`.
- The rules in `.agents/instructions/` can trail the installed skills by up to a week; the hook says so meanwhile.
- The hook asks GitHub for the tags at a local session start, once per ten minutes, and waits at most five seconds.
- A pull request the workflow opens with the default token starts no checks until it is closed and reopened.
