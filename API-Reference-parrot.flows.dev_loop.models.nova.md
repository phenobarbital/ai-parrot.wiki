# parrot.flows.dev_loop.models.nova

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/nova.py)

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

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.llm).

## Attribute `MODEL_MAX_OUTPUT_TOKENS`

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

## Function `effective_max_tokens`

Clamp ``requested`` to ``model``'s verified output ceiling.

Clamps — never raises (spec Q5): a profile requesting more tokens than
a model can return must still run, at the model's actual ceiling,
rather than fail mid-dispatch against Bedrock.

`effective_max_tokens(model: str, requested: int, logger: logging.Logger) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` |  | The bare Bedrock model id (no ``nova:`` provider prefix, no geo/global inference-profile prefix). |
| `requested` | `int` |  | The profile's requested ``max_tokens``. |
| `logger` | `logging.Logger` |  | Logger used to warn when a clamp takes effect. Silent on the happy path (requested within the ceiling, or the model is absent from :data:`MODEL_MAX_OUTPUT_TOKENS`). |

Returns: `int` — ``requested`` unchanged when it fits (or the model is unmapped); otherwise the model's ceiling.
