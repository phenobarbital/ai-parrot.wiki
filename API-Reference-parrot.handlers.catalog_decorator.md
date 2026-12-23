# parrot.handlers.catalog_decorator

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/catalog_decorator.py)

Host hook that decorates the catalogue rows a caller is shown (PA-6).

A host registers ONE callable under :data:`STUDIO_CATALOG_DECORATOR`::

    app[STUDIO_CATALOG_DECORATOR] = lambda kind, row: {**row, "label": LABELS.get(row["slug"], row["slug"])}

``kind`` is one of :data:`CATALOG_KINDS` (``"tools"``, ``"base-classes"``, ``"llm-clients"``); ``row`` is a COPY of the
catalogue row (the shared process-wide cache is never mutated); the return value replaces the row, and ``None``
hides it. It runs synchronously after the policy filtering, once per visible row. A decorator that raises hides
the row (fail closed) and is logged once per request and kind.

## Attribute `CATALOG_KINDS`

Type: `tuple[str, ...]`

## Attribute `CatalogDecorator`

## Attribute `CatalogKind`

## Attribute `STUDIO_CATALOG_DECORATOR`

## Function `decorate_rows`

``rows`` after the host decorator (a copy; ``rows`` itself is returned untouched when none is registered).

`decorate_rows(app: Mapping[str, Any], kind: str, rows: list[dict[str, Any]]) -> list[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Mapping[str, Any]` |  |  |
| `kind` | `str` |  |  |
| `rows` | `list[dict[str, Any]]` |  |  |

Returns: `list[dict[str, Any]]`

## Attribute `logger`
