# parrot.knowledge.wiki.llm_resolve

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/llm_resolve.py)

Lazy optional wiki model resolution without CLI/store import dependencies.

## Alias `PageIndexLLMAdapter`

Re-exported from [`parrot.knowledge.pageindex.llm_adapter.PageIndexLLMAdapter`](API-Reference-parrot.knowledge.pageindex.llm_adapter).

## Function `resolve_optional_llm`

Resolve explicit environment settings or allowed CLI detection, fail safely.

The first non-empty setting in ``env_names`` wins. Otherwise a coding-agent CLI
is auto-detected unless ``PARROT_NO_AUTO_LLM`` is set. Heavy imports happen lazily
inside this function. Any failure returns ``None`` after a logged diagnostic that
never includes the raw exception text (it may carry credentials).

`resolve_optional_llm(env_names: Sequence[str], *, purpose: str, logger: logging.Logger) -> PageIndexLLMAdapter | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env_names` | `Sequence[str]` |  | Setting names to consult in order. |
| `purpose` | `str` |  | Short description used in diagnostics. |
| `logger` | `logging.Logger` |  | Logger receiving diagnostics. |

Returns: `PageIndexLLMAdapter | None` — A ready adapter, or ``None`` when no model is available.
