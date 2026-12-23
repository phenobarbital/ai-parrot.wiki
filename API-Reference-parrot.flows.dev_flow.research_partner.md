# parrot.flows.dev_flow.research_partner

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/flows/dev_flow/research_partner.py)

Complementary (collaborative) research partner contracts (FEAT-482).

The proactive dev-flow (`IdeationNode`) and the ops flow (`ResearchNode`)
each dispatch a single Claude research seat. This module defines the
contract layer for an OPT-IN second seat — a read-only, advisory
collaborator that investigates the same request from its own angle and
whose findings the primary seat reads and expands upon.

This module mirrors :class:`AbstractCodeReviewDispatcher` /
:class:`CodeReviewDispatcherFactory`
(``parrot.flows.dev_loop.code_review``), including the ``advisory``
marker, but is deliberately NOT a subclass of them — research is not
review, and the partner never renders a pass/fail verdict.

See ``sdd/specs/devflow-complementary-research.spec.md`` §2 Data Models,
§3 Module 1.

## Class `AbstractResearchPartner`

Read-only, advisory collaborative researcher.

Concrete subclasses implement :meth:`research` against a specific
backend/transport (e.g. Bedrock mantle for ``gpt-5.6-sol``, Bedrock
Converse for ``nova-2-lite``). The partner never authors or commits
under ``sdd/`` and is never treated as authoritative — see
``advisory``.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `partner_name` | `str` |  |
| `advisory` | `bool` | Findings from a research partner are never authoritative — the primary seat reads, attributes, and expands upon them, but is not bound by them. Mirrors ``AbstractCodeReviewDispatcher.advisory`` (``code_review.py:100``). |

### Method `AbstractResearchPartner.research`

Investigate ``question`` against the repo at ``cwd``.

`research(*, brief: BaseModel, question: str, cwd: str, run_id: str, node_id: str, session_host: SessionHost | None = None) -> ResearchFindings`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  | The originating dev-flow/dev-loop brief (never the primary seat's framing or hypotheses — neutrality is a contract, see spec §2). |
| `question` | `str` |  | The research question posed to the partner. |
| `cwd` | `str` |  | The repo checkout the partner may read (read-only). |
| `run_id` | `str` |  | The flow run id, for correlating telemetry. |
| `node_id` | `str` |  | The flow node id, for correlating telemetry. |
| `session_host` | `SessionHost \| None` | `None` | The run's ``SessionHost``, if any. |

Returns: `ResearchFindings` — class:`ResearchFindings`.

## Class `BedrockResearchPartner`

One implementation covering both research-partner backends.

``gpt`` (default) and ``nova`` both reach AWS Bedrock on the same
``AWS_NOVA_API_KEY`` credential and share one call shape —
``ask(use_tools=True, structured_output=ResearchFindings)`` — because
:class:`~parrot.clients.amazon.nova.mantle.BedrockMantleClient` and
:class:`~parrot.clients.amazon.nova.client.NovaClient` are both
:class:`~parrot.clients.base.AbstractClient` subclasses sharing one
tool registry and one ``_execute_tool`` path. No per-transport tool
adapter exists, or should exist, here.

This class MAY raise on any failure (bad credentials, Bedrock outage,
unparseable structured output) — :class:`ComplementaryResearchCoordinator`
(a later task) is the soft-degradation boundary, not this class.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str \| None` | `None` | ``"gpt"`` or ``"nova"``. When omitted, resolved via :func:`resolve_research_partner_backend` (empty/disabled is rejected — a coordinator must never construct this class for a disabled seat). |
| `model` | `str \| None` | `None` | FEAT-486 — explicit model id override for this seat. ``None`` (default) resolves ``resolve_backend_model(backend)`` exactly as before, so every pre-FEAT-486 construction path is byte-identical. A supplied model is still run through :func:`validate_research_partner_model` in :meth:`_build_client`, so the Anthropic family guard cannot be bypassed by injecting one here. |

### Method `BedrockResearchPartner.research`

Investigate ``question`` against the repo at ``cwd``.

Issues exactly one ``ask(use_tools=True,
structured_output=ResearchFindings)`` call against the resolved
backend's client, with FEAT-484's :class:`ReadOnlyRepoToolkit`
(and no other tool) registered.

`research(*, brief: BaseModel, question: str, cwd: str, run_id: str, node_id: str, session_host: SessionHost | None = None) -> ResearchFindings`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  | The originating dev-flow/dev-loop brief. |
| `question` | `str` |  | The research question posed to the partner. |
| `cwd` | `str` |  | The repo checkout the partner may read (read-only). |
| `run_id` | `str` |  | The flow run id — logged for correlation only; no per-run node wiring happens in this class. |
| `node_id` | `str` |  | The flow node id — logged for correlation only. |
| `session_host` | `SessionHost \| None` | `None` | Unused by this implementation (accepted for ABC compatibility). |

Returns: `ResearchFindings` — class:`ResearchFindings`.

Raises:

- `ValueError` — If the client returns no parseable
``ResearchFindings`` (unstructured/failed output). Any
other exception raised by the underlying client (auth,
network, Bedrock outage) propagates unchanged — this
class is not the soft-degradation boundary.

## Class `ComplementaryFindings`

What :class:`ComplementaryResearchCoordinator` hands back to a node.

Absent (i.e. no complementary research happened, whether because the
seat is disabled or because it failed) is represented as ``None`` at
the coordinator boundary — this model is never constructed empty.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str` |  |  |
| `model` | `str` |  |  |
| `findings` | `ResearchFindings` |  |  |
| `document_path` | `str` | `''` |  |
| `rendered` | `str` |  |  |
| `duration_ms` | `float` |  |  |
| `degraded` | `bool` | `False` |  |

## Class `ResearchFinding`

One discrete finding from the complementary researcher.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `str` |  | Stable identifier (e.g. ``"F1"``) that enables attributed merge into the primary seat's document. |
| `title` | `str` |  | Short human-readable summary of the finding. |
| `detail` | `str` |  | The finding's full explanation. |
| `evidence` | `list[str]` |  | File:line references or URLs the partner actually read while producing this finding. |
| `confidence` | `Literal['high', 'medium', 'low']` | `'medium'` | The partner's own confidence in this finding. |

## Class `ResearchFindings`

Structured output contract for a research partner dispatch.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `summary` | `str` |  |  |
| `findings` | `list[ResearchFinding]` |  |  |
| `options_considered` | `list[str]` |  |  |
| `could_not_determine` | `list[str]` |  |  |
| `sources_examined` | `list[str]` |  |  |

## Class `ResearchPartnerFactory`

Factory for creating research partner instances by backend name.

Mirrors :class:`CodeReviewDispatcherFactory`
(``code_review.py:164-187``).

### Method `ResearchPartnerFactory.register`

Decorator to register a research partner implementation.

`register(name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

### Method `ResearchPartnerFactory.create`

Create a research partner by backend name.

`create(name: str, **kwargs) -> AbstractResearchPartner`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | One of the registered backend names (e.g. ``"gpt"``, ``"nova"``). |
| `**kwargs` |  | `{}` | Forwarded to the registered class's constructor. |

Returns: `AbstractResearchPartner` — The constructed :class:`AbstractResearchPartner`.

Raises:

- `ValueError` — If ``name`` is not registered.

## Function `resolve_backend_model`

Return the configured model id for ``backend`` (``"gpt"``/``"nova"``).

The single source of truth for this two-branch mapping — shared by
:meth:`BedrockResearchPartner._build_client` and
:class:`~parrot.flows.dev_flow.complementary_research.
ComplementaryResearchCoordinator._resolve_model_for_backend` (which
needs to know the model actually used to stamp
``ComplementaryFindings.model``, without importing a private method
off a partner instance). Extracted here, rather than duplicated in
both call sites, per code review.

`resolve_backend_model(backend: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `str` |  | ``"gpt"`` or ``"nova"``. |

Returns: `str` — ``conf.DEV_FLOW_RESEARCH_PARTNER_GPT_MODEL`` for ``"gpt"``, otherwise ``conf.DEV_FLOW_RESEARCH_PARTNER_NOVA_MODEL``.
