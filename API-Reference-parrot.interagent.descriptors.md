# parrot.interagent.descriptors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/interagent/descriptors.py)

Media types and bounded descriptors shown to an LLM instead of payload bytes.

## Class `HandleDescriptor`

Bounded artifact metadata suitable for inclusion in an LLM context.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `media_type` | `MediaType` |  |  |
| `byte_size` | `int` |  |  |
| `summary` | `dict[str, Any]` |  |  |

## Attribute `MAX_SUMMARY_CHARS`

## Class `MediaType`

Registered artifact media types.
