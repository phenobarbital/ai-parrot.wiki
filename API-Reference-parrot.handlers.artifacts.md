# parrot.handlers.artifacts

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/artifacts.py)

REST handler for artifact CRUD.

Provides endpoints for saving, loading, updating, and deleting
artifacts (charts, canvas tabs, infographics, dataframes, exports)
associated with a conversation thread.

FEAT-103: agent-artifact-persistency — Module 8.
FEAT-197: Added ArtifactPublicHTMLView and HTML content-negotiation.

## Alias `Artifact`

Re-exported from [`parrot.storage.models.Artifact`](API-Reference-parrot.storage.models).

## Alias `ArtifactCreator`

Re-exported from [`parrot.storage.models.ArtifactCreator`](API-Reference-parrot.storage.models).

## Class `ArtifactDetailView`

Detail operations on a single artifact.

GET    /api/v1/threads/{session_id}/artifacts/{artifact_id}  — get
PUT    /api/v1/threads/{session_id}/artifacts/{artifact_id}  — update
DELETE /api/v1/threads/{session_id}/artifacts/{artifact_id}  — delete

### Method `ArtifactDetailView.get`

Get a single artifact with full definition resolved.

Query params:
    agent_id (required): Agent/bot identifier.

`get() -> web.Response`

Returns: `web.Response`

### Method `ArtifactDetailView.put`

Update an artifact's definition.

Body:
    agent_id (required): Agent/bot identifier.
    definition (required): New definition dict.

`put() -> web.Response`

Returns: `web.Response`

### Method `ArtifactDetailView.delete`

Delete an artifact and clean up S3 data.

Query params:
    agent_id (required): Agent/bot identifier.

`delete() -> web.Response`

Returns: `web.Response`

## Class `ArtifactListView`

List and create artifacts for a thread.

GET  /api/v1/threads/{session_id}/artifacts      — list summaries
POST /api/v1/threads/{session_id}/artifacts      — create artifact

### Method `ArtifactListView.get`

List all artifacts for a session as lightweight summaries.

Query params:
    agent_id (required): Agent/bot identifier.

`get() -> web.Response`

Returns: `web.Response`

### Method `ArtifactListView.post`

Save a new artifact.

Body:
    artifact_id (required): Unique artifact identifier.
    artifact_type (required): One of chart, canvas, infographic, dataframe, export.
    title (required): Display title.
    agent_id (required): Agent/bot identifier.
    definition (optional): Artifact definition dict.
    source_turn_id (optional): Turn that generated this artifact.
    created_by (optional): "user", "agent", or "system" (default "user").

`post() -> web.Response`

Returns: `web.Response`

## Class `ArtifactPublicHTMLView`

Public HTML serving endpoint for infographic artifacts.

Design B (per TASK-1322): signature validated in-app, HTML streamed
from ``Artifact.definition.html``; full CSP header set applied.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

### Method `ArtifactPublicHTMLView.get`

Serve the frozen infographic HTML for a valid signature.

`get() -> web.Response`

Returns: `web.Response`

## Alias `ArtifactType`

Re-exported from [`parrot.storage.models.ArtifactType`](API-Reference-parrot.storage.models).

## Alias `build_csp_headers`

Re-exported from [`parrot.handlers.csp.build_csp_headers`](API-Reference-parrot.handlers.csp).

## Alias `frame_ancestors_from_env`

Re-exported from [`parrot.handlers.csp.frame_ancestors_from_env`](API-Reference-parrot.handlers.csp).
