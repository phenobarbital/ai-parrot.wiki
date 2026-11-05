# parrot.knowledge.wiki.structural.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/structural/factory.py)

Framework-free namespace-aware service factory for the structural plane.

## Alias `FederatedWikiStore`

Re-exported from [`parrot.knowledge.wiki.federation.FederatedWikiStore`](API-Reference-parrot.knowledge.wiki.federation).

## Attribute `ServiceFactory`

## Alias `StructuralService`

Re-exported from [`parrot.knowledge.wiki.structural.service.StructuralService`](API-Reference-parrot.knowledge.wiki.structural.service).

## Function `make_structural_service_factory`

Build the namespace-aware ``StructuralService`` resolver for one wiki.

`make_structural_service_factory(store: Any, root: Path, config: Any, *, read_repair: bool = True) -> ServiceFactory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  | The (possibly federated) wiki retrieval-plane store. |
| `root` | `Path` |  | Repository root the local plane describes; read-repair only ever reads/writes under this root. |
| `config` | `Any` |  | Effective project configuration for the local plane. |
| `read_repair` | `bool` | `True` | ``False`` runs every service rootless (no disk hashing, read-repair or source excerpts); foreign namespaces are always rootless. |

Returns: `ServiceFactory` — A callable mapping a ``namespace`` argument to a ``StructuralService``. It raises ``ValueError`` with a user-facing message for an unknown namespace.
