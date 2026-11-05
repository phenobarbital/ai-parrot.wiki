# parrot.knowledge.wiki.decisions.service

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/service.py)

Decision retrieval service (FEAT-578 Module 4).

Zero LLM calls on every path in this file (AC5). ``generate`` and ``review``
are declared here for a complete public surface and implemented by the
generation/review task.

## Alias `ADR_INVALID_ARGUMENT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_INVALID_ARGUMENT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `AbstractClient`

Re-exported from [`parrot.clients.AbstractClient`](API-Reference-parrot.clients).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `DecisionConfig`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionConfig`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionDiagnostic`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDiagnostic`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionDossier`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionDossier`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionHit`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionHit`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRepository`

Re-exported from [`parrot.knowledge.wiki.decisions.repository.DecisionRepository`](API-Reference-parrot.knowledge.wiki.decisions.repository).

## Class `DecisionService`

Cited decision retrieval over one namespace's ADR plane.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `root` | `Path \| None` |  | Local project root, or ``None`` for a store-only/remote namespace. ``None`` makes every freshness answer ``unverified`` and forbids generation (spec §2 Module 6). |
| `config` | `DecisionConfig` |  |  |
| `structural` | `StructuralService \| None` | `None` | Injected to avoid a service->service import cycle (spec §2 Module 4). ``None`` disables name-based symbol disambiguation; exact ``sym:`` ids still work. |
| `client` | `AbstractClient \| None` | `None` | Present ONLY for explicit generation. Never constructed here — a read path that could build a client would break AC5. |

### Method `DecisionService.for_symbol`

Return cited decisions applicable to one symbol.

Includes links that name this exact symbol AND file-scope links for
its file, labeled separately. Applicability is never propagated
through the call graph (spec §2, AC2).

`for_symbol(symbol: str, *, include_history: bool = False, limit: int = 10, budget_tokens: int = 3000) -> DecisionDossier`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` | `str` |  |  |
| `include_history` | `bool` | `False` |  |
| `limit` | `int` | `10` |  |
| `budget_tokens` | `int` | `3000` |  |

Returns: `DecisionDossier` — A dossier with ``status='ambiguous'`` (plus ``alternatives``) when a bare name matches several symbols, ``'empty'`` when nothing matches, ``'ok'`` otherwise.

### Method `DecisionService.why`

Return ranked decision excerpts with citations and labeled candidates.

A natural-language question need not name a symbol. When it does,
the same ambiguity policy as :meth:`for_symbol` applies.

`why(question: str, *, include_history: bool = False, limit: int = 10, budget_tokens: int = 3000) -> DecisionDossier`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` | `str` |  |  |
| `include_history` | `bool` | `False` |  |
| `limit` | `int` | `10` |  |
| `budget_tokens` | `int` | `3000` |  |

Returns: `DecisionDossier`

### Method `DecisionService.sync`

Refresh ADR sources. Never invokes a model (AC5).

The import is function-local so that building or testing the retrieval
surface never drags in the ingest pipeline (TASK-3490 keeps this module
free of it by design).

`sync(paths: list[str] | None = None) -> SyncResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `list[str] \| None` | `None` |  |

Returns: `SyncResult`

Raises:

- `DecisionError` — ``ADR_INVALID_ARGUMENT`` without a local root — a
store-only namespace has no source tree to scan (spec §2
Module 6).

### Method `DecisionService.generate`

Generate bounded candidates, or reuse the same snapshot's candidates.

Reuse is checked BEFORE the model is resolved or invoked, so a rerun
over unchanged evidence costs nothing and cannot disturb a candidate
a maintainer has already reviewed (AC6).

`generate(target: str) -> GenerationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |

Returns: `GenerationResult`

Raises:

- `DecisionError` — ``ADR_INVALID_ARGUMENT`` without a local root,
``ADR_MODEL_UNCONFIGURED`` when generation is off or no model
is configured, plus any code raised by the generation module.

### Method `DecisionService.review`

Validate and apply an attributed revision.

`review(request: ReviewRequest) -> DecisionRecord`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `ReviewRequest` |  |  |

Returns: `DecisionRecord`

Raises:

- `DecisionError` — ``ADR_INVALID_ARGUMENT`` when the record or a
``link`` target is missing, ``ADR_REVISION_CONFLICT`` when
another reviewer wrote first. The conflict is surfaced, never
retried (spec §2).

## Alias `EvidenceRef`

Re-exported from [`parrot.knowledge.wiki.decisions.models.EvidenceRef`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `FIELD_WEIGHTS`

## Alias `GenerationInfo`

Re-exported from [`parrot.knowledge.wiki.decisions.models.GenerationInfo`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `GenerationResult`

Re-exported from [`parrot.knowledge.wiki.decisions.models.GenerationResult`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Attribute `HISTORICAL_STATUSES`

## Alias `PROMPT_VERSION`

Re-exported from [`parrot.knowledge.wiki.decisions.generation.PROMPT_VERSION`](API-Reference-parrot.knowledge.wiki.decisions.generation).

## Alias `ReviewRequest`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ReviewRequest`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `StructuralService`

Re-exported from [`parrot.knowledge.wiki.structural.service.StructuralService`](API-Reference-parrot.knowledge.wiki.structural.service).

## Alias `SyncResult`

Re-exported from [`parrot.knowledge.wiki.decisions.models.SyncResult`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `apply_review`

Re-exported from [`parrot.knowledge.wiki.decisions.review.apply_review`](API-Reference-parrot.knowledge.wiki.decisions.review).

## Alias `build_evidence`

Re-exported from [`parrot.knowledge.wiki.decisions.evidence.build_evidence`](API-Reference-parrot.knowledge.wiki.decisions.evidence).

## Alias `candidate_decision_id`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.candidate_decision_id`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Alias `clamp_budget`

Re-exported from [`parrot.knowledge.wiki.decisions.render.clamp_budget`](API-Reference-parrot.knowledge.wiki.decisions.render).

## Alias `clamp_limit`

Re-exported from [`parrot.knowledge.wiki.decisions.render.clamp_limit`](API-Reference-parrot.knowledge.wiki.decisions.render).

## Alias `generate_candidates`

Re-exported from [`parrot.knowledge.wiki.decisions.generation.generate_candidates`](API-Reference-parrot.knowledge.wiki.decisions.generation).

## Alias `pack_dossier`

Re-exported from [`parrot.knowledge.wiki.decisions.render.pack_dossier`](API-Reference-parrot.knowledge.wiki.decisions.render).

## Alias `parse_sym_id`

Re-exported from [`parrot.knowledge.wiki.symbols.parse_sym_id`](API-Reference-parrot.knowledge.wiki.symbols).

## Alias `recheck_evidence`

Re-exported from [`parrot.knowledge.wiki.decisions.generation.recheck_evidence`](API-Reference-parrot.knowledge.wiki.decisions.generation).

## Alias `resolve_client`

Re-exported from [`parrot.knowledge.wiki.decisions.generation.resolve_client`](API-Reference-parrot.knowledge.wiki.decisions.generation).

## Function `tokenize_query`

Lowercase alphanumeric tokens, deduplicated.

`tokenize_query(text: str) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `set[str]`

## Alias `validate_link_target`

Re-exported from [`parrot.knowledge.wiki.decisions.review.validate_link_target`](API-Reference-parrot.knowledge.wiki.decisions.review).

## Alias `verify_freshness`

Re-exported from [`parrot.knowledge.wiki.decisions.evidence.verify_freshness`](API-Reference-parrot.knowledge.wiki.decisions.evidence).
