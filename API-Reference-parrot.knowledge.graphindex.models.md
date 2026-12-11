# parrot.knowledge.graphindex.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/graphindex/models.py)

Framework-free document shapes for graphindex loaders (FEAT-540 M6).

## Class `DocumentLoader`

What the loader extractor needs: an async load() returning documents.

### Method `DocumentLoader.load`

`load() -> list[GraphDocument]`

Returns: `list[GraphDocument]`

## Class `GraphDocument`

page_content + metadata — the two fields graphindex reads from a loader document.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `page_content` | `str` |  |  |
| `metadata` | `dict[str, Any]` |  |  |
