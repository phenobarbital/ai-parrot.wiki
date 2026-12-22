# parrot.bots.prompts.agent_context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/prompts/agent_context.py)

AgentContextLoader and AGENT_CONTEXT_LAYER for provider-agnostic prompt caching.

FEAT-181 — Provider-Agnostic Prompt Caching (Module 3).

Provides:
- ``load_agent_context(agent_id)`` — sync function with mtime-based LRU cache.
- ``AGENT_CONTEXT_LAYER`` — CONFIGURE-phase, cacheable=True PromptLayer that
  renders per-agent context files into the system prompt prefix.

Usage pattern in AbstractBot (TASK-1220):
    1. During configure(), call ``load_agent_context(self.name)`` and put the
       result in the context dict as ``agent_context_content``.
    2. The AGENT_CONTEXT_LAYER condition skips rendering when the value is empty.

## Alias `AGENT_CONTEXT_DIR`

Re-exported from [`parrot.conf.AGENT_CONTEXT_DIR`](API-Reference-parrot.conf).

## Attribute `AGENT_CONTEXT_LAYER`

## Alias `PromptLayer`

Re-exported from [`parrot.bots.prompts.layers.PromptLayer`](API-Reference-parrot.bots.prompts.layers).

## Alias `RenderPhase`

Re-exported from [`parrot.bots.prompts.layers.RenderPhase`](API-Reference-parrot.bots.prompts.layers).

## Function `load_agent_context`

Load the per-agent context file for the given agent ID.

Reads ``<AGENT_CONTEXT_DIR>/<agent_id>.md`` and returns its content as a
string. Results are cached by ``(path, st_mtime)`` so file changes are
detected on the next call without restarting the process.

Missing files return an empty string (no error raised). This allows
agents without a dedicated context file to work silently.

The agent context directory is created lazily on first call to avoid
side effects at import time (read-only container filesystems, tests).

`load_agent_context(agent_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  | The agent's unique identifier (used as the filename stem). |

Returns: `str` — File content as a string, or ``""`` if the file does not exist.

## Function `read_text_cached`

Public mtime-keyed cached text read (FEAT-321).

Thin wrapper that stats ``path`` and delegates to the shared
:func:`_read_cached` LRU cache, so callers outside this module (e.g. the
identity loader) reuse the same cache instead of maintaining their own.

Security: resolves the path and verifies it stays under the agent-context
directory when called from ``load_agent_context``. External callers are
expected to pass paths they have already validated.

`read_text_cached(path: Union[str, Path]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Union[str, Path]` |  | Path to the file to read. |

Returns: `str` — UTF-8 decoded file contents, or ``""`` when the file does not exist or cannot be statted.
