# parrot.outputs.a2ui.catalog.parrot.guide_examples

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/guide_examples.py)

Canonical A2UI examples: the agent sees them and the tests validate them (FEAT-950 D13).

Each ``surface`` is a full ``{"version": "v1.0", "createSurface": {...}}`` document with a
small ``dataModel``. ``requires`` lists the features that must be enabled for the example
to be offered to the agent; the deferred ones are fixtures that are validated with the flag
on and never printed while it is off.

## Attribute `EXAMPLES`

Type: `Final[dict[str, dict[str, Any]]]`
