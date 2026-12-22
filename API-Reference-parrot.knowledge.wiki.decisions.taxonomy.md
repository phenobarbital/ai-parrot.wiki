# parrot.knowledge.wiki.decisions.taxonomy

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/taxonomy.py)

Curated subsystem taxonomy for the decision ``about`` axis (FEAT-784 Module 3).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `KNOWN_PROJECTS`

Re-exported from [`parrot.knowledge.wiki.ledger.sdd_meta.KNOWN_PROJECTS`](API-Reference-parrot.knowledge.wiki.ledger.sdd_meta).

## Class `Subsystem`

One curated subsystem id.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `str` |  |
| `title` | `str` |  |
| `description` | `str` |  |
| `parent` | `str \| None` |  |
| `projects` | `list[str]` |  |

## Alias `TAXONOMY_INVALID`

Re-exported from [`parrot.knowledge.wiki.decisions.models.TAXONOMY_INVALID`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Class `Taxonomy`

Validated, immutable subsystem vocabulary.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `_TaxonomyFile` |  |  |

### Method `Taxonomy.load`

Load and validate a subsystem taxonomy.

`load(path: Path) -> 'Taxonomy'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | YAML taxonomy file. |

Returns: `'Taxonomy'` — The validated taxonomy.

Raises:

- `DecisionError` — If the file or any taxonomy relationship is invalid.

### Method `Taxonomy.ids`

Return every subsystem id.

`ids() -> frozenset[str]`

Returns: `frozenset[str]`

### Method `Taxonomy.closest`

Return suggestions without modifying the supplied id.

`closest(raw: str, limit: int = 3) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `str` |  |  |
| `limit` | `int` | `3` |  |

Returns: `list[str]`

### Method `Taxonomy.map_projects`

Map project and tag metadata to sorted, unique subsystem ids.

`map_projects(projects: list[str], tags: list[str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `projects` | `list[str]` |  |  |
| `tags` | `list[str]` |  |  |

Returns: `list[str]`

### Method `Taxonomy.unmapped`

Return sorted tags with no mapping entry.

`unmapped(tags: list[str]) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tags` | `list[str]` |  |  |

Returns: `list[str]`

### Method `Taxonomy.project_pages`

Project one ``concept:<id>`` page per subsystem for ABOUT edges.

`project_pages() -> list[WikiPageRecord]`

Returns: `list[WikiPageRecord]`

### Method `Taxonomy.digest`

Return sha256 over canonical JSON of the validated file.

`digest() -> str`

Returns: `str`

## Alias `WikiPageRecord`

Re-exported from [`parrot.knowledge.wiki.store.WikiPageRecord`](API-Reference-parrot.knowledge.wiki.store).

## Attribute `logger`
