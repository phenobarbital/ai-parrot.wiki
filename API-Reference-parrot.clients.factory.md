# parrot.clients.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/clients/factory.py)

LLM client factory: string-spec parsing + provider discovery/catalogue.

FEAT-523 (TASK-2854): core no longer statically imports any concrete
provider client at module scope, and no longer knows about any provider
by name — ``SUPPORTED_CLIENTS`` is a lazily-populated registry, filled in
by :func:`_discover` purely from **entry points**
(``importlib.metadata.entry_points(group="parrot.clients")``): each
installed satellite distribution (``ai-parrot-client-<provider>``)
declares one entry point per provider key; the value is a zero-arg loader
(``EntryPoint.load``) resolved lazily, exactly like the pre-existing
``_lazy_*`` closures this module used to hand-write before TASK-2847.

TASK-2847..2853 introduced and then emptied out a second, transitional
source — an in-core provider walk (``_IN_CORE_PROVIDERS``) for providers
that still lived inside ``ai-parrot`` core while their satellite
extraction was in flight. That tuple and its consuming branch in
:func:`_discover` are gone as of this task: with all 15 providers
extracted, entry points are the only source, and a venv with zero
satellites installed now genuinely sees zero registered providers
(``LLMFactory.list_providers() == {}``), rather than falling back to
importing anything from ``ai-parrot`` itself.

Discovery is intentionally **not** run eagerly at import time — importing
``parrot.clients.factory`` must never import any provider, satellite or
not. Instead, ``SUPPORTED_CLIENTS`` is a small ``dict`` subclass that
triggers :func:`_discover` lazily, on first read (``in``, ``[]``, ``.get``,
``.keys()``, ``.items()``, ``.values()``, iteration, ``len()``) — this
keeps every existing ``from parrot.clients.factory import SUPPORTED_CLIENTS``
call site (there are about a dozen across core/server/pipelines) working
unchanged, whether they read it inline or hold on to the imported name.

## Alias `AbstractClient`

Re-exported from [`parrot.clients.base.AbstractClient`](API-Reference-parrot.clients.base).

## Class `LLMFactory`

Factory for creating LLM client instances from string specifications.

Supports formats:
- "provider:model" → e.g. "groq:llama-3.3-70b-versatile"
- "provider" → uses default model for provider
- Direct client class or instance

### Method `LLMFactory.parse_llm_string`

Parse LLM string in format 'provider:model' or 'provider'.

`parse_llm_string(llm: str) -> Tuple[str, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm` | `str` |  | String like "groq:llama-3.3-70b" or "anthropic" |

Returns: `Tuple[str, Optional[str]]` — Tuple of (provider, model_or_None)

### Method `LLMFactory.supported_clients`

Discover-then-return ``SUPPORTED_CLIENTS``.

Prefer this over importing ``SUPPORTED_CLIENTS`` directly when the
call site needs a guaranteed-populated snapshot without relying on
the lazy-dict read hooks (e.g. before handing the mapping to
something that only ever calls plain ``dict`` methods on it).

`supported_clients() -> Dict[str, Any]`

Returns: `Dict[str, Any]`

### Method `LLMFactory.list_providers`

Return every discovered provider key mapped to the installed
satellite distribution name that supplied it. Empty with zero
``ai-parrot-client-*`` satellites installed.

`list_providers() -> Dict[str, str]`

Returns: `Dict[str, str]`

### Method `LLMFactory.list_models`

Return the active/deprecated model catalogue for ``provider``.

`list_models(provider: str) -> Dict[str, list]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  | A provider key registered in ``SUPPORTED_CLIENTS``. |

Returns: `Dict[str, list]` — ``{"active": [...model values...], "deprecated": [...aliases...]}``

Raises:

- `ImportError` — If ``provider`` is not a known key.

### Method `LLMFactory.create`

Create an LLM client instance from string specification.

`create(llm: str, model_args: Optional[Dict[str, Any]] = None, tool_manager: Optional[Any] = None, **kwargs) -> AbstractClient`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm` | `str` |  | LLM specification string ("provider:model" or "provider") |
| `model_args` | `Optional[Dict[str, Any]]` | `None` | Dict with temperature, top_k, top_p, max_tokens, etc. |
| `tool_manager` | `Optional[Any]` | `None` | Optional ToolManager to attach |
| `**kwargs` |  | `{}` | Additional parameters for client initialization |

Returns: `AbstractClient` — Initialized AbstractClient instance

## Attribute `PROVIDER_BACKEND`

Type: `Dict[str, str]`

## Attribute `SUPPORTED_CLIENTS`

Type: `Dict[str, Any]`

## Attribute `logger`
