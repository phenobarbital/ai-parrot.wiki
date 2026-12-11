# parrot.llm_defaults

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/llm_defaults.py)

Per-component LLM defaults (FEAT-796).

Resolves ``<COMPONENT>_LLM`` -> ``DEFAULT_LLM`` -> builtin (all ``provider:model``) and
``<COMPONENT>_<PROVIDER>_API_KEY`` -> legacy vars -> ``None``. Key values are never logged.

## Attribute `COMPONENTS`

Type: `tuple[str, ...]`

## Class `ComponentLLM`

Resolved provider/model for a component plus where it came from.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `model` | `str` |  |  |
| `source` | `Literal['component', 'global', 'builtin', 'agent']` |  |  |

## Function `agent_env_token`

Return an environment-variable token derived from an agent name.

`agent_env_token(name: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The agent's name. |

Returns: `str` — Upper-case ``name`` with non-alphanumeric runs replaced by ``_``.

## Function `apply_component_api_key`

Inject a component API key into an unconfigured agent.

`apply_component_api_key(agent: Any, component: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `Any` |  | Agent exposing raw LLM and LLM keyword attributes. |
| `component` | `str` |  | Component whose configured default key is injected. |

Returns: `bool` — ``True`` if a key was injected into a rebound kwargs dictionary.

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Function `is_component_default_key`

Report whether a key is configured as a component default.

`is_component_default_key(api_key: Optional[str], provider: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `api_key` | `Optional[str]` |  | Candidate API key value. |
| `provider` | `str` |  | Provider whose component-default keys are checked. |

Returns: `bool` — ``True`` when the candidate equals a configured component-default key.

## Attribute `logger`

## Function `provider_key_token`

``google``/``gemini-live``/``google-compat`` -> ``GOOGLE``; else upper snake case.

`provider_key_token(provider: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |

Returns: `str`

## Function `resolve_agent_api_key`

Return an agent-specific provider API key, if configured.

`resolve_agent_api_key(name: str, provider: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The agent name used to derive the environment-variable token. |
| `provider` | `str` |  | Provider name used to derive the credential key token. |

Returns: `Optional[str]` — The configured key or ``None``. The key is never logged.

## Function `resolve_agent_llm`

Resolve an agent-specific model declaration.

`resolve_agent_llm(name: str, *, default_provider: str) -> Optional[ComponentLLM]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The agent name used to derive the environment-variable token. |
| `default_provider` | `str` |  | Provider used for a bare model declaration. |

Returns: `Optional[ComponentLLM]` — The resolved agent model, or ``None`` when it is unset.

Raises:

- `ValueError` — If the configured model declaration is invalid.

## Function `resolve_component_api_key`

First set ``<C>_<TOKEN>_API_KEY`` for C in ``components``, then ``legacy`` vars, else None.

`resolve_component_api_key(components: Sequence[str], provider: str, *, legacy: Sequence[str] = ()) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `components` | `Sequence[str]` |  |  |
| `provider` | `str` |  |  |
| `legacy` | `Sequence[str]` | `()` |  |

Returns: `Optional[str]`

## Function `resolve_component_llm`

Resolve ``<COMPONENT>_LLM`` -> ``DEFAULT_LLM`` -> ``builtin``.

`resolve_component_llm(component: str, *, builtin: str) -> ComponentLLM`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `component` | `str` |  |  |
| `builtin` | `str` |  |  |

Returns: `ComponentLLM`
