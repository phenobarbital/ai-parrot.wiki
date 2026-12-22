# parrot.knowledge.graphindex.crossing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/graphindex/crossing.py)

Exhaustive entity crossing: request, result, cursor and the text that backends index (FEAT-1022).

## Attribute `AttributeName`

## Attribute `AttributeValue`

## Alias `EdgeKind`

Re-exported from [`parrot.knowledge.graphindex.schema.EdgeKind`](API-Reference-parrot.knowledge.graphindex.schema).

## Class `EntityCondition`

One AND condition: the result must be linked, in either direction, to one of these nodes.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `any_of` | `list[str]` |  |  |
| `relation` | `Optional[EdgeKind]` | `None` |  |
| `attributes` | `dict[AttributeName, AttributeValue]` |  |  |

## Class `EntityHit`

One match and the date it is sorted by (source date, or ingestion time when undated).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `UniversalNode` |  |  |
| `date` | `datetime` |  |  |

## Class `EntityPage`

One page of a crossing. ``total`` counts every match, not only this page.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `total` | `int` |  |  |
| `hits` | `list[EntityHit]` |  |  |
| `next_cursor` | `Optional[str]` | `None` |  |

## Class `EntityQuery`

Validated crossing request. All parts are combined with AND and at least one is required.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entities` | `list[EntityCondition]` |  |  |
| `attributes` | `dict[AttributeName, AttributeValue]` |  |  |
| `text` | `Optional[str]` | `None` |  |
| `since` | `Optional[AwareDatetime]` | `None` |  |
| `until` | `Optional[AwareDatetime]` | `None` |  |
| `limit` | `int` | `25` |  |
| `cursor` | `Optional[str]` | `None` |  |

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `decode_cursor`

Return the ``(date, node_id)`` of :func:`encode_cursor`.

`decode_cursor(cursor: str) -> tuple[datetime, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cursor` | `str` |  | Opaque cursor produced by :func:`encode_cursor`. |

Returns: `tuple[datetime, str]` — The ``(date, node_id)`` pair the cursor was built from.

Raises:

- `ValueError` — When ``cursor`` is anything else.

## Function `encode_cursor`

Return an opaque cursor for the last hit of a page.

`encode_cursor(date: datetime, node_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `date` | `datetime` |  | Sort date of the last hit (timezone-aware). |
| `node_id` | `str` |  | ``node_id`` of the last hit; breaks ties between equal dates. |

Returns: `str` — A URL-safe base64 string that :func:`decode_cursor` reverses.

## Function `fts_document`

Return the text to index: the parts as written plus, when different, their accent-folded form.

The result never exceeds 500,000 bytes and is always valid UTF-8.

`fts_document(*parts: str | None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*parts` | `str \| None` | `()` | Text fragments (title, summary, body, ...); ``None`` and empty parts are skipped. |

Returns: `str` — The document a backend indexes for full-text search.
