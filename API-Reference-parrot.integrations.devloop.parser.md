# parrot.integrations.devloop.parser

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/devloop/parser.py)

``/devloop`` text → :class:`DevLoopCommand` (spec §3 Module 5, FEAT-555).

## Alias `CommandSyntaxError`

Re-exported from [`parrot.integrations.devloop.models.CommandSyntaxError`](API-Reference-parrot.integrations.devloop.models).

## Alias `DevLoopCommand`

Re-exported from [`parrot.integrations.devloop.models.DevLoopCommand`](API-Reference-parrot.integrations.devloop.models).

## Attribute `USAGE`

## Function `parse_command`

Parse the slash-command text.

`parse_command(text: str) -> DevLoopCommand`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The raw text following ``/devloop`` in Slack. |

Returns: `DevLoopCommand` — The parsed :class:`DevLoopCommand`.

Raises:

- `CommandSyntaxError` — empty text, unknown flag, bad ``--type``/``--base``
value, missing prompt or missing ``--type`` for a dispatch,
``cancel`` without a run id. Slack caps slash-command text at
3000 characters; that limit is not enforced here — it is
Slack's own truncation, not this parser's concern.
