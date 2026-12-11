# parrot.flows.dev_flow.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/flows/dev_flow/models.py)

Pydantic v2 contracts for the ``dev-flow`` topology (FEAT-412).

The dev-flow is the SDD-oriented sibling of the operations-oriented
``parrot.flows.dev_loop``: instead of a log-driven bug triage it starts
from a developer's *natural-language* request (``enhancement`` /
``new_feature``) or from an already-written SDD document (``feature`` —
the existing :class:`~parrot.flows.dev_loop.models.FeatureBrief`).

This module defines only the three new contracts (spec §2 Data Models):

* :class:`DevRequestBrief` — natural-language intake.
* :data:`DevFlowBrief` — the discriminated ``kind`` union that ``dev_intake``
  accepts (``DevRequestBrief | FeatureBrief``).
* :class:`IdeationOutput` — the ``sdd-ideation`` subagent's final JSON
  contract.

FEAT-486 adds a fourth: the per-seat LLM configuration plan, defined in
``dev_flow.model_plan`` and re-exported here so callers have one import
site for every dev-flow contract.

Everything else (dev-agent pool specs, judge panels, planner/QA outputs)
is imported from ``dev_loop.models`` — dev-flow reuses those wholesale.

## Attribute `DevFlowBrief`

## Alias `DevFlowModelPlan`

Re-exported from [`parrot.flows.dev_flow.model_plan.DevFlowModelPlan`](API-Reference-parrot.flows.dev_flow.model_plan).

## Class `DevRequestBrief`

Natural-language intake for the dev-flow (enhancement / new feature).

Unlike :class:`~parrot.flows.dev_loop.models.FeatureBrief`, there is no
SDD document yet — that is precisely what ``IdeationNode`` produces via
the ``sdd-ideation`` subagent:

* ``new_feature`` → a full ``sdd/proposals/<slug>.brainstorm.md``
  (options analysis + recommendation).
* ``enhancement`` → a light ``sdd/proposals/<slug>.proposal.md``
  (scope, rationale, impact — no options analysis).

Consequently this model carries NO document validators; ``title`` is the
slug source and ``description`` is the request itself.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `DevRequestKind` |  | User-selected intent. 'new_feature' ⇒ brainstorm document, 'enhancement' ⇒ light proposal document. Never inferred by an LLM (spec §8: the user picks the intent in the UI). |
| `title` | `str` |  | Short human name for the request. Slug source for the ``sdd/proposals/<slug>.*.md`` document path. |
| `description` | `str` |  | The natural-language request driving this run. |
| `context` | `str` | `''` | Optional extra context, links, or constraints. |
| `jira_issue_key` | `str \| None` | `None` | Optional Jira issue key. Like feature-mode, dev-flow never creates a Jira issue; when set, downstream nodes only link/transition/comment on the existing ticket. |
| `dev_agents` | `list[DevAgentSpec] \| None` | `None` | Optional explicit dev-agent pool, passed through to the ``FeatureBrief`` that ``IdeationNode`` emits. When unset, ``PlannerNode`` derives the pool from the first task wave. |
| `judge_panel` | `JudgePanelConfig \| None` | `None` | Optional QA judge-panel override, passed through to the ``FeatureBrief`` that ``IdeationNode`` emits. |
| `flow_type` | `Literal['feature', 'hotfix'] \| None` | `None` | FEAT-555 per-run SDD flow type. None ⇒ 'feature'. |
| `base_branch` | `str \| None` | `None` | FEAT-555 per-run base branch, written by sdd-ideation into the document frontmatter. None ⇒ 'dev'. flow_type='hotfix' requires 'main'. |

## Attribute `DevRequestKind`

## Class `IdeationOutput`

Contract for the ``sdd-ideation`` subagent's single final JSON object.

The subagent writes (or resumes/extends) the intent's SDD document,
commits it to ``base_branch``, and reports the result here.
``IdeationNode`` fails fast when ``committed`` is ``False`` — an
uncommitted document is invisible to the worktree ``sdd-planner``
creates later (spec §7 Known Risks).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `document_path` | `str` |  | Resolved path of the written document: ``sdd/proposals/<slug>.brainstorm.md`` (new_feature) or ``sdd/proposals/<slug>.proposal.md`` (enhancement). |
| `document_kind` | `Literal['brainstorm', 'proposal']` |  | 'brainstorm' for the new_feature mode, 'proposal' for the enhancement mode. Fed straight into ``FeatureBrief.document_kind``. |
| `slug` | `str` |  | Slug derived from the request title. |
| `resumed_existing` | `bool` | `False` | True when the target document already existed and was resumed/extended in place (never overwritten, never ``-2``-suffixed — spec §8 existing-document policy). |
| `open_questions` | `list[str]` |  | Unresolved ``[ ]`` Open Questions from this round. Non-empty ⇒ ``IdeationNode`` opens ONE ``open_questions`` gate carrying all of them. |
| `summary` | `str` | `''` | Short human summary of what the document proposes. |
| `committed` | `bool` | `False` | Whether the document was committed to ``base_branch``. False ⇒ ``IdeationNode`` fails the run (the planner's worktree would not see the document). |

## Alias `ResearchPartnerPlan`

Re-exported from [`parrot.flows.dev_flow.model_plan.ResearchPartnerPlan`](API-Reference-parrot.flows.dev_flow.model_plan).

## Alias `ReviewPairPlan`

Re-exported from [`parrot.flows.dev_flow.model_plan.ReviewPairPlan`](API-Reference-parrot.flows.dev_flow.model_plan).

## Function `parse_dev_brief`

Parse a raw brief mapping into a :class:`DevRequestBrief` or ``FeatureBrief``.

Loader shim around the :data:`DevFlowBrief` discriminated union, mirroring
``dev_loop.models.parse_brief``: routes on the ``kind`` field
(``"feature"`` → :class:`~parrot.flows.dev_loop.models.FeatureBrief`,
``"enhancement"``/``"new_feature"`` → :class:`DevRequestBrief`).

Unlike ``parse_brief``, there is no legacy default kind to preserve: the
dev-flow requires an explicit intent, so a missing/unknown ``kind`` is a
validation error rather than a silent fallback.

`parse_dev_brief(data: dict[str, Any]) -> DevRequestBrief | FeatureBrief`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  | Raw brief mapping, e.g. decoded from a JSON prompt or an HTML form payload. |

Returns: `DevRequestBrief | FeatureBrief` — A validated ``DevRequestBrief`` or ``FeatureBrief`` instance.

Raises:

- `ValueError` — If ``kind`` is absent or is not one of the three
admissible dev-flow kinds.
- `pydantic.ValidationError` — If the mapping fails validation against
the resolved model.

## Alias `resolve_model_plan`

Re-exported from [`parrot.flows.dev_flow.model_plan.resolve_model_plan`](API-Reference-parrot.flows.dev_flow.model_plan).
