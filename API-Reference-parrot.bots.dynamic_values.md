# parrot.bots.dynamic_values

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/dynamic_values.py)

Dynamic Value Provider Registry.

This module provides a registry for dynamic values that can be injected into system prompts
during runtime. It allows for registered functions to be called and their return values
used for template substitution in prompts.

## Class `DynamicValueProvider`

Registry for dynamic value functions

### Method `DynamicValueProvider.register`

Decorator to register a dynamic value provider

`register(name: str)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

### Method `DynamicValueProvider.get_value`

Get a dynamic value, passing runtime context

`get_value(name: str, context: Dict[str, Any] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `context` | `Dict[str, Any]` | `None` |  |

Returns: `Any`

### Method `DynamicValueProvider.get_all_names`

Return list of all registered value names

`get_all_names()`

## Attribute `dynamic_values`

## Function `get_current_date`

`get_current_date(_=None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `_` |  | `None` |  |

## Function `get_local_time`

`get_local_time(_=None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `_` |  | `None` |  |

## Function `get_user_name`

This one needs context to determine the user

`get_user_name(context)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `context` |  |  |  |
