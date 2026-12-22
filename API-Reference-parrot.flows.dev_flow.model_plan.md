# parrot.flows.dev_flow.model_plan

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_flow/model_plan.py)

Per-seat LLM configuration for a dev-flow run (FEAT-486, Module 1).

``dev_flow`` drives four distinct LLM-facing *seats* — the ideation
(research) primary, an optional complementary research partner
(FEAT-482), the development sub-agent pool, and the adversarial review
pair — and until now every one of them was a hardcoded Claude model. This
module is the single configuration object that makes all four selectable:

* :class:`ResearchPartnerPlan` — the FEAT-482 partner selection (a pure
  passthrough; this module never builds a partner).
* :class:`ReviewPairPlan` — the primary reviewer + Mantle-hosted
  counter-reviewer that ride ``ParallelPerspectiveReviewDispatcher``.
* :class:`DevFlowModelPlan` — the four seat groups together, plus
  :meth:`DevFlowModelPlan.to_pool_config` which materialises the
  development pool as the ``DevAgentPoolConfig`` ``DevelopmentNode``
  already accepts.
* :func:`resolve_model_plan` — applies the ``DEV_FLOW_*`` env-key
  defaults, with the precedence *explicit argument > env > built-in*.

Deliberately **pure configuration**: no I/O, no client construction, no
dispatcher assembly (that is TASK-2652/2654/2655's job). The only
enforcement here is fail-fast backend validation — an unknown
``dev_pool`` backend raises :class:`ValueError` naming the supported set
*before* any dispatch is attempted. Model strings are never validated:
per the catalog's standing policy (``dev_loop/catalog.py:22-24``) model
ids are free text and an empty model means "use the backend default".

See ``sdd/specs/refactor-dev-flow.spec.md`` §2 (Data Models) / §3
(Module 1).

## Class `DevFlowModelPlan`

Per-seat LLM configuration for a dev-flow run (FEAT-486).

Passed to ``build_dev_flow(model_plan=...)`` (TASK-2652). Omitting it
entirely leaves today's wiring byte-identical; supplying it selects
the model for each seat independently.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `research_primary` | `str` | `DEFAULT_RESEARCH_PRIMARY` | Model for the ``IdeationNode`` primary seat. |
| `research_partner` | `ResearchPartnerPlan` |  | FEAT-482 complementary partner selection. |
| `dev_pool` | `list[DevAgentSpec]` |  | Explicit development sub-agent specs. Empty (default) ⇒ today's single-agent claude-code path; N entries ⇒ an N-seat ``DevAgentPool``. |
| `review` | `ReviewPairPlan` |  | The adversarial review pair. |

### Method `DevFlowModelPlan.to_pool_config`

Materialise ``dev_pool`` as a ``DevAgentPoolConfig``.

`to_pool_config() -> DevAgentPoolConfig | None`

Returns: `DevAgentPoolConfig | None` — A shared-worktree pool config wrapping every configured spec, or ``None`` when ``dev_pool`` is empty — which leaves ``DevelopmentNode``'s existing brief → env → single-agent cascade untouched.

## Class `ResearchPartnerPlan`

Complementary research partner selection (FEAT-482 passthrough).

Disabled by default — FEAT-482's own shipping default (spec G6). When
enabled, ``backend``/``model`` are handed to FEAT-482's
``resolve_research_partner_backend()``; this model neither validates
nor constructs the partner itself.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `bool` | `False` | Whether the FEAT-482 complementary partner seat runs at all. |
| `backend` | `str` | `DEFAULT_PARTNER_BACKEND` | FEAT-482 partner selector: 'gpt' (Bedrock Mantle) or 'nova'. |
| `model` | `str` | `DEFAULT_PARTNER_MODEL` | Partner model id; '' ⇒ let FEAT-482's env selector decide. |

## Class `ReviewPairPlan`

Adversarial review pair riding ``ParallelPerspectiveReviewDispatcher``.

``primary`` is the write-enabled reviewer; ``counter_model`` names the
Bedrock-Mantle-hosted, advisory/read-only counter-reviewer built by
``MantleAdversarialReviewDispatcher`` (TASK-2654). ``JudgeSpec`` and
the judge panel are untouched by this feature.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `primary` | `DevAgentSpec` |  | Write-enabled primary reviewer seat. |
| `counter_model` | `str` | `DEFAULT_REVIEW_COUNTER_MODEL` | Mantle-hosted read-only counter-reviewer model. |

## Function `resolve_model_plan`

Return ``plan`` with ``DEV_FLOW_*`` env defaults filled in.

Precedence is *explicit argument > env > built-in default*, decided
per field: a field the caller actually set (tracked by Pydantic's
``model_fields_set``) is never overwritten by config, while an
unset field falls through to its env key and then to the built-in
default. Mirrors ``dev_loop.catalog.resolve_adversarial_backend``'s
injectable-getter shape so tests need no monkeypatching of ``conf``.

`resolve_model_plan(plan: DevFlowModelPlan | None = None, *, config_getter: ConfigGetter | None = None) -> DevFlowModelPlan`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `DevFlowModelPlan \| None` | `None` | The operator's partial plan, or ``None`` for "nothing explicit" (every field resolves from env/built-ins). |
| `config_getter` | `ConfigGetter \| None` | `None` | ``(key, fallback=...) -> Any``; defaults to ``conf.config.get``. |

Returns: `DevFlowModelPlan` — A fully-resolved :class:`DevFlowModelPlan`.

Raises:

- `ValueError` — If a configured ``dev_pool`` row names an unsupported
backend, or ``DEV_FLOW_DEV_POOL`` is not a JSON array.

## Function `supported_dev_pool_backends`

Return every backend a ``dev_pool`` entry may name.

Read off the ``DevAgentBackend`` Literal rather than re-listed, so a
new backend in ``dev_loop`` is automatically accepted here.

`supported_dev_pool_backends() -> tuple[str, ...]`

Returns: `tuple[str, ...]` — The supported backend ids, in declaration order.
