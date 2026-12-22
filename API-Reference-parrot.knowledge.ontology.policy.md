# parrot.knowledge.ontology.policy

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/ontology/policy.py)

Authorized policy catalog for governed ontology agents (FEAT-1007 M3).

## Alias `AuthorizationSpec`

Re-exported from [`parrot.knowledge.ontology.schema.AuthorizationSpec`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `GraphDocumentStore`

Re-exported from [`parrot.knowledge.ontology.contracts.GraphDocumentStore`](API-Reference-parrot.knowledge.ontology.contracts).

## Class `GraphPolicy`

Persisted policy document (instance state only; the contract lives in the YAML).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `policy_id` | `str` |  |  |
| `operation_id` | `str` |  |  |
| `revision` | `int` |  |  |
| `enabled` | `bool` |  |  |
| `knowledge_ids` | `list[str]` |  |  |
| `authorization` | `AuthorizationSpec` |  |  |
| `scope` | `dict[str, list[str]]` |  |  |
| `max_rows` | `int` |  |  |

## Alias `PlanePageResolver`

Re-exported from [`parrot.knowledge.ontology.pages.PlanePageResolver`](API-Reference-parrot.knowledge.ontology.pages).

## Alias `PlaneUnavailableError`

Re-exported from [`parrot.knowledge.ontology.federated_store.PlaneUnavailableError`](API-Reference-parrot.knowledge.ontology.federated_store).

## Class `PolicyCatalog`

Reads policies, knowledge and group titles of one tenant graph.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `documents` | `GraphDocumentStore` |  | The graph document store. |
| `tenant_ctx` | `TenantContext` |  | The tenant context. |
| `pages` | `PlanePageResolver \| None` | `None` | Optional resolver for plane_ref knowledge (FEAT-1008); None keeps FEAT-1007 behaviour. |

### Method `PolicyCatalog.authorized`

Policies the principal may use, keyed by ``operation_id``.

`authorized(principal: Principal) -> dict[str, GraphPolicy]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |

Returns: `dict[str, GraphPolicy]`

Raises:

- `PolicyGraphError` — On an invalid policy document or a duplicate ``operation_id``
among the kept policies.

### Method `PolicyCatalog.role_authorized`

True when a ``has_role`` or ``always`` rule — not ``target_is_self`` — authorizes the principal.

`role_authorized(policy: GraphPolicy, principal: Principal) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `GraphPolicy` |  |  |
| `principal` | `Principal` |  |  |

Returns: `bool`

### Method `PolicyCatalog.knowledge`

Knowledge documents referenced by the policies, keyed by ``_key``.

Each is reduced to ``id``, ``title``, ``body``, ``source``. A referenced id with no document
is omitted. No read when no policy references knowledge.

`knowledge(policies: Iterable[GraphPolicy]) -> dict[str, dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policies` | `Iterable[GraphPolicy]` |  |  |

Returns: `dict[str, dict[str, Any]]`

### Method `PolicyCatalog.groups`

Group-title rows keyed by group id, restricted to ``governance.groups``.

With ``governance.group_entity`` set, read exactly its declared collection via
``get_all_nodes`` and key rows by its ``key_field``. Otherwise return ``{}`` without a read.
Titles never affect authorization.

`groups() -> dict[str, dict[str, Any]]`

Returns: `dict[str, dict[str, Any]]`

## Class `PolicyGraphError`

The policy graph is missing or inconsistent with the YAML contract.

## Alias `Principal`

Re-exported from [`parrot.knowledge.ontology.principal.Principal`](API-Reference-parrot.knowledge.ontology.principal).

## Alias `TenantContext`

Re-exported from [`parrot.knowledge.ontology.schema.TenantContext`](API-Reference-parrot.knowledge.ontology.schema).

## Attribute `logger`
