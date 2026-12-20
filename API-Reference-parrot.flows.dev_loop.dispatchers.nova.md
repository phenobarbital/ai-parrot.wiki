# parrot.flows.dev_loop.dispatchers.nova

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/dispatchers/nova.py)

NovaCodeDispatcher — local coding-agent loop bound to bedrock-mantle.

The Nova dev seat is the only one of the three Nova seats (spec
``novaclient-dev-loop`` §2) that needs a tool loop, and the reason the
transport-split design works at all: AWS serves MiniMax M2.5 (and Kimi
K2.5/GLM-5) over the **OpenAI-compatible ``bedrock-mantle`` endpoint**
(``https://bedrock-mantle.{region}.api.aws/v1``), which is exactly the
shape :class:`~parrot.flows.dev_loop.dispatchers.llm.LLMCodeDispatcher`'s
loop already speaks.

This dispatcher does **NOT** drive the dev seat through :class:`NovaClient`/
Converse — ``BedrockConverseBase`` exposes no OpenAI-shaped
``_chat_completion``, so the base dispatcher's ``_chat_completion`` would
raise ``DispatchExecutionError("... does not expose chat completion")``
against it. Instead, the injected ``client_factory`` builds a
:class:`~parrot.clients.amazon.nova.mantle.BedrockMantleClient` pointed at the
bedrock-mantle base URL, reusing the inherited tool loop, Redis event
streaming, cwd-safety guard, and output validation unchanged.

FEAT-438 code-review fix: this used to construct a plain
:class:`~parrot.clients.openai.OpenAIClient` here instead of
``BedrockMantleClient``. Since ``OpenAIClient`` carries OpenAI-the-
provider's own ``gpt-*`` defaults (``_default_model``/``_fallback_model``/
``_lightweight_model``), a capacity-error fallback on this dispatcher's
client could have silently retried against a ``gpt-*`` model id on the
bedrock-mantle endpoint — the exact 404 class of bug FEAT-438 exists to
kill, just reached via direct instantiation instead of inheritance.
``BedrockMantleClient`` carries none of those defaults.

## Alias `AbstractCodeReviewDispatcher`

Re-exported from [`parrot.flows.dev_loop.code_review.AbstractCodeReviewDispatcher`](API-Reference-parrot.flows.dev_loop.code_review).

## Alias `AdversarialFinding`

Re-exported from [`parrot.flows.dev_loop.models.AdversarialFinding`](API-Reference-parrot.flows.dev_loop.models).

## Alias `CodeReviewDispatcherFactory`

Re-exported from [`parrot.flows.dev_loop.code_review.CodeReviewDispatcherFactory`](API-Reference-parrot.flows.dev_loop.code_review).

## Alias `CodeReviewFinding`

Re-exported from [`parrot.flows.dev_loop.models.CodeReviewFinding`](API-Reference-parrot.flows.dev_loop.models).

## Alias `CodeReviewVerdict`

Re-exported from [`parrot.flows.dev_loop.models.CodeReviewVerdict`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models).

## Alias `FIXED_TEMPERATURE_MODELS`

Re-exported from [`parrot.flows.dev_loop.models.nova.FIXED_TEMPERATURE_MODELS`](API-Reference-parrot.flows.dev_loop.models.nova).

## Alias `LLMCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.llm.LLMCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers.llm).

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Class `NovaAdversarialReviewDispatcher`

Read-only adversarial second-opinion reviewer on a Bedrock Converse model.

Defaults to Amazon's own ``us.amazon.nova-2-lite-v1:0`` (see
``NOVA_DEFAULT_CONVERSE_MODEL``) rather than a ``us.anthropic.*`` id,
which Bedrock gates behind a per-account Anthropic use-case form;
override with ``DEV_LOOP_NOVA_REVIEW_MODEL``.

Read-only BY CONSTRUCTION: no tools are ever passed to the model. The
diff, acceptance criteria and review question go directly in the
prompt; the model returns the verdict as structured output over a
single :meth:`NovaClient.ask` call (Converse — neither Nova nor
Anthropic models on Bedrock expose Chat Completions, so unlike the dev
seat this reviewer does NOT use bedrock-mantle). Findings are advisory
and must be triaged
(CONFIRM/REJECT/ESCALATE) by the primary worker downstream, mirroring
``CodexAdversarialReviewDispatcher`` (``code_review.py:266-337``).

Unlike every other review dispatcher, there is no underlying
``DevLoopCodeDispatcher`` to delegate to — :meth:`review` drives
``NovaClient.ask()`` directly and reproduces
``AbstractCodeReviewDispatcher.review()``'s degrade-on-infra-error
contract locally (an outage degrades to a *passing* verdict with a
nit-level finding — a known, intentionally inherited property, not a
bug).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `Optional[str]` | `None` |  |
| `review_scope` | `str` | `'uncommitted'` |  |
| `review_base` | `str` | `''` |  |
| `review_commit` | `str` | `''` |  |
| `max_diff_chars` | `Optional[int]` | `None` |  |
| `client` | `Optional[NovaClient]` | `None` |  |

### Method `NovaAdversarialReviewDispatcher.build_review_profile`

`build_review_profile() -> NovaAdversarialReviewProfile`

Returns: `NovaAdversarialReviewProfile`

### Method `NovaAdversarialReviewDispatcher.review`

Run the advisory review directly against ``NovaClient.ask()``.

No tools are passed (``use_tools=False`` explicit, no ``tools``
kwarg). Any exception — diff collection, the Bedrock call itself,
or a structured-output parse failure — degrades to a passing
verdict with a nit-level finding, reproducing
``AbstractCodeReviewDispatcher.review()``'s contract (this class
cannot call ``super().review()`` — there is no underlying
dispatcher to delegate to).

`review(*, brief: BaseModel, run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, round: str = '', labels: Optional[DispatchLabels] = None) -> CodeReviewVerdict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `round` | `str` | `''` |  |
| `labels` | `Optional[DispatchLabels]` | `None` | FEAT-496 — accepted for protocol parity with the ABC's now-updated signature (code-review finding: this seat has no dispatch payload/usage-attribution seat to fold a `judge_id` into, unlike `MantleAdversarialReviewDispatcher`, so it is unused beyond satisfying the contract). |

Returns: `CodeReviewVerdict`

## Alias `NovaAdversarialReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.NovaAdversarialReviewProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `NovaClient`

Re-exported from [`parrot.clients.amazon.nova.NovaClient`](API-Reference-parrot.clients.amazon.nova).

## Alias `NovaCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.NovaCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Class `NovaCodeDispatcher`

Local coding-agent loop bound to Bedrock via the bedrock-mantle endpoint.

Extends ``LLMCodeDispatcher`` to reuse the inherited local tool loop,
Redis event streaming, cwd-safety guard and output validation, while
overriding the completion hooks so requests route through an
OpenAI-compatible client pointed at
``https://bedrock-mantle.{region}.api.aws/v1`` instead of the default
``LLMFactory``-resolved client (which would resolve ``"nova:"`` to
:class:`~parrot.clients.amazon.nova.client.NovaClient`, a Converse-only client
with no chat-completion shape).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_concurrent` | `int` |  |  |
| `redis_url` | `str` |  |  |
| `stream_ttl_seconds` | `int` |  |  |

### Method `NovaCodeDispatcher.dispatch`

`dispatch(*, brief: BaseModel, profile: NovaCodeDispatchProfile, output_model: Type[T], run_id: str, node_id: str, cwd: str, session_host: Optional[SessionHost] = None, labels: Optional[DispatchLabels] = None) -> T`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  |  |
| `profile` | `NovaCodeDispatchProfile` |  |  |
| `output_model` | `Type[T]` |  |  |
| `run_id` | `str` |  |  |
| `node_id` | `str` |  |  |
| `cwd` | `str` |  |  |
| `session_host` | `Optional[SessionHost]` | `None` |  |
| `labels` | `Optional[DispatchLabels]` | `None` |  |

Returns: `T`

## Alias `NovaMechanicalProfile`

Re-exported from [`parrot.flows.dev_loop.models.NovaMechanicalProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `RUNTIME_OPENAI_MODELS`

Re-exported from [`parrot.flows.dev_loop.models.nova.RUNTIME_OPENAI_MODELS`](API-Reference-parrot.flows.dev_loop.models.nova).

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `T`

Re-exported from [`parrot.flows.dev_loop.dispatchers._shared.T`](API-Reference-parrot.flows.dev_loop.dispatchers._shared).

## Alias `bare_model_id`

Re-exported from [`parrot.flows.dev_loop.models.nova.bare_model_id`](API-Reference-parrot.flows.dev_loop.models.nova).

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Alias `effective_max_tokens`

Re-exported from [`parrot.flows.dev_loop.models.nova.effective_max_tokens`](API-Reference-parrot.flows.dev_loop.models.nova).

## Function `summarize_pr_changes`

Return a short "Summary of changes" markdown block, or ``""`` on any failure.

Issues exactly one no-tools ``NovaClient.ask()`` call on the model
resolved from ``DEV_LOOP_NOVA_MECHANICAL_MODEL`` (default:
``us.amazon.nova-2-lite-v1:0``). Never raises — the caller (``_build_body_async`` on the handoff
nodes) falls back to the deterministic template alone when this
returns an empty string. Short-circuits (no network attempt at all)
when no Nova/Bedrock credential is configured (code-review fix: a
fully unconfigured deployment must not pay a real connection/DNS
attempt — up to ``timeout_seconds`` — on every single PR; see
:func:`_has_nova_credentials`).

`summarize_pr_changes(context: str, *, profile: Optional[NovaMechanicalProfile] = None, logger: Optional[logging.Logger] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` | `str` |  | The deterministic PR body text already assembled by the node's own ``_build_body`` (files changed, QA evidence, synthesis) — the mechanical seat summarizes already-known structured facts into prose; it is not given raw git access. |
| `profile` | `Optional[NovaMechanicalProfile]` | `None` | The mechanical-seat profile (model, ``max_tokens``, ``timeout_seconds``). Defaults to :class:`NovaMechanicalProfile`'s own defaults when omitted. |
| `logger` | `Optional[logging.Logger]` | `None` | Logger used to warn on failure. Defaults to this module's logger. |

Returns: `str` — The summary text (no heading — the caller supplies ``## Summary of changes``), or ``""`` on any exception, timeout, missing credentials, or empty model response.
