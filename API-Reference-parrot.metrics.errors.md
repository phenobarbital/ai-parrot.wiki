# parrot.metrics.errors

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/metrics/errors.py)

Errors raised by the metric definition registry (FEAT-756).

## Class `MetricNotFound`

No definition with that id is visible to the caller.

## Class `MetricRegistryError`

Base error of the metric registry.

## Class `MetricSourceUnavailable`

The source kind is declared but cannot run here (e.g. ``semantic_metric``, FEAT-704).
