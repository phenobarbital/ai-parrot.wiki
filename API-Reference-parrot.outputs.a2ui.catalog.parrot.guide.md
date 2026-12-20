# parrot.outputs.a2ui.catalog.parrot.guide

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/outputs/a2ui/catalog/parrot/guide.py)

Agent guide for the Parrot A2UI catalog (FEAT-950, Module 4).

:func:`build_guide` composes the guide from the phase functions on **every call**: there is no
guide constant and nothing is cached, so a test (or the gate-opening task) that flips
``ENABLED_FEATURES`` sees the guide change with the schema, the validator and the artifact.
It never offers a reaction, event, prop or group depth the renderer does not ship; the only
mention of an unavailable capability is the separately labelled diagnostic section.

## Attribute `GUIDE_MAX_CHARS`

Type: `Final[int]`

## Function `build_guide`

Compose the Parrot catalog guide from the phase functions (no constant, no cache).

`build_guide(enabled: frozenset[str] | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `frozenset[str] \| None` | `None` | Features to build the guide for. ``None`` (the default) reads the current ``ENABLED_FEATURES`` of :mod:`parrot.outputs.a2ui.catalog.parrot._interactions`. |

Returns: `str` — The guide text; at most :data:`GUIDE_MAX_CHARS` characters in every phase. With the gate closed it holds no interaction section and no diagnostic.
