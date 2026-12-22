# parrot.knowledge.wiki.claude_code

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/claude_code/__init__.py)

Claude Code integration for the LLM Wiki (FEAT-260 follow-up).

Installs the repository knowledge graph as coding-assistant
infrastructure, graphify-style:

- ``parrot claude install`` — writes a managed CLAUDE.md section, a
  PreToolUse nudge hook, the ``/parrotwiki`` slash command, and an
  optional git ``post-commit`` auto-upsert hook;
- ``wikitoolkit claude-hook`` — the PreToolUse hook runtime that
  nudges the assistant toward ``wikitoolkit query "<question>"``
  before search-style tool calls.

## Exports

This package resolves its public names from its submodules, so they are documented on the
pages listed below rather than here.

- `install_claude_integration`
- `integration_status`
- `uninstall_claude_integration`

## Submodules

- [`parrot.knowledge.wiki.claude_code.assets`](API-Reference-parrot.knowledge.wiki.claude_code.assets)
- [`parrot.knowledge.wiki.claude_code.bookstore`](API-Reference-parrot.knowledge.wiki.claude_code.bookstore)
- [`parrot.knowledge.wiki.claude_code.bookstore_assets`](API-Reference-parrot.knowledge.wiki.claude_code.bookstore_assets)
- [`parrot.knowledge.wiki.claude_code.cli`](API-Reference-parrot.knowledge.wiki.claude_code.cli)
- [`parrot.knowledge.wiki.claude_code.compaction`](API-Reference-parrot.knowledge.wiki.claude_code.compaction)
- [`parrot.knowledge.wiki.claude_code.hook`](API-Reference-parrot.knowledge.wiki.claude_code.hook)
- [`parrot.knowledge.wiki.claude_code.installer`](API-Reference-parrot.knowledge.wiki.claude_code.installer)
- [`parrot.knowledge.wiki.claude_code.welcome`](API-Reference-parrot.knowledge.wiki.claude_code.welcome)
