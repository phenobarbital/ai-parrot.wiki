# parrot.handlers.studio.files

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/studio/files.py)

Studio per-agent asset file management — identity/kb/skills CRUD
(FEAT-467 TASK-2514).

Exposes sandboxed CRUD for ``AGENTS_DIR/<agent>/{identity,kb,skills}/``.
Changes take effect only after an explicit reload (FEAT-467 TASK-2510/
TASK-2512) — every mutating response flags ``reload_required: true``;
this handler never triggers a reload itself (resolved decision, spec §3
Module 6).

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `BotModel`

Re-exported from [`parrot.handlers.models.BotModel`](API-Reference-parrot.handlers.models).

## Attribute `IDENTITY_FILENAMES`

## Alias `IDENTITY_FILES`

Re-exported from [`parrot.bots.prompts.identity.IDENTITY_FILES`](API-Reference-parrot.bots.prompts.identity).

## Attribute `KB_EXTENSIONS`

## Alias `StudioAssetInput`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAssetInput`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioBaseView`

Re-exported from [`parrot.handlers.studio._base.StudioBaseView`](API-Reference-parrot.handlers.studio._base).

## Alias `StudioError`

Re-exported from [`parrot.handlers.studio.models.StudioError`](API-Reference-parrot.handlers.studio.models).

## Class `StudioFilesHandler`

``/api/v1/astudio/agents/{name}/files/{kind}[/{filename:.*}]``.

GET (list a kind, or read one file), PUT (write — owner-enforced),
DELETE (remove — owner-enforced, always allowed even for an in-use
file).

### Method `StudioFilesHandler.get`

List a kind or read one file (database mode: ``StudioAssetService``).

`get()`

### Method `StudioFilesHandler.put`

Write one file (database mode: ``StudioAssetService``).

`put()`

### Method `StudioFilesHandler.delete`

Delete one file (database mode: ``StudioAssetService``).

`delete()`

## Attribute `VALID_KINDS`

## Alias `is_valid_slug`

Re-exported from [`parrot.handlers.studio._base.is_valid_slug`](API-Reference-parrot.handlers.studio._base).

## Alias `parse_skill_file`

Re-exported from [`parrot.skills.parsers.parse_skill_file`](API-Reference-parrot.skills.parsers).

## Alias `resolve_safe_path`

Re-exported from [`parrot.handlers.studio._base.resolve_safe_path`](API-Reference-parrot.handlers.studio._base).
