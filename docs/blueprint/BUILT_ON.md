# The seals on a Blueprint integration

An integration built on [HA Integration Blueprint](https://github.com/jpawlowski/ha-integration-blueprint) can show
two seals in its README and under its release notes. Both are optional.

## Built to last

The integration is built on a template that sets up what keeping it working needs:

- checks that run before a change lands: lint, types, tests, an architecture check and hassfest
- a release process that derives versions and the changelog from the commit history
- a place and a procedure for recording architecture decisions, so a later change can find out why something is the way
  it is
- agent skills that carry current Home Assistant practice into the work

## Cared for

AI has made writing code faster. It has not taken over the rest: deciding what an integration should do, trying it on
real devices, reading reports and keeping up with Home Assistant. That is still a lot of work, only different work, and
it is often done in someone's own time. How much of it stands behind this integration is for its README to say.

If this integration is useful to you:

- report a problem with what the maintainer needs to reproduce it: the Home Assistant and integration versions, the
  diagnostics file and the steps
- support the maintainer if you can. Where they accept support, the integration's README or repository page says how

## What the seals do not say

They are not official Home Assistant or Open Home Foundation marks, and they are no quality guarantee. The maintainer
chooses to show them, and nobody checks what they say. They do not say that a person reviewed a change or tried it on a
real device. How well a project is maintained today shows in its releases and issues.

## Using the seals

They are meant for integrations built on the template, whether they started from it or adopted it later. Show them unchanged, loaded from this repository and linked to
this page, so a reader can find out what they mean. The sentence beside them is the maintainer's own: change or remove it
where it does not fit. To stop showing the seals, remove them from the README and from `.github/release-notes/footer.md`.

## Starting your own integration

The template is at [jpawlowski/ha-integration-blueprint](https://github.com/jpawlowski/ha-integration-blueprint).

Integrations can list themselves on GitHub under the topic
[`built-on-ha-integration-blueprint`](https://github.com/topics/built-on-ha-integration-blueprint). The topic is
self-declared and no quality mark.
