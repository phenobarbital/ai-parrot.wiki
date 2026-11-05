# parrot.integrations.utils

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/utils.py)

Shared utilities for integration wrappers (Telegram, MS Teams, etc.).

## Function `parse_kwargs`

Parse 'key=val key2="quoted val"' into a kwargs dict.

Non key=val tokens become positional: arg0, arg1, etc.

`parse_kwargs(text: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The argument string to parse. |

Returns: `dict` — Dict of parsed keyword arguments.
