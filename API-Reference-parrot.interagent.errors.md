# parrot.interagent.errors

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/interagent/errors.py)

Typed protocol errors shared by Squawk (FEAT-746) and Roost (FEAT-747).

## Class `SquawkError`

Typed protocol error.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `SquawkErrorCode` |  | Wire-level error code. |
| `detail` | `str` | `''` | Short, sanitized audit string without policy internals or payloads. |
| `payload` | `dict[str, Any] \| None` | `None` | Structured extra data. ``STALE_CONTRACT`` carries the current category here. |

## Class `SquawkErrorCode`

Wire-level error codes used as the primary failure signal.
