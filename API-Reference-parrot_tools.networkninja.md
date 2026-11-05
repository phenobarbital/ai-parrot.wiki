# parrot_tools.networkninja

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/networkninja.py)

NetworkNinja API Tool - Real World Implementation
Complete implementation for NetworkNinja batch processing API

## Attribute `NETWORKNINJA_API_KEY`

## Attribute `NETWORKNINJA_BASE_URL`

## Attribute `NETWORKNINJA_ENV`

## Class `NetworkNinjaArgsSchema`

Schema for NetworkNinja API calls.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `action` | `str` |  | Action to perform: get_batch, get_batches |
| `batch_id` | `Optional[str]` | `None` | Batch ID for get_batch operation |

## Class `NetworkNinjaTool`

NetworkNinja Batch Processing API Tool.

This tool provides access to NetworkNinja's batch processing capabilities.
It automatically handles environment-based URL routing and provides
convenient methods for batch operations.

Natural Language Examples:
- "please, run via GET get_batch for batch_id=xyz"
- "list all completed batches"

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `environment` | `str` | `NETWORKNINJA_ENV` | Environment (dev, staging, prod) |
| `api_key` | `Optional[str]` | `None` | API key for authentication |
| `**kwargs` |  | `{}` | Additional arguments |

## Alias `RESTTool`

Re-exported from [`parrot_tools.resttool.RESTTool`](ref:parrot_tools.resttool).

## Alias `ToolResult`

Re-exported from [`parrot_tools.abstract.ToolResult`](ref:parrot_tools.abstract).
