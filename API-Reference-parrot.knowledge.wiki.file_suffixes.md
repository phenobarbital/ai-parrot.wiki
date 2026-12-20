# parrot.knowledge.wiki.file_suffixes

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/file_suffixes.py)

File-suffix sets shared by the repo scanner and the Claude Code hook.

Stdlib-only on purpose: the ``PreToolUse`` hook imports these on every
tool call, so this module must never import pydantic, the scanners or the
store (FEAT-595).

## Attribute `CODE_SUFFIXES`

Type: `frozenset[str]`

## Attribute `DOC_SUFFIXES`

Type: `frozenset[str]`
