# parrot_pipelines.planogram.stages.identify

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-pipelines/src/parrot_pipelines/planogram/stages/identify.py)

Shared stage 2: OCR, configured identification, and neutral rule evidence.

## Alias `CycleContext`

Re-exported from [`parrot_pipelines.planogram.contracts.CycleContext`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `IdentificationResult`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentificationResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `IdentifyStrategy`

Re-exported from [`parrot_pipelines.planogram.contracts.IdentifyStrategy`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `PerceptionResult`

Re-exported from [`parrot_pipelines.planogram.contracts.PerceptionResult`](API-Reference-parrot_pipelines.planogram.contracts).

## Alias `collect_rule_evidence`

Re-exported from [`parrot_pipelines.planogram.identification.evidence.collect_rule_evidence`](API-Reference-parrot_pipelines.planogram.identification.evidence).

## Alias `identify_full_image`

Re-exported from [`parrot_pipelines.planogram.identification.identify.identify_full_image`](API-Reference-parrot_pipelines.planogram.identification.identify).

## Function `identify_image`

Read OCR, dispatch the layout strategy, then attach neutral rule observations.

`identify_image(image: Image.Image, perception: PerceptionResult, ctx: CycleContext) -> IdentificationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |
| `perception` | `PerceptionResult` |  |  |
| `ctx` | `CycleContext` |  |  |

Returns: `IdentificationResult`

## Alias `identify_slots`

Re-exported from [`parrot_pipelines.planogram.identification.identify.identify_slots`](API-Reference-parrot_pipelines.planogram.identification.identify).

## Alias `identify_strips`

Re-exported from [`parrot_pipelines.planogram.identification.identify.identify_strips`](API-Reference-parrot_pipelines.planogram.identification.identify).

## Attribute `logger`

## Alias `read_target_text`

Re-exported from [`parrot_pipelines.planogram.identification.targets.read_target_text`](API-Reference-parrot_pipelines.planogram.identification.targets).

## Function `to_bgr`

Convert an untouched full-resolution PIL image to contiguous BGR pixels.

`to_bgr(image: Image.Image) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `Image.Image` |  |  |

Returns: `np.ndarray`
