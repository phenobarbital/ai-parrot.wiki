# parrot.knowledge.ontology.principal

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/ontology/principal.py)

Authenticated caller for governed ontology agents (FEAT-1007 M2).

The identity, tenant and roles come only from the host-bound permission context; the graph only
binds the caller to its principal entity.

## Alias `GraphDocumentStore`

Re-exported from [`parrot.knowledge.ontology.contracts.GraphDocumentStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Class `Principal`

Authenticated caller. Built only from host-provided facts, never from the query.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `tenant_id` | `str` |  |  |
| `roles` | `list[str]` |  |  |
| `channel` | `str \| None` | `None` |  |
| `entity_key` | `str \| None` | `None` |  |
| `record` | `dict[str, Any] \| None` | `None` |  |
| `login` | `dict[str, str]` |  |  |

## Class `PrincipalResolver`

Bind an authenticated projection to the ontology's principal entity.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `GraphDocumentStore` |  | Graph document store of the tenant. |
| `tenant_ctx` | `TenantContext` |  | Tenant context whose ontology declares ``governance.principal``. |

### Method `PrincipalResolver.resolve`

Return the principal, or ``None`` for an empty projection or a mismatched tenant.

The projection tenant is validated against ``tenant_ctx`` before any graph read. User,
tenant and roles are kept unchanged. With ``governance.principal`` set, the entity is read
with ``query_documents(ctx, collection, filters={user_field: user_id}, limit=2)``; exactly
one match fills ``entity_key`` (from the entity's ``key_field``) and ``record`` (only
``display_fields``), otherwise both stay ``None``. Graph roles never replace session roles.
Read errors propagate.

`resolve(projection: Mapping[str, Any]) -> Principal | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `projection` | `Mapping[str, Any]` |  |  |

Returns: `Principal | None`

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `ambient_permission_context`

Re-exported from [`parrot.tools.ambient_context.ambient_permission_context`](API-Reference-parrot.tools.ambient_context).

## Attribute `logger`

## Function `principal_from_ambient`

Project ``ambient_permission_context()`` into principal fields.

`principal_from_ambient() -> dict[str, Any]`

Returns: `dict[str, Any]` — ``user_id``, ``tenant_id``, sorted unique ``roles``, ``channel`` and ``login`` (user_id, username, email from ``session.metadata``; non-empty str values only). ``{}`` when no context is bound, ``user_id`` is blank, ``tenant_id`` is not a str, or ``roles`` is not a collection of str. Accepts a context with a ``.session`` attribute or a plain dict.
