# parrot.knowledge.wiki.entry

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/entry.py)

Light console-script entry point for ``wikitoolkit`` (FEAT-595).

``wikitoolkit claude-hook`` runs before every matching Claude Code tool
call, so it must not import the click CLI (~240 ms). This dispatcher
imports only :mod:`sys` at module level: the hook subcommand goes straight
to the hook runtime, and every other invocation is handed to the regular
click CLI unchanged.

## Attribute `HOOK_ARGV`

## Function `main`

Dispatch ``claude-hook`` to the light hook runtime, anything else to the click CLI.

`main() -> None`
