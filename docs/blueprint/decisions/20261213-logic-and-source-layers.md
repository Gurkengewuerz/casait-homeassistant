---
id: 20261213-logic-and-source-layers
status: accepted
---

# Give Computation a Home-Assistant-Free Package, and Each Source an Adapter Behind One Interface

## Context

The package list assumed one shape: one client in `api/`, a coordinator that fetches through it, entities that read
the result. Two kinds of integration do not fit. One computes most of what it shows — periods, ratings, schedules,
cost splits — and that computation had no package of its own, so it landed in `coordinator/` or `utils/`, mixed with
Home Assistant code, tested only through a running instance, and impossible to move into a library without a rewrite.
The other reads the same kind of data from several interchangeable sources. `api/` has room for each raw client, but
not for what makes them interchangeable, and not for a source that is itself a Home Assistant integration, since
`api/` may not import `homeassistant`.

What drives the shape is moving code out later without restructuring first: Home Assistant Core accepts only
integrations whose communication with devices and services goes through a library on PyPI, and two integrations that
share computation want it in one package. Neither should be a requirement from the first day.

## Decision

- **`logic/`**, optional: the data model every source maps to, and every computation on it. No `homeassistant`
  import and no I/O. Tested without a Home Assistant fixture; its classes need no class prefix. Not `domain/`: in a
  path that already reads `custom_components/<domain>/`, the word means something else.
- **Sources**, once there are two or more: each raw client in `api/<source>/`, under the rules it has now; one
  adapter per source in `coordinator/sources/<source>.py`, translating that source into the `logic/` model and
  meeting one `Protocol` in `coordinator/sources/base.py`. The coordinator knows only the protocol. An adapter may
  use `hass`, so a source that is another integration — its action, its entities — is an adapter with no client.
- **One source per config entry.** The config flow's first step chooses it; each source brings its schema in
  `schemas/<source>.py` and its check in `validators/<source>.py`. Two sources are two entries; falling back from one
  to another is not part of this shape.

A single-source integration keeps the shape it had: no `coordinator/sources/`, and `logic/` only when it computes.

## Considered options

A top-level `sources/` package for the adapters: one more top-level package, while an adapter is the coordinator's
input, needs `hass` and is tested with it — it belongs beside the coordinator.

Computation as modules under `coordinator/`, as before: keeps the package list short, but couples pure logic to the
coordinator's package and its tests, and makes the coordinator the largest package in the integration.

A separate PyPI library from the start: the cleanest boundary, and for the client what Core requires, but a release
cycle and a `requirements` pin before the model has settled. A client in `api/` without `homeassistant`, and
computation in `logic/` under the same constraint, turn either into a move later.

Several sources per entry with fallback: robust against one source failing, but the coordinator would rank and merge
sources, and the unique ID, reauth and diagnostics would no longer belong to one source.

## Consequences

- The rules are in `AGENTS.md` › Integration Structure, `blueprint.logic`, `blueprint.coordinator`,
  `blueprint.config_flow` and `blueprint.python`; they carry no `Source:` line, because `initialize.sh` deletes this
  folder downstream.
- `script/architecture-check` rejects an import of `homeassistant`, or of the integration outside the package itself,
  under `logic/` and `api/`. An integration whose client imports Home Assistant or its `const.py` today gets a failing lint with the template-sync pull request that brings the check; a manual
  step says so.
- `AGENTS.md` is not synced: a manual step carries the package-list change downstream.
- An integration with one source pays nothing; one that adds a second source later moves its client's translation
  into an adapter.
