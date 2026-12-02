# parrot.userstore.collections

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/userstore/collections.py)

FEAT-878 collection registry: key/index fields per user-store collection.

## Attribute `COLLECTION_SWITCH`

Type: `dict[str, str]`

## Class `CollectionSpec`

One collection: its name, document key fields, and indexed fields.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `key_fields` | `tuple[str, ...]` |  |  |
| `index_fields` | `tuple[str, ...]` | `()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `key_fields` | `tuple[str, ...]` |  |  |
| `index_fields` | `tuple[str, ...]` | `()` |  |

## Attribute `DASHBOARDS`

## Attribute `DASHBOARD_TABS`

## Attribute `TELEGRAM_USER_MCP_CONFIGS`

## Attribute `USERS_INTEGRATIONS`

## Attribute `USER_CREDENTIALS`

## Attribute `USER_LLM_KEYS`

## Attribute `USER_MCP_CONFIGS`

## Attribute `USER_STORE_COLLECTIONS`

Type: `dict[str, CollectionSpec]`

## Attribute `USER_TOOLKIT_CONFIGS`
