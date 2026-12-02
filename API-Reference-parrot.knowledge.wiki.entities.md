# parrot.knowledge.wiki.entities

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/entities.py)

Pure entity vocabulary and frontmatter normalization.

## Attribute `ATTR_KEYS`

## Class `EntityAttrs`

Validated entity fields and prefixed scalar extensions.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `EntityType \| None` | `None` |  |
| `status` | `str \| None` | `None` |  |
| `status_raw` | `str \| None` | `None` |  |
| `project` | `str \| None` | `None` |  |
| `date` | `str \| None` | `None` |  |
| `due` | `str \| None` | `None` |  |
| `owner` | `str \| None` | `None` |  |
| `source` | `str \| None` | `None` |  |
| `language` | `str \| None` | `None` |  |
| `extra` | `dict[str, str]` |  |  |

### Method `EntityAttrs.to_rows`

Flatten non-null fields and x_-prefixed extensions to string rows.

`to_rows() -> dict[str, str]`

Returns: `dict[str, str]` — A page-attributes mapping with non-null canonical fields and extensions.

## Attribute `EntityType`

## Class `EntityValidationError`

Strict normalization error with a stable machine-readable code.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `message` | `str` |  |  |

## Attribute `KEY_ALIASES`

Type: `dict[str, str]`

## Attribute `OPEN_STATUSES`

Type: `dict[EntityType, frozenset[str]]`

## Attribute `STATUS_BY_TYPE`

Type: `dict[EntityType, tuple[str, ...]]`

## Attribute `TYPE_ALIASES`

Type: `dict[str, EntityType]`

## Attribute `URGENT_STATUSES`

## Function `canonical_ticket_status`

Map a case-insensitive raw ticket status, returning None when unmapped.

`canonical_ticket_status(raw: str | None, status_map: Mapping[str, str]) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `str \| None` |  | Source ticket status. |
| `status_map` | `Mapping[str, str]` |  | Raw-to-canonical status mapping. |

Returns: `str | None` — The canonical mapped status, or ``None`` if no mapping exists.

## Attribute `logger`

## Function `normalize_frontmatter`

Normalize aliases, dates and per-type statuses; optionally reject invalid values.

`normalize_frontmatter(fm: Mapping[str, Any], *, source: str, strict: bool = False) -> EntityAttrs`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fm` | `Mapping[str, Any]` |  | Parsed frontmatter values. |
| `source` | `str` |  | Provenance to attach to the normalized attributes. |
| `strict` | `bool` | `False` | Whether invalid entity types, statuses, and dates raise errors. |

Returns: `EntityAttrs` — The normalized, persistence-ready entity attributes.

Raises:

- `EntityValidationError` — If strict validation rejects a type, status, or date.

## Function `parse_leading_yaml`

Return a leading YAML mapping, or None for missing/invalid frontmatter.

`parse_leading_yaml(text: str, *, path: str | None = None) -> dict[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Markdown or text content that may begin with YAML frontmatter. |
| `path` | `str \| None` | `None` | Optional source path used to name the document in the warning emitted when the block is not valid YAML. |

Returns: `dict[str, Any] | None` — The parsed mapping, or ``None`` when no valid leading block exists.
