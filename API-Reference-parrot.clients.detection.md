# parrot.clients.detection

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/clients/detection.py)

Safe, non-invasive detection of a usable coding-agent CLI LLM.

Never imports a provider SDK, never spawns a subprocess, never makes a
network call — only entry-point discovery (``LLMFactory.list_providers()``)
and ``shutil.which()`` on the CLI binary.

## Alias `LLMFactory`

Re-exported from [`parrot.clients.factory.LLMFactory`](API-Reference-parrot.clients.factory).

## Function `detect_coding_agent_llm`

Detect an available coding-agent CLI and return its default LLMFactory spec.

Checks Claude Code first, then Codex. Never imports a provider SDK and
never spawns a subprocess — only entry-point discovery
(``LLMFactory.list_providers()``) and ``shutil.which`` on the CLI binary.

`detect_coding_agent_llm() -> Optional[str]`

Returns: `Optional[str]` — ``"claude-code:claude-haiku-4-5-20251001"`` if a Claude Code CLI session looks usable; ``"codex-code:gpt-5.1-codex"`` if only Codex does; ``None`` if neither is detected.
