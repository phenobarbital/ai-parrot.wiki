# parrot.knowledge.bookstore._llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/bookstore/_llm.py)

Shared LLM resolution for the bookstore CLI and MCP server.

The model is configured via environment variables (or an explicit CLI
flag) as an ``LLMFactory`` spec string:

- ``PARROT_BOOKSTORE_LLM`` — heavy model, e.g. ``"google:gemini-3.8-flash"``
  or ``"anthropic:claude-sonnet-5"``.
- ``PARROT_BOOKSTORE_LLM_LIGHT`` — optional cheap model **id** for
  PageIndex helper calls. Must belong to the same provider as the heavy
  model: ``PageIndexToolkit`` pairs the heavy adapter's client with this
  id (see ``wiki/cli.py:_build_adapters`` for the same constraint).

When ``PARROT_BOOKSTORE_LLM`` is unset, this module auto-detects an
available coding-agent CLI session (Claude Code preferred, falling back
to Codex — see ``parrot.clients.detection.detect_coding_agent_llm``) and
defaults to it, logging a visible warning naming the auto-selected spec.
Set ``PARROT_NO_AUTO_LLM`` to disable this auto-detection.

When no coding-agent CLI is detected, the module defaults to
``google:<GoogleModel.GEMINI_3_5_FLASH>`` (resolved from the enum so the
value tracks model renames). Set ``PARROT_NO_AUTO_LLM=1`` to skip both
auto-detection and this default and run degraded.

When nothing is configured (auto-detection disabled and the google
client package is not installed) the bookstore runs degraded
(BM25/catalog only) — that is a supported mode, not an error.

Heavy parrot imports happen lazily inside the functions, under a
stdout→stderr redirect, so this module is safe to import from the MCP
server (stdout purity) and keeps fast CLI commands fast.

## Attribute `ENV_LLM`

## Attribute `ENV_LLM_LIGHT`

## Attribute `logger`

## Function `resolve_adapter`

Build the PageIndex adapter from a spec or the environment.

`resolve_adapter(llm_spec: Optional[str] = None, lightweight_model: Optional[str] = None) -> tuple[Optional[Any], Optional[str], Optional[Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `llm_spec` | `Optional[str]` | `None` | Explicit ``provider:model`` spec; falls back to ``PARROT_BOOKSTORE_LLM``. |
| `lightweight_model` | `Optional[str]` | `None` | Explicit light model id; falls back to ``PARROT_BOOKSTORE_LLM_LIGHT``. |

Returns: `tuple[Optional[Any], Optional[str], Optional[Any]]` — ``(adapter, lightweight_model, client)`` — all ``None`` when no model is configured or the provider cannot be constructed (a warning is logged; the caller runs degraded).
