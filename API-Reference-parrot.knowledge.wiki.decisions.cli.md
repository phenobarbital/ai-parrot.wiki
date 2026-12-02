# parrot.knowledge.wiki.decisions.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/cli.py)

``wikitoolkit adr`` — the maintainer surface for the decision plane (FEAT-578).

This module is the ONLY place a candidate can be accepted. Review is
deliberately absent from every agent-facing surface (spec §2, AC11).

## Alias `ADR_INVALID_ARGUMENT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_INVALID_ARGUMENT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `CandidateEdit`

Re-exported from [`parrot.knowledge.wiki.decisions.models.CandidateEdit`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRepository`

Re-exported from [`parrot.knowledge.wiki.decisions.repository.DecisionRepository`](API-Reference-parrot.knowledge.wiki.decisions.repository).

## Alias `DecisionService`

Re-exported from [`parrot.knowledge.wiki.decisions.service.DecisionService`](API-Reference-parrot.knowledge.wiki.decisions.service).

## Attribute `EXIT_FAILED`

## Attribute `EXIT_INVALID_ARGUMENT`

## Attribute `EXIT_OK`

## Alias `ReviewRequest`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ReviewRequest`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `WikiProjectConfig`

Re-exported from [`parrot.knowledge.wiki.project.WikiProjectConfig`](API-Reference-parrot.knowledge.wiki.project).

## Function `adr`

Architectural decisions: ingest ADRs, look them up, and review candidates.

`adr() -> None`

## Function `adr_export`

Print DECISION_ID as Markdown on stdout.

Writing or committing this output is deliberately outside the feature —
accepting a candidate in the wiki is sufficient (Q3).

`adr_export(decision_id: str, path_: str | None, namespace: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `decision_id` | `str` |  |  |
| `path_` | `str \| None` |  |  |
| `namespace` | `str \| None` |  |  |

## Function `adr_generate`

Generate labeled CANDIDATE rationale for TARGET (a sym: id or a file).

Requires generation to be enabled and a model configured. Candidates are
created unreviewed; accepting one is a separate, explicit `adr review`.

`adr_generate(target: str, path_: str | None, as_json: bool, namespace: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `str` |  |  |
| `path_` | `str \| None` |  |  |
| `as_json` | `bool` |  |  |
| `namespace` | `str \| None` |  |  |

## Function `adr_lookup`

Find the decisions that apply to SYMBOL, with citations.

`adr_lookup(symbol, path_, include_history, limit, budget, as_json, namespace) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `symbol` |  |  |  |
| `path_` |  |  |  |
| `include_history` |  |  |  |
| `limit` |  |  |  |
| `budget` |  |  |  |
| `as_json` |  |  |  |
| `namespace` |  |  |  |

## Function `adr_review`

Accept, reject, revise, or link a decision record.

Accepting a candidate records the team's agreement. It does NOT turn the
candidate into documented history: the record stays inferred with an
unknown source status, and no ADR file is written (Q3, AC11).

`adr_review(decision_id: str, action: str, expected_revision: int, actor: str, reason: str, edit_file: str | None, documented_id: str | None, path_: str | None, as_json: bool, namespace: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `decision_id` | `str` |  |  |
| `action` | `str` |  |  |
| `expected_revision` | `int` |  |  |
| `actor` | `str` |  |  |
| `reason` | `str` |  |  |
| `edit_file` | `str \| None` |  |  |
| `documented_id` | `str \| None` |  |  |
| `path_` | `str \| None` |  |  |
| `as_json` | `bool` |  |  |
| `namespace` | `str \| None` |  |  |

## Function `adr_sync`

Refresh ADR records from source. Never invokes a model.

`adr_sync(paths: tuple[str, ...], path_: str | None, as_json: bool, namespace: str | None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `tuple[str, ...]` |  |  |
| `path_` | `str \| None` |  |  |
| `as_json` | `bool` |  |  |
| `namespace` | `str \| None` |  |  |

## Function `adr_why`

Answer a 'why' question with cited decision excerpts.

`adr_why(question, path_, include_history, limit, budget, as_json, namespace) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question` |  |  |  |
| `path_` |  |  |  |
| `include_history` |  |  |  |
| `limit` |  |  |  |
| `budget` |  |  |  |
| `as_json` |  |  |  |
| `namespace` |  |  |  |

## Alias `as_json_dict`

Re-exported from [`parrot.knowledge.wiki.decisions.models.as_json_dict`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `render_dossier_text`

Re-exported from [`parrot.knowledge.wiki.decisions.render.render_dossier_text`](API-Reference-parrot.knowledge.wiki.decisions.render).

## Alias `render_export`

Re-exported from [`parrot.knowledge.wiki.decisions.review.render_export`](API-Reference-parrot.knowledge.wiki.decisions.review).
