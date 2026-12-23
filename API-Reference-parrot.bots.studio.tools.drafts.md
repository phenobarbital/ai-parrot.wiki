# parrot.bots.studio.tools.drafts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/studio/tools/drafts.py)

Draft pipeline tools (TASK-2513) and the declarative bundle tool (database mode).

## Function `save_agent_bundle`

Save a declarative agent draft through ``StudioDraftService`` (database mode only).

`save_agent_bundle(name: str, bundle: dict) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Draft slug (``^[a-z0-9_-]+$``); equals ``bundle["name"]`` when given. |
| `bundle` | `dict` |  | ``{definition, toolkits, mcp_servers, assets}`` (no secrets). |

Returns: `dict` — ``{name, status, validation_report, kind, version}``, or ``{error, error_code}`` on a policy refusal.

## Function `save_agent_draft`

Save+validate a generated agent draft (TASK-2513 draft pipeline).

`save_agent_draft(name: str, source: str) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Draft slug (``^[a-z0-9_-]+$``) — becomes ``<name>.py``. |
| `source` | `str` |  | Full Python source of the candidate agent module. |

Returns: `dict` — ``{name, status, file_path, validation_report}``.

## Alias `tool`

Re-exported from [`parrot.tools.tool`](API-Reference-parrot.tools).
