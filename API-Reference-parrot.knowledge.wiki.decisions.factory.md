# parrot.knowledge.wiki.decisions.factory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/factory.py)

Framework-free namespace-aware service factory for the decision plane.

## Alias `ADR_INVALID_ARGUMENT`

Re-exported from [`parrot.knowledge.wiki.decisions.models.ADR_INVALID_ARGUMENT`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionError`

Re-exported from [`parrot.knowledge.wiki.decisions.models.DecisionError`](API-Reference-parrot.knowledge.wiki.decisions.models).

## Alias `DecisionService`

Re-exported from [`parrot.knowledge.wiki.decisions.service.DecisionService`](API-Reference-parrot.knowledge.wiki.decisions.service).

## Attribute `ServiceFactory`

## Alias `StructuralService`

Re-exported from [`parrot.knowledge.wiki.structural.service.StructuralService`](API-Reference-parrot.knowledge.wiki.structural.service).

## Function `make_decision_service_factory`

Build the namespace-aware ``DecisionService`` resolver for one wiki.

`make_decision_service_factory(store: Any, root: Path | None, config: Any) -> ServiceFactory`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `Any` |  | The (possibly federated) wiki retrieval-plane store. |
| `root` | `Path \| None` |  | Local evidence root, or ``None`` when there is no writable checkout. |
| `config` | `Any` |  | Effective project configuration (``config.decisions`` is used). |

Returns: `ServiceFactory` — A callable mapping a ``namespace`` argument to a ``DecisionService``.
