# Documentation authoring

Pages in this section follow Gun Game's [Documentation authoring](../Gun%20Game/DOC_TEMPLATE.md) guide.

For this game also:

- Name the server module, the `Content` module, the assets folder and the input context in **At a glance**.
- Numbers on a page come from `Content`. When you change one there, search these pages for the old value.
- New packets go in [Packets](api/packets.md), new attributes in [Attributes](api/attributes.md).
- Each change adds a line to the [Changelog](CHANGELOG.md), and anything not checked in a playtest goes in
  [Next steps](NEXT_STEPS.md).
- Add each new page to `nav` in `mkdocs.yml` and to the [overview](index.md), then run `mkdocs build --strict`.
