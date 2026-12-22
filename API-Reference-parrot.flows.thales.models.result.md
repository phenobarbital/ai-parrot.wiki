# parrot.flows.thales.models.result

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/flows/thales/models/result.py)

Result / manifest contracts for the "Thales" research flow (FEAT-425).

## Class `ArtifactRef`

Reference to one persisted Thales artifact.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `str` |  | Artifact kind, e.g. ``"deck_json"``, ``"slide_html"``, ``"final_html"``, ``"final_pdf"``, ``"infographic"``, ``"raw_research"``. |
| `artifact_id` | `Optional[str]` | `None` | Identifier assigned by the :class:`ArtifactStore`, when persisted there. |
| `url` | `Optional[str]` | `None` | Public URL for the artifact, when available. |
| `path` | `Optional[Path]` | `None` | Local filesystem path, when mirrored to ``output_dir``. |

## Alias `Bibliography`

Re-exported from [`parrot.flows.thales.models.slides.Bibliography`](API-Reference-parrot.flows.thales.models.slides).

## Alias `ResearchDeck`

Re-exported from [`parrot.flows.thales.models.deck.ResearchDeck`](API-Reference-parrot.flows.thales.models.deck).

## Class `ThalesResult`

The full manifest produced by one Thales run.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `thesis` | `str` |  | The thesis statement that was researched. |
| `decks` | `list[ResearchDeck]` |  | All generated :class:`ResearchDeck` objects, one per angle. |
| `slides` | `list[ArtifactRef]` |  | References to the per-deck slide HTML artifacts. |
| `bibliography` | `Bibliography` |  | The deduplicated, APA-ish formatted bibliography. |
| `executive_summary` | `str` |  | Synthesis text over all decks. |
| `final_document` | `ArtifactRef` |  | Reference to the print-CSS final HTML document. |
| `final_pdf` | `Optional[ArtifactRef]` | `None` | Reference to the final `.pdf` artifact, present only when weasyprint was importable at render time. |
| `infographic` | `Optional[Any]` | `None` | The ``InfographicRenderResult`` for the run's summary infographic. Kept as ``Optional[Any]`` to avoid importing toolkit machinery into this dependency-light models package. |
| `manifest_path` | `Optional[Path]` | `None` | Local path to the written ``manifest.json``, when ``output_dir`` mirroring is enabled. |
| `warnings` | `list[str]` |  | Non-fatal warnings accumulated during the run (e.g. a missing weasyprint extra, or degraded/failed sources). |
