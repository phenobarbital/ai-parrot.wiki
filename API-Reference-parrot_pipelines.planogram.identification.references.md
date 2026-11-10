# parrot_pipelines.planogram.identification.references

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/identification/references.py)

Per-run reference-image bank and expectation-free selection (FEAT-612, spec §2 Stage 2 / Module 3).

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](API-Reference-parrot_pipelines.planogram.contracts).

## Attribute `LABEL_FORMAT`

Type: `str`

## Alias `OcrReading`

Re-exported from [`parrot_pipelines.planogram.contracts.OcrReading`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ReferenceImage`

Re-exported from [`parrot_pipelines.planogram.contracts.ReferenceImage`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `ReferencePolicy`

Re-exported from [`parrot_pipelines.planogram.layout.ReferencePolicy`](API-Reference-parrot_pipelines.planogram.layout).

## Alias `encode_png`

Re-exported from [`parrot_pipelines.planogram.identification.vision.encode_png`](API-Reference-parrot_pipelines.planogram.identification.vision).

## Function `encode_reference_bytes`

Decode encoded image bytes and re-encode them as PNG.

`encode_reference_bytes(data: bytes) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `bytes` |  |  |

Returns: `bytes`

## Function `flatten_references`

Flatten catalogue entries in sorted-key and stable-list order.

`flatten_references(reference_images: Mapping[str, Any]) -> List[Tuple[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reference_images` | `Mapping[str, Any]` |  |  |

Returns: `List[Tuple[str, Any]]`

## Function `load_reference_bank`

Load and encode all valid references once, preserving stable flattened labels.

`load_reference_bank(reference_images: Mapping[str, Any], ctx: CycleContext) -> List[ReferenceImage]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reference_images` | `Mapping[str, Any]` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `List[ReferenceImage]`

## Attribute `logger`

## Function `reference_label`

Return an opaque, stable label for a one-based flattened index.

`reference_label(index: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | `int` |  |  |

Returns: `str`

## Function `select_references`

Select a stable capped subset using only current-call OCR readings.

`select_references(bank: Sequence[ReferenceImage], readings: Mapping[str, OcrReading], policy: ReferencePolicy) -> Tuple[List[ReferenceImage], List[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bank` | `Sequence[ReferenceImage]` |  |  |
| `readings` | `Mapping[str, OcrReading]` |  |  |
| `policy` | `ReferencePolicy` |  |  |

Returns: `Tuple[List[ReferenceImage], List[str]]`
