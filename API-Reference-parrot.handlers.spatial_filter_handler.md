# parrot.handlers.spatial_filter_handler

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/handlers/spatial_filter_handler.py)

Spatial filter HTTP handler and AgenTalk pass-through envelope (FEAT-219 Module 6).

Two transport paths, both returning an identical ``SpatialFeatureCollection``:

1. **Direct (deterministic) path**: frontend POSTs ``{point, radius, unit, datasets}``
   directly → ``DatasetManager.spatial_filter(spec)`` → GeoJSON response.

2. **NL→spec synthesis path**: frontend POSTs ``{query, datasets}`` with natural
   language → ``NLSpatialSynthesizer.synthesize(query, datasets)`` builds a
   ``SpatialFilterSpec`` → same ``spatial_filter`` call → identical response.

3. **AgenTalk typed pass-through envelope**: typed ``SpatialFilterEnvelope`` wraps
   the spec for chat-originating requests.  The envelope forwards to
   ``spatial_filter`` and does NOT invoke ``AbstractBot.run()`` or the agent loop
   (spec Non-Goals: no bidirectional chat↔map coupling).

Usage (aiohttp / navigator)::

    # In your app router:
    from parrot.handlers.spatial_filter_handler import SpatialFilterHandler
    app.router.add_route("*", "/api/v1/spatial/{agent_id}", SpatialFilterHandler)
    app.router.add_route("*", "/api/v1/spatial/{agent_id}/manifest", SpatialFilterHandler)

AgenTalk envelope usage::

    from parrot.handlers.spatial_filter_handler import SpatialFilterEnvelope
    envelope = SpatialFilterEnvelope(spec=spec, agent_id="my-agent")
    result = await envelope.forward(dataset_manager)

Note: The handler uses aiohttp and is intended for the ``ai-parrot-server`` package to
mount.  It imports ``DatasetManager`` lazily at runtime to avoid circular dependencies
at module load time.

## Alias `DatasetManager`

Re-exported from [`parrot.tools.dataset_manager.tool.DatasetManager`](API-Reference-parrot.tools.dataset_manager.tool).

## Class `DirectSpatialRequest`

Request body for the direct (deterministic) spatial filter path.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `point` | `List[float]` |  | ``[lat, lng]`` in decimal degrees. |
| `radius` | `float` |  | Search radius. |
| `unit` | `Literal['mi', 'km', 'm']` | `'mi'` | Distance unit. |
| `datasets` | `List[str]` |  | Dataset names to query. |
| `cap_per_dataset` | `int` | `1000` | Hard cap per dataset (optional). |

## Class `NLSpatialRequest`

Request body for the NL→spec synthesis spatial filter path.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | Natural language spatial query. |
| `datasets` | `Optional[List[str]]` | `None` | Optional hint about which datasets to query. |
| `cap_per_dataset` | `int` | `1000` | Hard cap per dataset. |

## Class `NLSpatialSynthesizer`

Thin synthesizer: natural language → SpatialFilterSpec.

Uses the configured LLM client to extract structured spatial parameters
from a user's natural language query.  The agent does NOT run a reasoning
loop — this is a single structured-output LLM call.

The synthesizer is stateless; construct one per request.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Optional[Any]` | `None` | An ``AbstractClient`` instance to use for the structured extraction call.  If None, a fallback heuristic parser is used (for testing; not suitable for production NL queries). |

### Method `NLSpatialSynthesizer.synthesize`

Synthesize a SpatialFilterSpec from a natural language query.

`synthesize(query: str, available_datasets: List[str], default_datasets: Optional[List[str]] = None) -> 'SpatialFilterSpec'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | `str` |  | User's natural language spatial query, e.g. ``"show schools within 5 miles of the warehouse at 40.7, -74.0"``. |
| `available_datasets` | `List[str]` |  | List of spatially-queryable dataset names. |
| `default_datasets` | `Optional[List[str]]` | `None` | Datasets to query if none are inferred from the query text. |

Returns: `'SpatialFilterSpec'` — A validated SpatialFilterSpec.

Raises:

- `ValueError` — If the query cannot be parsed into a valid spec.

## Alias `SpatialFeatureCollection`

Re-exported from [`parrot.tools.dataset_manager.spatial.contracts.SpatialFeatureCollection`](API-Reference-parrot.tools.dataset_manager.spatial.contracts).

## Class `SpatialFilterEnvelope`

Typed AgenTalk pass-through envelope for spatial filter requests.

Forwards to ``DatasetManager.spatial_filter`` WITHOUT invoking the agent
loop (``AbstractBot.run()``), conversation memory, or session history.

This is a typed pass-through only: the chat UI sends a map selection (or
reads a map reference from a previous LLM turn) and forwards the spec
directly to the filter — no agent reasoning cycle.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `'SpatialFilterSpec'` |  | The spatial filter spec (point, radius, datasets). |
| `agent_id` | `str` |  | Identifier for the agent whose DatasetManager to use. |
| `cap_per_dataset` | `int` | `1000` | Hard cap on returned features per dataset. |
| `channel` | `str` | `'agentalk'` | Originating channel (defaults to ``"agentalk"``). |

### Method `SpatialFilterEnvelope.forward`

Forward the spec to DatasetManager.spatial_filter.

Does NOT call AbstractBot.run() or touch conversation memory.
This is a direct, stateless call to the spatial filter method.

Returns the legacy ``SpatialFeatureCollection`` merged shape via
``SpatialResult.as_feature_collection()`` for backward compatibility
with existing AgenTalk callers (FEAT-221 compat shim).

`forward(dataset_manager: 'DatasetManager') -> 'SpatialFeatureCollection'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `dataset_manager` | `'DatasetManager'` |  | A ready DatasetManager instance with the relevant datasets registered. |

Returns: `'SpatialFeatureCollection'` — SpatialFeatureCollection — identical shape to the pre-FEAT-221 path.

## Class `SpatialFilterHandler`

aiohttp handler for spatial filter endpoints.

Both POST endpoints return the same ``SpatialFeatureCollection`` JSON
so the frontend is mode-agnostic (spec G1).

Note: This handler is designed to be imported and mounted by the
``ai-parrot-server`` package.  It does not inherit from ``BaseView``
directly to keep the core ``ai-parrot`` package server-independent;
the server package wraps it as needed.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `request` | `web.Request` |  |  |

### Method `SpatialFilterHandler.post`

Handle POST requests for both direct and NL→spec paths.

The path discriminator is the ``?mode=direct`` (default) or ``?mode=nl``
query parameter, or the presence/absence of a ``query`` field in the body.

`post() -> web.Response`

Returns: `web.Response` — JSON response with ``SpatialFeatureCollection``.

### Method `SpatialFilterHandler.get`

GET /api/v1/spatial/{agent_id}/manifest — spatial dataset manifest.

`get() -> web.Response`

Returns: `web.Response` — JSON list of spatial dataset entries (layer, geodesic, property_cols).

## Alias `SpatialFilterSpec`

Re-exported from [`parrot.tools.dataset_manager.spatial.contracts.SpatialFilterSpec`](API-Reference-parrot.tools.dataset_manager.spatial.contracts).

## Attribute `logger`
