# parrot.observability.recorders.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/observability/recorders/models.py)

UsageRecord — the normalized, PII-free record shared by all usage recorders.

A single ``UsageRecord`` is built per successful LLM call by
``UsageRecordingSubscriber`` from an ``AfterClientCallEvent`` plus an optional
``CostCalculator`` result, then fanned out to every configured
``AbstractLogger`` backend.

Privacy: this record carries NO prompt/completion content and NO
``user_id``/``session_id`` — only provider/model identifiers, token counts,
cost, timing, a correlation ``trace_id``, and PII-free SDD identifiers. This
preserves the observability PII contract (see ``observability/README.md``).

## Class `CapabilityCallRecord`

One Squawk capability call, served or received.

Carries no provider/model/PII fields (no user_id/session_id); tokens are
only meaningful for ``llm_backed`` capabilities.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `side` | `Literal['served', 'received']` |  |  |
| `agent` | `str` |  |  |
| `peer_agent` | `str` |  |  |
| `cap_id` | `str` |  |  |
| `category` | `str` |  |  |
| `backing` | `Literal['deterministic', 'llm_backed']` |  |  |
| `status` | `str` |  |  |
| `duration_ms` | `float` | `0.0` |  |
| `rows` | `Optional[int]` | `None` |  |
| `bytes` | `Optional[int]` | `None` |  |
| `tokens_in` | `int` | `0` |  |
| `tokens_out` | `int` | `0` |  |
| `cost_usd` | `Optional[float]` | `None` |  |
| `policy_applied` | `tuple[str, ...]` | `()` |  |
| `trace_id` | `str` |  |  |
| `correlation_id` | `Optional[str]` | `None` |  |
| `timestamp` | `datetime` |  |  |

## Class `UsageRecord`

Normalized usage/token/cost record for one LLM API call.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  | ``gen_ai.system`` value (e.g. ``"openai"``, ``"anthropic"``, ``"gemini"``) resolved via ``resolve_gen_ai_system``. |
| `client_name` | `str` | `''` | Raw client identifier as emitted by the client (kept for traceability alongside the resolved ``provider``). |
| `model` | `str` | `''` | Model identifier. |
| `input_tokens` | `int` | `0` | Prompt/input token count (0 when unknown). |
| `output_tokens` | `int` | `0` | Completion/output token count (0 when unknown). |
| `cost_usd` | `Optional[float]` | `None` | Estimated USD cost for this call, or ``None`` when pricing is unavailable for the ``(provider, model)`` pair. |
| `cumulative_cost_usd` | `Optional[float]` | `None` | Process-cumulative estimated USD cost across all calls observed so far (set by the subscriber), or ``None`` when cost tracking is disabled. |
| `duration_ms` | `float` | `0.0` | Wall-clock duration of the call in milliseconds. |
| `finish_reason` | `Optional[str]` | `None` | Provider stop reason (e.g. ``"stop"``), or ``None``. |
| `trace_id` | `Optional[str]` | `None` | Correlation trace id (no content), or ``None``. |
| `service_name` | `str` | `'ai-parrot'` | Configured ``service.name``. |
| `timestamp` | `datetime` |  | UTC timestamp at record construction. |
| `run_id` | `Optional[str]` | `None` | FEAT-479 — the dev-loop / dev-flow run identifier, from the ``current_run_id`` ContextVar, or ``None`` when unattributed. |
| `seat` | `Optional[str]` | `None` | FEAT-479 — the accounting seat, e.g. ``"development"`` or a pool-worker seat ``"development.w1"``, from the ``current_seat`` ContextVar, or ``None`` when unattributed. |
| `node_id` | `Optional[str]` | `None` | FEAT-479 — the roll-up owner node id (``"development.w1"`` rolls up to ``"development"``), or ``None``. |
| `cycle` | `Optional[int]` | `None` | FEAT-479 — 1-based attempt index within ``(run_id, seat)``, assigned by the ledger sink at record time; ``None`` here (the subscriber never assigns it). |
| `feat_id` | `Optional[str]` | `None` | FEAT-783 — SDD feature identifier from the event attribution snapshot, or ``None`` when the call is not SDD-attributed. |
| `task_id` | `Optional[str]` | `None` | FEAT-783 — SDD task identifier. SDD identifiers are durable store/span data, never metric labels. |
| `attempt_uid` | `Optional[str]` | `None` | FEAT-783 — unique dispatch-attempt identifier, or ``None`` when unavailable. |
| `execution_id` | `Optional[str]` | `None` | FEAT-783 — execution identifier, or ``None`` when unavailable. |
| `dispatch_kind` | `Optional[str]` | `None` | FEAT-783 — dispatch mechanism identifier, or ``None``. |
| `roster_seat` | `Optional[str]` | `None` | FEAT-783 — sdd-coder roster seat label, or ``None``. |
| `component` | `Optional[str]` | `None` | FEAT-796 — LLM-default component tag, or ``None`` when unattributed. Durable store/span data only, never a metric label. |
| `cache_read_tokens` | `int` | `0` |  |
| `cache_creation_tokens` | `int` | `0` |  |
| `reasoning_output_tokens` | `int` | `0` |  |
| `source_cost_usd` | `Optional[float]` | `None` |  |
| `price_revision` | `Optional[str]` | `None` |  |
| `price_valid_from` | `Optional[str]` | `None` |  |
| `pricing_policy` | `Optional[str]` | `None` | FEAT-783 — derived billed/subscription/estimate policy. |
| `equivalent_usd` | `Optional[float]` | `None` | FEAT-783 — list-price equivalent for subscription usage. |
| `usage_reported` | `bool` | `True` | FEAT-479 — ``False`` when the provider reported neither token count (the ``0``-coercion on ``input_tokens``/ ``output_tokens`` still applies for Prometheus/OpenLit; this flag preserves the distinction so the report renders ``—`` instead of a fabricated ``0``). |
| `status` | `Literal['completed', 'failed']` | `'completed'` | FEAT-479 — ``"completed"`` or ``"failed"``. |
| `error_type` | `Optional[str]` | `None` | FEAT-479 — the exception CLASS NAME only (never the message — see the module's privacy contract), or ``None``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `total_tokens` | `int` | Sum of input and output tokens. |
