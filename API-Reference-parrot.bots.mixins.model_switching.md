# parrot.bots.mixins.model_switching

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/mixins/model_switching.py)

ModelSwitchingMixin — dual-LLM model switching for AbstractBot.

Adds the ability to configure a **secondary** LLM client next to the bot's
primary one, and use it in one of two modes:

- **fallback**: the primary client serves every call; when it raises, the
  same call is retried once on the secondary client (cross-provider
  failover — complementary to the client-level same-provider
  ``fallback_model`` retries). Since FEAT-968 this mode is served by
  ``AbstractBot.resilience``: the mixin only translates its configuration
  into ``resilience.secondary_llm``.
- **contrastive**: both clients answer the same prompt concurrently and the
  results are merged into a single :class:`~parrot.models.responses.AIMessage`
  whose ``metadata['model_switching']`` attributes each answer to the model
  that produced it.

The mixin hooks the ``get_client()`` / ``execute_llm_call()`` extension
points on :class:`~parrot.bots.abstract.AbstractBot` — the same cooperative
pattern used by ``IntentRouterMixin`` (``_resolve_output_mode``) and
``SkillRegistryMixin`` (``post_configure``).

Usage::

    from parrot.bots.agent import Agent
    from parrot.bots.mixins import ModelSwitchingMixin, ModelSwitchMode

    class ResearchAgent(ModelSwitchingMixin, Agent):
        pass

    agent = ResearchAgent(
        llm="google:gemini-3.8-flash",
        secondary_llm="anthropic:claude-sonnet-5",
        model_switch_mode=ModelSwitchMode.CONTRASTIVE,
    )

Streaming (FEAT-968): ``ask_stream`` is guarded at the first chunk only — when the primary fails (or
exceeds ``resilience.timeout``) before yielding anything, the secondary's stream is used instead. Once a
chunk has been yielded the stream is a passthrough. In ``contrastive`` mode ``ask_stream`` uses the primary.

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Alias `BudgetError`

Re-exported from [`parrot.core.exceptions.BudgetError`](API-Reference-parrot.core.exceptions).

## Alias `CompletionUsage`

Re-exported from [`parrot.models.basic.CompletionUsage`](API-Reference-parrot.models.basic).

## Class `ModelSwitchMode`

How the secondary LLM client participates in a call.

## Class `ModelSwitchingMixin`

Mixin to add dual-LLM model switching to any bot or agent.

Mix in **before** the bot class so the MRO reaches this class first::

    class MyAgent(ModelSwitchingMixin, Agent):
        ...

The merged response always carries a ``metadata['model_switching']``
payload attributing which model produced what, e.g. for contrastive::

    {
        "mode": "contrastive",
        "responses": [
            {"role": "primary", "provider": "google", "model": "...",
             "output": "...", "usage": {...}, "response_time": 1.2},
            {"role": "secondary", ...},
        ],
    }

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_model_switching` | `bool` | Master switch. When ``False`` the mixin is a pure passthrough. Default ``True``. |
| `model_switch_mode` | `ModelSwitchMode` | :class:`ModelSwitchMode` (or its string value) selecting fallback or contrastive behavior. Default ``fallback``. |
| `secondary_llm` | `Union[str, dict, AbstractClient, None]` | Specification of the secondary client, in any format :meth:`~parrot.bots.abstract.AbstractBot._resolve_llm_config` accepts — ``"provider:model"`` string, ``AbstractClient`` subclass or instance, or a ``model_config`` dict. Default ``None`` (switching disabled until provided). |

### Method `ModelSwitchingMixin.execute_llm_call`

Run the LLM call, serving ``contrastive`` mode here and delegating the rest to the bot.

``contrastive`` mode with a secondary client and ``method == "ask"`` runs
:meth:`_contrastive_call`. Everything else goes to ``super().execute_llm_call`` — in ``fallback``
mode the bot (``AbstractBot.resilience``) performs the cross-provider fallback.

`execute_llm_call(client: AbstractClient, method: str = 'ask', **llm_kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `AbstractClient` |  | The already-entered primary client. |
| `method` | `str` | `'ask'` | Client coroutine name (only ``"ask"`` is switched). |
| `**llm_kwargs` | `Any` | `{}` | Keyword arguments for the client call. |

Returns: `Any` — The (possibly merged/annotated) ``AIMessage``.

## Alias `ResiliencePolicy`

Re-exported from [`parrot.clients.models.ResiliencePolicy`](API-Reference-parrot.clients.models).

## Alias `find_public_error`

Re-exported from [`parrot.exceptions.find_public_error`](API-Reference-parrot.exceptions).
