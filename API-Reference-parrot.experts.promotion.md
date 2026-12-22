# parrot.experts.promotion

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/experts/promotion.py)

Finding → inferred decision (FEAT-890 M10).

## Alias `ADR_REVISION_CONFLICT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_REVISION_CONFLICT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `Contribution`

Re-exported from [`parrot.experts.contributions.Contribution`](API-Reference-parrot.experts.contributions).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRecord`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionRecord`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionRepository`

Re-exported from [`parrot.knowledge.wiki.decisions.repository.DecisionRepository`](API-Reference-parrot.knowledge.wiki.decisions.repository).

## Alias `Finding`

Re-exported from [`parrot.experts.contributions.Finding`](API-Reference-parrot.experts.contributions).

## Alias `candidate_decision_id`

Re-exported from [`parrot.knowledge.wiki.decisions.codec.candidate_decision_id`](API-Reference-parrot.knowledge.wiki.decisions.codec).

## Alias `load_contribution`

Re-exported from [`parrot.experts.contributions.load_contribution`](API-Reference-parrot.experts.contributions).

## Attribute `logger`

## Function `promote_finding`

Persist a confirmed finding as an unreviewed inferred decision and return its id.

The id is derived from the expert, document, document digest and statement, so promoting the same
finding twice returns the existing decision untouched (a reviewed record is never overwritten).

`promote_finding(contribution_path: Path, finding_id: str, *, repo_root: Path, repository: DecisionRepository | None = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contribution_path` | `Path` |  | Path to the contribution JSON file. |
| `finding_id` | `str` |  | Id of the finding to promote. |
| `repo_root` | `Path` |  | Repository root, used to open the project's wiki store. |
| `repository` | `DecisionRepository \| None` | `None` | Decision repository to write to; opened from ``repo_root`` when omitted. |

Returns: `str` — The decision id of the inferred decision.

Raises:

- `ValueError` — If the finding does not exist or is not confirmed.
- `DecisionError` — If the wiki cannot take the write (for example it was never built).
