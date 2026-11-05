# parrot.agents.codex_code

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/agents/codex_code.py)

OpenAI Codex-backed agent target for the Agent CLI Daemon (agentd).

Serves an :class:`~parrot.bots.agent.Agent` whose LLM is an
:class:`~parrot.clients.openai.codex_agent.OpenAICodexClient`, so turns can be
delegated to the local Codex runtime authenticated with the credentials the
``codex`` CLI already has installed.

## Function `make_agent`

Build a Codex-backed agent for ``parrot serve``.

Pass ``llm="openai-codex:<model>"`` or ``llm="codex-agent:<model>"`` in
the agent kwargs so the bot resolves :class:`OpenAICodexClient`.

`make_agent(force_local_auth: bool | None = None, **kwargs: Any) -> Agent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `force_local_auth` | `bool \| None` | `None` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Agent`

## Function `sanitize_codex_environment`

Remove env entries that break or override the spawned Codex runtime.

`sanitize_codex_environment(force_local_auth: bool = True) -> dict[str, list[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `force_local_auth` | `bool` | `True` | When ``True`` (the default), drop environment variables that can make Codex prefer an API key/token over the credentials stored by the installed Codex CLI. |

Returns: `dict[str, list[str]]` — Mapping with ``invalid`` env names and dropped ``auth`` override names.
