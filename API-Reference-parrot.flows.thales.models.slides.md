# parrot.flows.thales.models.slides

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/flows/thales/models/slides.py)

Slide and bibliography contracts for the "Thales" research flow (FEAT-425).

``SlideSpec`` is filled by an LLM as structured output — it is a spec, never
raw HTML (deterministic rendering happens in
``parrot.flows.thales.rendering``, Module 4). ``Bibliography`` is the
container model for the deterministic APA-ish formatter (the formatter
itself lives in Module 3's ``nodes/bibliography.py``, not here).

## Class `Bibliography`

Deduplicated, APA-ish formatted bibliography for the final document.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `list[str]` |  | APA-ish formatted bibliography entry strings, deduped by source URL. Missing publication dates render as "n.d." — never invented. |
| `claims` | `list[SourceClaim]` |  | The deduplicated :class:`SourceClaim` objects backing the formatted entries, in the same order. |

## Class `SlideSpec`

Structured content for one research-deck slide.

LLM-filled structured output — never HTML. Deterministic rendering
(Jinja2 + ECharts/static-SVG) consumes this model in Module 4.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `deck_ref` | `str` |  | Identifier of the :class:`~parrot.flows.thales.models.deck.ResearchDeck` (its angle's ``angle_id``) this slide belongs to. |
| `layout` | `str` |  | Template variant hint for the renderer. |
| `headline` | `str` |  | Slide headline text. |
| `bullets` | `list[str]` |  | Bullet-point summary lines. |
| `charts` | `list[dict[str, Any]]` |  | ECharts option-JSON payloads, only when chartable numeric data is present in the source findings. |
| `tables` | `list[dict[str, Any]]` |  | Table payloads for the slide. |
| `quotes` | `list[dict[str, Any]]` |  | Quote payloads; each entry pairs quote text with a :class:`~parrot.flows.thales.models.deck.SourceClaim` reference. |

## Alias `SourceClaim`

Re-exported from [`parrot.flows.thales.models.deck.SourceClaim`](API-Reference-parrot.flows.thales.models.deck).
