# parrot.knowledge.wiki.entry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/entry.py)

Light console-script entry point for ``wikitoolkit`` (FEAT-595, FEAT-917).

``wikitoolkit claude-hook`` runs before every matching Claude Code tool
call, so it must not import the click CLI (~240 ms). This dispatcher
imports only :mod:`sys` at module level: both hook subcommands go straight
to their runtimes, and every other invocation is handed to the regular click
CLI unchanged.

## Attribute `GLOSSARY_HOOK_SUBCOMMAND`

## Attribute `HOOK_ARGV`

## Function `main`

Dispatch hook subcommands to light runtimes, anything else to the click CLI.

`main() -> None`
