# parrot.knowledge.wiki.arango_sources

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/knowledge/wiki/arango_sources.py)

ArangoDB source-manifest backend (FEAT-540 M7).

## Class `ArangoSourceBackend`

Persist source manifest entries in the shared ArangoDB collection.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `arango_db` | `Any \| None` | `None` |  |
| `arango_store` | `Any \| None` | `None` |  |

### Method `ArangoSourceBackend.upsert`

Insert or update one source entry.

`upsert(entry: SourceManifestEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `SourceManifestEntry` |  |  |

### Method `ArangoSourceBackend.upsert_many`

Insert or update source entries in one statement.

`upsert_many(entries: list[SourceManifestEntry]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `list[SourceManifestEntry]` |  |  |

### Method `ArangoSourceBackend.list_sources`

Return all source entries.

`list_sources() -> list[SourceManifestEntry]`

Returns: `list[SourceManifestEntry]`

### Method `ArangoSourceBackend.get_source`

Return one source entry by id.

`get_source(source_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `ArangoSourceBackend.remove_source`

Remove one source entry.

`remove_source(source_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_id` | `str` |  |  |

Returns: `bool`

### Method `ArangoSourceBackend.find_id_by_uri`

Find a source id by URI.

`find_id_by_uri(source_uri: str) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_uri` | `str` |  |  |

Returns: `str | None`

### Method `ArangoSourceBackend.find_by_external_id`

Find one source entry by external identity.

`find_by_external_id(external_id: str) -> SourceManifestEntry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_id` | `str` |  |  |

Returns: `SourceManifestEntry | None`

### Method `ArangoSourceBackend.find_by_uris`

Find tracked entries by URI.

`find_by_uris(uris: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `uris` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `ArangoSourceBackend.find_by_ids`

Find tracked entries by source id.

`find_by_ids(source_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `ArangoSourceBackend.find_by_external_ids`

Find tracked entries by external identity.

`find_by_external_ids(external_ids: list[str]) -> dict[str, SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `external_ids` | `list[str]` |  |  |

Returns: `dict[str, SourceManifestEntry]`

### Method `ArangoSourceBackend.list_by_external_prefix`

List source entries with a matching external-id prefix.

`list_by_external_prefix(prefix: str) -> list[SourceManifestEntry]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |

Returns: `list[SourceManifestEntry]`

## Alias `SourceManifestEntry`

Re-exported from [`parrot.knowledge.wiki.models.SourceManifestEntry`](API-Reference-parrot.knowledge.wiki.models).
