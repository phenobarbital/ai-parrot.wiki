# parrot_tools.bloomberg

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/bloomberg.py)

## Class `BloombergTool`

Tool for fetching news from Bloomberg RSS feeds.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[AbstractToolArgsSchema]` |  |
| `FEED_URLS` | `Dict[str, str]` |  |

## Class `BloombergToolArgsSchema`

Schema for Bloomberg tool arguments.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `category` | `str` |  |
| `limit` | `int` |  |
