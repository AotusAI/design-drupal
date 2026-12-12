# design-drupal

The Drupal design adapter as a plugin. It is the same adapter that ships built in to the IDE, the Code Agent and the CLI (generated from it by `scripts/build-design-adapter-plugins.mjs`). Install it to get adapter updates before the next app release: when both are present, the higher version wins and Design Mode shows "(plugin: design-drupal)".

## What it contains

- `adapter/drupal.json`: detection rules, the dev server, click-to-source mappings, styling and token sinks, promote targets and the production strip check.
- `skills/drupal-design/SKILL.md`: the stack's edit rules, given to the agent for Design Mode edits.
- `fixtures/drupal/fixture.json`: the fixture `aotus plugin test` checks the adapter against, with its project, rendered pages and production output inlined as text maps (the package carries no stack source files).

## Helpers

This adapter needs no helper: clicks resolve through the framework's own dev information or the source search.

## Test

```sh
aotus plugin test catalog/plugins/design-drupal
```

It runs nothing by default. `--run` and `--run-build` start the dev server or the build in a copy of the fixture, for an installed, trusted plugin only.
