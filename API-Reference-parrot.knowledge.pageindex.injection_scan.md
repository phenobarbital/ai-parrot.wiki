# parrot.knowledge.pageindex.injection_scan

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/injection_scan.py)

Import-time prompt-injection scoring of PageIndex segments (FEAT-840).

## Alias `InjectionMark`

Re-exported from [`parrot.knowledge.pageindex.segments.InjectionMark`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `InjectionScoringEngine`

Re-exported from [`parrot.security.prompt_injection.InjectionScoringEngine`](API-Reference-parrot.security.prompt_injection).

## Alias `PromptInjectionDetector`

Re-exported from [`parrot.security.prompt_injection.PromptInjectionDetector`](API-Reference-parrot.security.prompt_injection).

## Class `ScanReport`

Outcome of one document scan.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `scored_by` | `str` |  |  |
| `scanned` | `int` |  |  |
| `suspects` | `int` |  |  |
| `flagged` | `int` |  |  |

## Alias `Segment`

Re-exported from [`parrot.knowledge.pageindex.segments.Segment`](API-Reference-parrot.knowledge.pageindex.segments).

## Alias `ThreatLevel`

Re-exported from [`parrot.security.prompt_injection.ThreatLevel`](API-Reference-parrot.security.prompt_injection).

## Attribute `logger`

## Function `scan_segments`

Flag suspicious segments in place: regex on all, the ML engine only on regex suspects.

Never raises because of the engine; text is never modified.

`scan_segments(segments: list[Segment], *, detector: PromptInjectionDetector, engine: Optional[InjectionScoringEngine], threshold: float = 0.98, concurrency: int = 4) -> ScanReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `segments` | `list[Segment]` |  |  |
| `detector` | `PromptInjectionDetector` |  |  |
| `engine` | `Optional[InjectionScoringEngine]` |  |  |
| `threshold` | `float` | `0.98` |  |
| `concurrency` | `int` | `4` |  |

Returns: `ScanReport`
