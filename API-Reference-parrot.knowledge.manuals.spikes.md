# parrot.knowledge.manuals.spikes

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/manuals/spikes.py)

Spike harness for FEAT-601's validation gate (M0 / AC1).

Measures figure pairing, video alignment, tip survival and media delivery
over an owner-supplied corpus and writes one JSON report per run.

Running these spikes against the real owner-supplied corpus (and signing off
AC1 on the resulting numbers) is a human-in-the-loop step — this module only
builds the repeatable, testable measurement harness (spec §3 Module 0).

## Alias `AnswerRecord`

Re-exported from [`parrot.knowledge.manuals.catalog.AnswerRecord`](API-Reference-parrot.knowledge.manuals.catalog).

## Attribute `CHANNEL_SENDERS`

Type: `dict[str, ChannelSender]`

## Alias `CatalogConflictError`

Re-exported from [`parrot.knowledge.manuals.catalog.CatalogConflictError`](API-Reference-parrot.knowledge.manuals.catalog).

## Attribute `ChannelSender`

## Alias `JudgementLog`

Re-exported from [`parrot.knowledge.manuals.video.JudgementLog`](API-Reference-parrot.knowledge.manuals.video).

## Alias `ManualCard`

Re-exported from [`parrot.knowledge.manuals.models.ManualCard`](API-Reference-parrot.knowledge.manuals.models).

## Alias `ManualCatalogStore`

Re-exported from [`parrot.knowledge.manuals.catalog.ManualCatalogStore`](API-Reference-parrot.knowledge.manuals.catalog).

## Alias `ManualGraphLoader`

Re-exported from [`parrot.knowledge.manuals.graph_loader.ManualGraphLoader`](API-Reference-parrot.knowledge.manuals.graph_loader).

## Alias `ManualLibrary`

Re-exported from [`parrot.knowledge.manuals.library.ManualLibrary`](API-Reference-parrot.knowledge.manuals.library).

## Alias `ManualVersion`

Re-exported from [`parrot.knowledge.manuals.models.ManualVersion`](API-Reference-parrot.knowledge.manuals.models).

## Alias `ProcedureAnswer`

Re-exported from [`parrot.knowledge.manuals.models.ProcedureAnswer`](API-Reference-parrot.knowledge.manuals.models).

## Alias `PublicationRecord`

Re-exported from [`parrot.knowledge.manuals.catalog.PublicationRecord`](API-Reference-parrot.knowledge.manuals.catalog).

## Attribute `REPORT_ROOT`

## Attribute `REQUIRED_MEDIA_CHANNELS`

Type: `tuple[str, ...]`

## Attribute `SPIKE_CORPUS_ENV`

## Class `SpikeReport`

One spike's measured numbers, thresholds and pass/fail; serialised under artifacts/logs/.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `Literal['figures', 'media', 'video', 'tips']` |  |  |
| `measurements` | `dict[str, float]` |  |  |
| `thresholds` | `dict[str, float]` |  |  |
| `passed` | `bool` |  |  |
| `notes` | `list[str]` |  |  |

## Alias `Step`

Re-exported from [`parrot.knowledge.manuals.models.Step`](API-Reference-parrot.knowledge.manuals.models).

## Attribute `THRESHOLDS`

Type: `dict[str, dict[str, float]]`

## Alias `UpsertResult`

Re-exported from [`parrot.knowledge.manuals.catalog.UpsertResult`](API-Reference-parrot.knowledge.manuals.catalog).

## Alias `add_tip`

Re-exported from [`parrot.knowledge.manuals.tips.add_tip`](API-Reference-parrot.knowledge.manuals.tips).

## Alias `align_video`

Re-exported from [`parrot.knowledge.manuals.video.align_video`](API-Reference-parrot.knowledge.manuals.video).

## Function `corpus_dir_from_env`

Resolve MANUALS_SPIKE_CORPUS; missing/nonexistent ⇒ FileNotFoundError with a clear hint.

`corpus_dir_from_env() -> Path`

Returns: `Path`

## Attribute `logger`

## Alias `manual_snapshot_payload`

Re-exported from [`parrot.knowledge.manuals.models.manual_snapshot_payload`](API-Reference-parrot.knowledge.manuals.models).

## Alias `queue_entries_for`

Re-exported from [`parrot.knowledge.manuals.catalog.queue_entries_for`](API-Reference-parrot.knowledge.manuals.catalog).

## Function `register_channel_sender`

Register the live or fake sender used by spike_media for ``channel``.

`register_channel_sender(channel: str, sender: ChannelSender) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `channel` | `str` |  |  |
| `sender` | `ChannelSender` |  |  |

## Function `spike_figures`

Run M6 extraction + M5 pass 2 over each manual; compare against expected.json hand counts.

`spike_figures(corpus_dir: Path, *, adapter: Any, expected: dict[str, Any], library: Any | None = None) -> SpikeReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `corpus_dir` | `Path` |  |  |
| `adapter` | `Any` |  |  |
| `expected` | `dict[str, Any]` |  |  |
| `library` | `Any \| None` | `None` |  |

Returns: `SpikeReport`

## Function `spike_media`

Deliver one presigned figure through the named channel wrappers; record render/send outcome per channel.

`spike_media(answer: ProcedureAnswer, *, channels: Sequence[str]) -> SpikeReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `answer` | `ProcedureAnswer` |  |  |
| `channels` | `Sequence[str]` |  |  |

Returns: `SpikeReport`

## Function `spike_tips`

Add three tips, publish rev B (one renumbered, one reworded, one removed); assert relink outcomes.

``revisions`` are only used to locate the already-ingested manual (by the sha256 of
``revisions[1]``'s bytes): ingesting rev A, **publishing it once** (so the graph records
rev A as the manual's last-seen revision — :meth:`ManualGraphLoader.publish_all`'s relink
step only fires when the graph's own memory of the revision differs from the catalog's
current one), and then refreshing to rev B is the caller's job (e.g. via
:class:`~.library.ManualLibrary`, exactly as :func:`spike_figures` already does for the
same corpus). This spike only needs the resulting ``catalog`` to hold both revisions, then
adds the three tips (attached to rev A's steps) and performs the publish that triggers
relinking against rev B.

`spike_tips(graph_store: Any, catalog: ManualCatalogStore, *, revisions: tuple[Path, Path]) -> SpikeReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `graph_store` | `Any` |  |  |
| `catalog` | `ManualCatalogStore` |  |  |
| `revisions` | `tuple[Path, Path]` |  |  |

Returns: `SpikeReport`

## Function `spike_video`

Run M7 alignment; score t_start/t_end precision and coverage per step (deterministic pass reported separately).

`spike_video(corpus_dir: Path, *, adapter: Any, expected: dict[str, Any]) -> SpikeReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `corpus_dir` | `Path` |  |  |
| `adapter` | `Any` |  |  |
| `expected` | `dict[str, Any]` |  |  |

Returns: `SpikeReport`

## Function `write_report`

Write spike-<name>-<UTC ts>.json (sorted keys) under ``root``; return the path.

`write_report(report: SpikeReport, *, root: Path = REPORT_ROOT) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `SpikeReport` |  |  |
| `root` | `Path` | `REPORT_ROOT` |  |

Returns: `Path`
