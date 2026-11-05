# parrot_tools.backstage.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/backstage/models.py)

Pydantic models for Backstage Catalog API responses.

## Class `EntitiesQueryResponse`

Paginated entity query response.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `list[Entity]` |  |  |
| `totalItems` | `int` | `0` |  |
| `pageInfo` | `Optional[dict[str, Any]]` | `None` |  |

## Class `Entity`

Backstage catalog entity.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `apiVersion` | `str` | `'backstage.io/v1alpha1'` |  |
| `kind` | `str` |  | Entity kind (Component, API, System, etc.) |
| `metadata` | `EntityMeta` |  |  |
| `spec` | `Optional[dict[str, Any]]` | `None` |  |
| `relations` | `Optional[list[EntityRelation]]` | `None` |  |

## Class `EntityFacet`

A single facet value with its count.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  |  |
| `count` | `int` |  |  |

## Class `EntityFacetsResponse`

Response from entity-facets endpoint.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `facets` | `dict[str, list[EntityFacet]]` |  |  |

## Class `EntityMeta`

Backstage entity metadata.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `uid` | `Optional[str]` | `None` |  |
| `etag` | `Optional[str]` | `None` |  |
| `name` | `str` |  | Entity name |
| `namespace` | `str` | `'default'` | Entity namespace |
| `title` | `Optional[str]` | `None` |  |
| `description` | `Optional[str]` | `None` |  |
| `labels` | `Optional[dict[str, str]]` | `None` |  |
| `annotations` | `Optional[dict[str, str]]` | `None` |  |
| `tags` | `Optional[list[str]]` | `None` |  |
| `links` | `Optional[list[dict[str, Any]]]` | `None` |  |

## Class `EntityRelation`

Relationship between entities.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `str` |  | Relation type (e.g. ownedBy, dependsOn) |
| `targetRef` | `str` |  | Target entity reference |

## Class `Location`

Backstage catalog location.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `Optional[str]` | `None` |  |
| `type` | `str` |  | Location type (e.g. url) |
| `target` | `str` |  | Location target (e.g. URL to catalog-info.yaml) |

## Class `LocationResponse`

Response from location registration.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `location` | `Location` |  |  |
| `entities` | `list[Entity]` |  |  |
