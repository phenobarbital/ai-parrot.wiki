# parrot.handlers.studio.skills_catalog._glue

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-server/src/parrot/handlers/studio/skills_catalog/_glue.py)

Request-less glue over the legacy catalogue persistence helpers, for non-HTTP callers (the meta-agent tool).

## Class `SkillsCatalogGlue`

The SAME ``_insert_entry`` / ``_dual_write_to_registry`` / ``_flag_stale`` the HTTP handler uses, minus a request.

The helpers only need ``self.request.app`` and ``self.logger``; both are plain attributes here (the HTTP views
expose ``request`` as a read-only property, so a handler instance cannot be built without a real request).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` |  |  |
