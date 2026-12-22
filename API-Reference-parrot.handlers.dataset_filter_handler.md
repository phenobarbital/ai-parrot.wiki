# parrot.handlers.dataset_filter_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/handlers/dataset_filter_handler.py)

Dataset common-field filter HTTP handler and AgenTalk envelope (FEAT-225 Module 7).

Three endpoints:

1. **GET .../filters/{agent_id}/schema** → ``DatasetManager.get_filter_schema()``
   Returns the filter catalog for the frontend to build combo selectors.

2. **GET .../filters/{agent_id}/values/{name}** → ``DatasetManager.get_filter_values(name)``
   Returns distinct values for a named filter (combo data).

3. **POST .../filters/{agent_id}** → ``DatasetManager.apply_filters(request, persist)``
   Applies a filter request recursively across all matching datasets.

AgenTalk typed pass-through envelope (``DatasetFilterEnvelope``) mirrors
``SpatialFilterEnvelope`` — forwards directly to the manager WITHOUT invoking
the agent loop or conversation memory.

Usage (aiohttp / navigator)::

    from parrot.handlers.dataset_filter_handler import DatasetFilterHandler
    app.router.add_route("*", "/api/v1/filters/{agent_id}", DatasetFilterHandler)
    app.router.add_route("*", "/api/v1/filters/{agent_id}/schema", DatasetFilterHandler)
    app.router.add_route("*", "/api/v1/filters/{agent_id}/values/{name}", DatasetFilterHandler)

AgenTalk envelope usage::

    from parrot.handlers.dataset_filter_handler import DatasetFilterEnvelope
    envelope = DatasetFilterEnvelope(request={"region": "North"}, agent_id="my-agent")
    result = await envelope.forward(dataset_manager)

Note: This handler uses aiohttp and is intended for the ``ai-parrot-server`` package.
``DatasetManager`` is imported lazily at runtime to avoid circular dependencies.

## Class `DatasetFilterEnvelope`

Typed AgenTalk pass-through envelope for common-field filter requests.

Forwards to ``DatasetManager.apply_filters`` WITHOUT invoking the agent
loop (``AbstractBot.run()``), conversation memory, or session history.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `Dict[str, Any]` |  | Filter request mapping — ``{filter_name: value \| FilterCondition}``. |
| `agent_id` | `str` |  | Identifier for the agent whose DatasetManager to use. |
| `persist` | `bool` | `False` | When True, register filtered datasets back into the manager. |
| `channel` | `str` | `'agentalk'` | Originating channel (defaults to ``"agentalk"``). |

### Method `DatasetFilterEnvelope.forward`

Forward the request to DatasetManager.apply_filters.

Does NOT call AbstractBot.run() or touch conversation memory.
This is a direct, stateless call to the filter method.

`forward(dataset_manager: 'DatasetManager') -> 'FilterResult'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_manager` | `'DatasetManager'` |  | A ready DatasetManager instance. |

Returns: `'FilterResult'` — FilterResult with applied/skipped dataset lists.

## Class `DatasetFilterHandler`

aiohttp handler for common-field filter endpoints.

Note: This handler is designed to be imported and mounted by the
``ai-parrot-server`` package.  It does not inherit from ``BaseView``
directly to keep the core ``ai-parrot`` package server-independent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

### Method `DatasetFilterHandler.get`

Handle GET requests.

Routes are distinguished by the aiohttp match_info populated from the
registered URL patterns:

- ``/api/v1/filters/{agent_id}/schema`` → no ``name`` in match_info
  → ``get_filter_schema()``
- ``/api/v1/filters/{agent_id}/values/{name}`` → ``name`` present in
  match_info → ``get_filter_values(name)``

Using match_info (rather than path string suffix matching) means a
dataset named ``"schema"`` can still be queried via the values endpoint
without ambiguity.

`get() -> web.Response`

Returns: `web.Response` — JSON response with schema list or values list.

### Method `DatasetFilterHandler.post`

POST .../filters/{agent_id} — apply a filter request.

Request body (JSON):
    - ``request`` (dict): Filter name → value mapping.
    - ``persist`` (bool, optional): Register filtered datasets.

`post() -> web.Response`

Returns: `web.Response` — JSON ``FilterResult`` with ``applied`` and ``skipped`` lists.

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetManager`](API-Reference-parrot.tools.dataset_manager.tool).

## Alias `FilterResult`

Re-exported from [`parrot.tools.dataset_manager.filtering.contracts.FilterResult`](API-Reference-parrot.tools.dataset_manager.filtering.contracts).

## Attribute `logger`
