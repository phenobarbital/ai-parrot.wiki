# parrot.llm_defaults

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/llm_defaults.py)

Per-component LLM defaults (FEAT-796).

Resolves ``<COMPONENT>_LLM`` -> ``DEFAULT_LLM`` -> builtin (all ``provider:model``) and
``<COMPONENT>_<PROVIDER>_API_KEY`` -> legacy vars -> ``None``. Key values are never logged.

## Class `ComponentLLM`

Resolved provider/model for a component plus where it came from.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |
| `model` | `str` |  |  |
| `source` | `Literal['component', 'global', 'builtin']` |  |  |

## Alias `conf`

Re-exported from [`parrot.conf`](API-Reference-parrot).

## Function `provider_key_token`

``google``/``gemini-live``/``google-compat`` -> ``GOOGLE``; else upper snake case.

`provider_key_token(provider: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `provider` | `str` |  |  |

Returns: `str`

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
