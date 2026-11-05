# parrot.bots.mixins.metric_routing

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/bots/mixins/metric_routing.py)

Metric default-shape slot of the output-mode chain (FEAT-756 M8).

## Alias `MetricRegistry`

Re-exported from [`parrot.metrics.registry.MetricRegistry`](ref:parrot.metrics.registry).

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

Re-exported from [`parrot.models.outputs.OutputMode`](ref:parrot.models.outputs).

## Alias `OutputShape`

Re-exported from [`parrot.registry.routing.route_labels.OutputShape`](ref:parrot.registry.routing.route_labels).

## Alias `bind_metric_match`

Re-exported from [`parrot.metrics.context.bind_metric_match`](ref:parrot.metrics.context).

## Alias `is_inline_component`

Re-exported from [`parrot.registry.routing.route_labels.is_inline_component`](ref:parrot.registry.routing.route_labels).

## Alias `resolve_metric_tenant`

Re-exported from [`parrot.metrics.context.resolve_metric_tenant`](ref:parrot.metrics.context).

## Alias `set_output_shape`

Re-exported from [`parrot.registry.routing.route_labels.set_output_shape`](ref:parrot.registry.routing.route_labels).
