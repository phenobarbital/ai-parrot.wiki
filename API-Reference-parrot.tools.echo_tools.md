# parrot.tools.echo_tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/tools/echo_tools.py)

Lightweight diagnostic tools for smoke-testing the agent pipeline.

Provides a single ``get_current_datetime`` tool with zero external
dependencies — suitable for integration tests that verify tool-calling,
guardrails, and the full bot.ask() round-trip without touching any
production service.

## Function `get_current_datetime`

Return the current UTC date and time in ISO-8601 format.

Use this tool whenever the user asks for the current date, time,
or both.  The returned string follows the ``YYYY-MM-DDTHH:MM:SSZ``
pattern.

`get_current_datetime() -> str`

Returns: `str` — The current UTC timestamp, e.g. ``2026-08-07T22:30:00Z``.

## Alias `tool`

Re-exported from [`parrot.tools.decorators.tool`](API-Reference-parrot.tools.decorators).
