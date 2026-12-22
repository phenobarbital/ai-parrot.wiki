# parrot.bots.mixins.metric_routing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/mixins/metric_routing.py)

Metric default-shape slot of the output-mode chain (FEAT-756 M8).

## Alias `MetricRegistry`

Re-exported from [`parrot.metrics.registry.MetricRegistry`](API-Reference-parrot.metrics.registry).

## Class `MetricRoutingMixin`

explicit > router (phrasing) > METRIC > agent default.

MRO contract: ``class X(IntentRouterMixin, MetricRoutingMixin, BasicAgent)``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `metric_registry` | `Optional[MetricRegistry]` |  |
| `metric_route_threshold` | `Optional[float]` |  |

### Method `MetricRoutingMixin.configure_metric_router`

Attach (or replace) the registry after construction.

`configure_metric_router(registry: MetricRegistry, *, threshold: Optional[float] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `MetricRegistry` |  |  |
| `threshold` | `Optional[float]` | `None` |  |

## Alias `OutputMode`

Re-exported from [`parrot.models.outputs.OutputMode`](API-Reference-parrot.models.outputs).

## Alias `OutputShape`

Re-exported from [`parrot.registry.routing.route_labels.OutputShape`](API-Reference-parrot.registry.routing.route_labels).

## Alias `bind_metric_match`

Re-exported from [`parrot.metrics.context.bind_metric_match`](API-Reference-parrot.metrics.context).

## Alias `is_inline_component`

Re-exported from [`parrot.registry.routing.route_labels.is_inline_component`](API-Reference-parrot.registry.routing.route_labels).

## Alias `resolve_metric_tenant`

Re-exported from [`parrot.metrics.context.resolve_metric_tenant`](API-Reference-parrot.metrics.context).

## Alias `set_output_shape`

Re-exported from [`parrot.registry.routing.route_labels.set_output_shape`](API-Reference-parrot.registry.routing.route_labels).
