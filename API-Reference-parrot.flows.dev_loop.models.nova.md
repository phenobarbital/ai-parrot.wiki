# parrot.flows.dev_loop.models.nova

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/models/nova.py)

Nova (AWS Bedrock) dispatch profiles for the dev-loop flow (FEAT-405).

Three seats, three shapes:

- :class:`NovaCodeDispatchProfile` — the tool-using development seat,
  routed via the ``bedrock-mantle`` OpenAI-compatible endpoint. Subclasses
  :class:`~parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile` so it
  flows through the inherited ``LLMCodeDispatcher`` loop unchanged (mirrors
  :class:`~parrot.flows.dev_loop.models.moonshot.MoonshotCodeDispatchProfile`).
- :class:`NovaAdversarialReviewProfile` — read-only by construction: it
  exposes NO tool configuration, so the model can never be handed a tool
  regardless of how the dispatcher is wired.
- :class:`NovaMechanicalProfile` — short, no-tools text generation for PR
  summary enrichment (TASK-2092).

## Attribute `FIXED_TEMPERATURE_MODELS`

Type: `frozenset[str]`

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.llm).

## Attribute `MODEL_MAX_OUTPUT_TOKENS`

Type: `dict[str, int]`

## Attribute `MODEL_MIN_OUTPUT_TOKENS`

Type: `dict[str, int]`

## Attribute `NOVA_DEFAULT_CONVERSE_MODEL`

Type: `str`

## Class `NovaAdversarialReviewProfile`

Read-only by construction: NO tools are ever passed to the model.

Consumed by ``NovaAdversarialReviewDispatcher.build_review_profile()``.
Deliberately a fresh ``BaseModel`` (not a subclass of
``LLMCodeDispatchProfile`` or ``CodexAdversarialReviewProfile``) so it
structurally cannot carry ``tools``/``allowed_commands``/``sandbox``
fields — the security property is that a tool configuration field does
not exist on this class, not that enforcement code remembers to omit it.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` | `NOVA_DEFAULT_CONVERSE_MODEL` | Bedrock Converse model id for the adversarial reviewer. |
| `review_scope` | `Literal['uncommitted', 'base', 'commit']` | `'uncommitted'` | Which diff the reviewer evaluates. |
| `review_base` | `str` | `''` | Base ref/branch to diff against when review_scope == 'base'. |
| `review_commit` | `str` | `''` | Commit SHA to review when review_scope == 'commit'. |
| `max_tokens` | `int` | `8192` | Output token budget for the review verdict. |
| `max_diff_chars` | `int` | `200000` | Deterministic truncation bound for the diff sent to the model. |

## Class `NovaCodeDispatchProfile`

Development-seat profile; routes via the ``bedrock-mantle`` endpoint.

Subclasses :class:`LLMCodeDispatchProfile` so it flows through the
inherited ``LLMCodeDispatcher`` tool loop unchanged; ``NovaCodeDispatcher``
only overrides ``_completion_args``/``_chat_completion`` to target the
OpenAI-compatible ``bedrock-mantle`` base URL.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `model` | `str` |  |
| `llm` | `str` |  |
| `max_tokens` | `int` |  |

## Class `NovaMechanicalProfile`

Short, no-tools text generation (PR summary section, TASK-2092).

A fresh ``BaseModel`` for the same reason as
:class:`NovaAdversarialReviewProfile` — no tool configuration field
exists on this class.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` | `NOVA_DEFAULT_CONVERSE_MODEL` | Bedrock Converse model id for mechanical text generation. |
| `max_tokens` | `int` | `1024` | Output token budget — short PR-summary text only. |
| `timeout_seconds` | `int` | `60` | Call timeout; any failure/timeout falls back to the deterministic template. |

## Attribute `RUNTIME_OPENAI_MODELS`

Type: `frozenset[str]`

## Function `bare_model_id`

Return *model* without a leading Bedrock inference-profile prefix.

`bare_model_id(model: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | A Bedrock model id, possibly prefixed (``us.amazon.ergo-1.0``). |

Returns: `str` — The id with one leading ``us.``/``eu.``/``apac.``/``au.``/``global.`` removed; any other id (``qwen.…``, ``zai.…``, ``amazon.ergo-1.0``) is returned unchanged.

## Function `effective_max_tokens`

Apply ``model``'s verified output floor and ceiling to ``requested``.

Adjusts — never raises (spec Q5): a profile requesting more tokens than
a model can return must still run at the model's actual ceiling. A request
below a verified minimum is raised to that floor.

`effective_max_tokens(model: str, requested: int, logger: logging.Logger) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | A Bedrock model id without the ``nova:`` provider prefix; it may carry a geo/global inference-profile prefix. |
| `requested` | `int` |  | The profile's requested ``max_tokens``. |
| `logger` | `logging.Logger` |  | Logger used to report when a floor or clamp takes effect. Silent on the happy path. |

Returns: `int` — ``requested`` adjusted to the model's verified bounds, or unchanged when the model is unmapped or the request already fits.
