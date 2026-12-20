# parrot.knowledge.wiki.glossary.hook

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/glossary/hook.py)

Prompt-time glossary injection for coding hosts (FEAT-917).

This module intentionally uses only the standard library and the glossary's
standard-library modules because it runs for every submitted prompt.

## Alias `GlossaryMatcher`

Re-exported from [`parrot.knowledge.wiki.glossary.matcher.GlossaryMatcher`](API-Reference-parrot.knowledge.wiki.glossary.matcher).

## Attribute `HOOK_SUBCOMMAND`

## Attribute `HOSTS`

## Attribute `TIME_BUDGET_SECONDS`

## Attribute `TOOL_HINT`

## Function `build_envelope`

Build the JSON object ``host`` expects for additional model context.

`build_envelope(host: str, block: str) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` |  | Coding host receiving the glossary block. |
| `block` | `str` |  | Rendered glossary XML block. |

Returns: `dict[str, Any]` — The host-specific hook response.

Raises:

- `ValueError` — If ``host`` is not one of the supported coding hosts.

## Function `extract_prompt`

Return the submitted prompt for ``host`` when this event should inject.

`extract_prompt(host: str, payload: Mapping[str, Any]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `str` |  | Coding host that submitted the event. |
| `payload` | `Mapping[str, Any]` |  | JSON payload received from the host hook. |

Returns: `Optional[str]` — The prompt text, or ``None`` when the payload is not applicable. Agy invokes this hook before every model invocation, so only invocation number zero is eligible.

## Alias `find_repo_plane_dir`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.find_repo_plane_dir`](API-Reference-parrot.knowledge.wiki.glossary.bank).

## Function `host_from_argv`

Parse ``--host X`` or ``--host=X`` and return a known host.

`host_from_argv(argv: Sequence[str]) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str]` |  | Arguments following the ``glossary-hook`` subcommand. |

Returns: `Optional[str]` — The requested host, or ``None`` for a missing, malformed, or unknown host option.

## Alias `load_bank`

Re-exported from [`parrot.knowledge.wiki.glossary.bank.load_bank`](API-Reference-parrot.knowledge.wiki.glossary.bank).

## Attribute `logger`

## Alias `render_glossary_block`

Re-exported from [`parrot.knowledge.wiki.glossary.render.render_glossary_block`](API-Reference-parrot.knowledge.wiki.glossary.render).

## Function `run_prompt_hook`

Read a host payload, emit glossary context when matched, and always return zero.

`run_prompt_hook(host: Optional[str], stdin: Optional[TextIO] = None, stdout: Optional[TextIO] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `host` | `Optional[str]` |  | Coding host selected from the command line. |
| `stdin` | `Optional[TextIO]` | `None` | Optional input stream override for tests. |
| `stdout` | `Optional[TextIO]` | `None` | Optional output stream override for tests. |

Returns: `int` — Always ``0`` so glossary failures cannot interrupt a coding session.
