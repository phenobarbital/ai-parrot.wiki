# parrot.interagent.contract

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/interagent/contract.py)

Inter-agent capability contract models and deterministic category hashing.

## Attribute `CAP_ID_PATTERN`

## Class `CapabilityCategory`

Group capability definitions under one independently hashed category.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `description` | `str` | `''` |  |
| `capabilities` | `tuple[SquawkCapability, ...]` |  |  |
| `hash` | `str` | `''` |  |

## Class `ContractDelta`

Describe contract categories that changed, stayed equal, or disappeared.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `changed` | `tuple[CapabilityCategory, ...]` | `()` |  |
| `unchanged` | `tuple[str, ...]` | `()` |  |
| `removed` | `tuple[str, ...]` | `()` |  |

## Alias `MediaType`

Re-exported from [`parrot.interagent.descriptors.MediaType`](API-Reference-parrot.interagent.descriptors).

## Class `PolicyAnnotations`

Describe policy constraints applied to a capability invocation.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `data_class` | `str` | `'internal'` |  |
| `redaction` | `str \| None` | `None` |  |
| `aggregation_min` | `int \| None` | `None` |  |
| `row_cap` | `int \| None` | `None` |  |
| `cacheable` | `bool` | `False` |  |
| `cache_ttl_s` | `int \| None` | `None` |  |
| `rate_limit_per_caller` | `str \| None` | `None` |  |
| `token_budget` | `int \| None` | `None` |  |

## Class `ReturnsSpec`

Specify whether a capability returns inline data or an artifact.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `Literal['inline', 'artifact']` |  |  |
| `media_type` | `MediaType \| None` | `None` |  |
| `schema_` | `dict[str, Any] \| None` | `None` |  |

## Class `SquawkCapability`

Define one immutable capability exposed through the inter-agent contract.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cap_id` | `str` |  |  |
| `category` | `str` |  |  |
| `description` | `str` |  |  |
| `input_schema` | `dict[str, Any]` |  |  |
| `returns` | `ReturnsSpec` |  |  |
| `backing` | `Literal['deterministic', 'llm_backed']` |  |  |
| `policy` | `PolicyAnnotations` | `PolicyAnnotations()` |  |
| `version` | `int` | `1` |  |
| `deprecated_until` | `date \| None` | `None` |  |

## Class `SquawkContract`

Represent the versioned set of categories exposed by an agent.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_id` | `str` |  |  |
| `major` | `int` |  |  |
| `categories` | `tuple[CapabilityCategory, ...]` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `hashes` | `dict[str, str]` | Return category names mapped to their canonical hashes. |

## Function `category_hash`

Return the canonical SHA-256 hash for a category excluding ``hash``.

`category_hash(category: CapabilityCategory) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `CapabilityCategory` |  | The category to serialize from its canonical Pydantic model. |

Returns: `str` — A ``sha256:``-prefixed hexadecimal digest.

## Function `contract_delta`

Partition categories according to their hashes known by a peer.

`contract_delta(known: Mapping[str, str], contract: SquawkContract) -> ContractDelta`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `known` | `Mapping[str, str]` |  | The peer's category names and hashes. |
| `contract` | `SquawkContract` |  | The current complete contract. |

Returns: `ContractDelta` — Changed category definitions, unchanged names, and removed names.
