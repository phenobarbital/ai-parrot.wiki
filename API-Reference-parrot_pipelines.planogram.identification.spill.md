# parrot_pipelines.planogram.identification.spill

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/identification/spill.py)

Post-identify guard against a neighbouring product spilling into an adjacent slot area.

## Alias `Identification`

Re-exported from [`parrot_pipelines.planogram.contracts.Identification`](API-Reference-parrot_pipelines.planogram.contracts).

## Attribute `SPILL_EVIDENCE`

Type: `str`

## Alias `Slot`

Re-exported from [`parrot_pipelines.planogram.contracts.Slot`](API-Reference-parrot_pipelines.planogram.contracts).

## Attribute `logger`

## Function `suppress_neighbour_spill`

Mark brand-only slot readings that merely repeat an adjacent, better-read slot as uncertain.

Slot areas are bounded by the midpoints between price tags, so a wide or offset package over one
tag often reaches into the neighbouring slot area: the model then reports that empty slot as
occupied by the same brand without being able to read a product code. Such a reading is turned
``uncertain`` (never ``empty``: emptiness is not proven) when an adjacent slot of the same row is
occupied by the same brand, carries richer identity, and the suspect read nothing of its own.

`suppress_neighbour_spill(identifications: Sequence[Identification], slots: Sequence[Slot]) -> List[Identification]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identifications` | `Sequence[Identification]` |  | Identifications of ONE image (slot ids as ``shape_id``). |
| `slots` | `Sequence[Slot]` |  | The slots of that image. |

Returns: `List[Identification]` — The identifications in their original order, suspects replaced by uncertain copies.
