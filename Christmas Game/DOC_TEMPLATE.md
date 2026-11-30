# Documentation authoring

Pages in this section follow Gun Game's [Documentation authoring](../Gun%20Game/DOC_TEMPLATE.md) guide: a status
note, an **At a glance** table, how it works, examples with **Runs on:**, how to verify, and limits.

For this game also:

- Name the module, the `Content.TreeLot` tuning and the action names a feature uses in **At a glance**.
- Every new action goes in [Packets and actions](api/packets.md); every new character or part attribute in
  [Attributes](api/attributes.md).
- Each change adds a line to the [Changelog](CHANGELOG.md), and anything not checked in a playtest goes in
  [Next steps](NEXT_STEPS.md).
- Add each new page to `nav` in `mkdocs.yml` and to the [overview](index.md), then run `mkdocs build --strict`.
