# parrot.knowledge.common.validation

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/common/validation.py)

Verbatim-quote validation helpers shared by knowledge carding passes (FEAT-601 M1).

## Function `load_bodies`

Read node bodies off the event loop; returns only nonempty bodies keyed by node id.

`load_bodies(loader: Callable[[str], Optional[str]], node_ids: Iterable[str]) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `loader` | `Callable[[str], Optional[str]]` |  |  |
| `node_ids` | `Iterable[str]` |  |  |

Returns: `dict[str, str]`

## Function `normalize_whitespace`

Collapse whitespace so re-wrapped quotes still match their source.

`normalize_whitespace(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`

## Function `quote_supported`

Whether an evidence quote appears verbatim in its cited node body.

`quote_supported(evidence: Optional[Evidence], bodies: Mapping[str, str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `evidence` | `Optional[Evidence]` |  |  |
| `bodies` | `Mapping[str, str]` |  |  |

Returns: `bool`

## Function `validate_extracted`

Drop unsupported evidence and cap the resulting confidence.

`validate_extracted(field: Extracted[Any], bodies: Mapping[str, str]) -> tuple[Extracted[Any], bool]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `Extracted[Any]` |  |  |
| `bodies` | `Mapping[str, str]` |  |  |

Returns: `tuple[Extracted[Any], bool]`
