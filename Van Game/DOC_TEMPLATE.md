# Documentation authoring

Pages in this section follow Gun Game's [Documentation authoring](../Gun%20Game/DOC_TEMPLATE.md) guide: an **At a glance**
table, how it works, examples with **Runs on:**, how to verify, and limits.

For this game also:

- Name the modules and the `Content` module a feature is tuned in, in **At a glance**.
- A new event or service function goes in the [API](api/index.md); anything a client can ask for goes in
  [Security](SECURITY.md).
- Each change adds a line to the [Changelog](CHANGELOG.md). Anything not checked in a playtest goes in
  [Next steps](NEXT_STEPS.md).
- Add each new page to `nav` in `mkdocs.yml` and to the [overview](index.md), then run `mkdocs build --strict`.
