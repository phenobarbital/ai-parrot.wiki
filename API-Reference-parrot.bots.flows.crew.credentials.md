# parrot.bots.flows.crew.credentials

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/bots/flows/crew/credentials.py)

Default Google credential for handler-built AgentCrews.

FEAT-575. Crews created and executed through the AgentCrew HTTP handlers bill
their Google traffic to the process-wide ``GOOGLE_API_KEY``, which makes
crew-builder usage impossible to meter or rotate separately. This module
resolves ``CREW_GOOGLE_API_KEY`` (``CREW_AI_KEY`` is its legacy alias) and classifies an agent's
raw LLM declaration so the crew build paths can inject it.

Nothing here mutates a ``CrewDefinition``, and the key value is never logged.

## Attribute `GOOGLE_PROVIDER_KEYS`

Type: `frozenset[str]`

## Function `apply_google_api_key`

Inject ``api_key`` into a constructed, unconfigured agent's LLM kwargs.

Rebinds ``agent._llm_kwargs`` to a NEW dict rather than mutating it. The
existing dict is the very object held by ``AgentDefinition.config["llm_kwargs"]``
(``abstract.py:516`` assigns by reference), which is persisted to Redis and
returned by ``GET /api/v1/crew`` — mutating it would leak the credential.

Must be called after the agent is constructed and before ``configure()``.
An agent that builds its client inside ``__init__``, or that overrides
``configure()`` to ignore ``_llm_kwargs``, will not pick the key up.

`apply_google_api_key(agent: Any, api_key: Optional[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Any` |  | A constructed, not-yet-configured agent. Non-``AbstractBot`` objects are a no-op. |
| `api_key` | `Optional[str]` |  | The credential to inject. Falsy values are a no-op. |

Returns: `bool` — ``True`` when the key was injected, ``False`` otherwise.

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Function `get_crew_google_api_key`

Return ``CREW_GOOGLE_API_KEY`` -> ``CREW_AI_KEY`` -> ``None``.

Reads ``parrot.conf.CREW_AI_KEY`` through the module object (never a
from-import) so a monkeypatched value is honoured. Logs a single warning
per process when the key is unset; the key value is never logged.

`get_crew_google_api_key() -> Optional[str]`

Returns: `Optional[str]` — The configured crew Google API key, or ``None`` when it is unset/empty.

## Function `has_explicit_google_credential`

Report whether ``kwargs`` carries an explicit Google credential signal.

True when any of ``api_key``/``credentials_file``/``credentials`` is truthy,
or ``vertexai`` is truthy (see ``wiki/bots/crew_handler.md`` "Precedence").

`has_explicit_google_credential(kwargs: Mapping[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `kwargs` | `Mapping[str, Any]` |  | Client / LLM keyword arguments to inspect (never mutated). |

Returns: `bool` — ``True`` when the caller brought their own credential.

## Function `is_google_llm`

Report whether an agent's raw LLM declaration resolves to a Google provider.

`is_google_llm(llm: Any, default_provider: Optional[str] = 'google') -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm` | `Any` |  | The agent's ``_llm_raw`` value — a ``provider[:model]`` string, an ``AbstractClient`` subclass, an ``AbstractClient`` instance, or ``None``. |
| `default_provider` | `Optional[str]` | `'google'` | The provider used when ``llm`` is ``None`` (the bot's ``_default_llm``, which is ``"google"``). |

Returns: `bool` — ``True`` only for a Google provider string, a Google client **class**, or ``None`` with a Google ``default_provider``. A client *instance* and any other callable are always ``False`` — a live instance carries its own credentials.

## Attribute `logger`
