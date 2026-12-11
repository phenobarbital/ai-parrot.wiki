# parrot.handlers.studio.skills_catalog._helpers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/studio/skills_catalog/_helpers.py)

Module-level helpers of the shared skills catalog: shared-index registry, markdown validation, reconcile.

## Attribute `DEFAULT_ORG_ID`

## Attribute `SHARED_NAMESPACE_SUFFIX`

## Alias `SkillCatalogEntry`

Re-exported from [`parrot.handlers.models.skills_catalog.SkillCatalogEntry`](API-Reference-parrot.handlers.models.skills_catalog).

## Function `index_published_skill`

Best-effort upload of a published/updated catalogue record to the partition's derived search index.

Shared by the HTTP handler and the assistant's ``publish_skill_to_catalog`` tool. A failure never raises: the
row is flagged ``search_index_stale`` (the resync endpoint / startup reconcile repairs it) and the returned
record carries the flag; on success the record is returned unchanged (flag cleared).

`index_published_skill(app: Any, svc: Any, part: Any, rec: Any, org_id: str = DEFAULT_ORG_ID) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
| `svc` | `Any` |  |  |
| `part` | `Any` |  |  |
| `rec` | `Any` |  |  |
| `org_id` | `str` | `DEFAULT_ORG_ID` |  |

Returns: `Any`

## Attribute `logger`

## Function `org_id_from_session`

The shared-namespace org id carried by ``session`` (``userinfo.org_id``); ``"default"`` when absent.

`org_id_from_session(session: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `session` | `Any` |  |  |

Returns: `str`

## Alias `parse_skill_file`

Re-exported from [`parrot.skills.parsers.parse_skill_file`](API-Reference-parrot.skills.parsers).

## Function `reconcile_skills_catalog`

``app.on_startup`` hook: re-upload every ``search_index_stale``
catalog row into the shared registry (best-effort, never blocks
startup — spec §7 "Dual-write drift ... startup reconciliation").

`reconcile_skills_catalog(app: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  | The aiohttp Application (``app.on_startup.append(...)`` passes it automatically). |
