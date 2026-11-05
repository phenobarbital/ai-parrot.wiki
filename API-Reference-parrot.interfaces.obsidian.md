# parrot.interfaces.obsidian

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/interfaces/obsidian/__init__.py)

Shared Obsidian vault interface (FEAT-392 + shared-interface work).

One vault-access + parsing core reused by:

* ``parrot.tools.obsidian.ObsidianToolkit`` — agent-facing tools
* ``parrot.loaders.obsidian`` — PageIndex/GraphIndex vault ingestion
* ``parrot.knowledge.wiki.vault_scan`` — wikitoolkit vault build mode

Two backends implement :class:`ObsidianVaultInterface`:
:class:`LocalVaultBackend` (direct filesystem, primary) and
:class:`RestVaultBackend` (Obsidian Local REST API plugin, optional).

## Alias `CANVAS_SUFFIX`

Re-exported from [`parrot.interfaces.obsidian.models.CANVAS_SUFFIX`](ref:parrot.interfaces.obsidian.models).

## Alias `DEFAULT_SKIP_PATTERNS`

Re-exported from [`parrot.interfaces.obsidian.models.DEFAULT_SKIP_PATTERNS`](ref:parrot.interfaces.obsidian.models).

## Alias `ExtractionGranularity`

Re-exported from [`parrot.interfaces.obsidian.models.ExtractionGranularity`](ref:parrot.interfaces.obsidian.models).

## Alias `LocalVaultBackend`

Re-exported from [`parrot.interfaces.obsidian.local.LocalVaultBackend`](ref:parrot.interfaces.obsidian.local).

## Alias `NOTE_SUFFIX`

Re-exported from [`parrot.interfaces.obsidian.models.NOTE_SUFFIX`](ref:parrot.interfaces.obsidian.models).

## Alias `OKF_KEY`

Re-exported from [`parrot.interfaces.obsidian.okf.OKF_KEY`](ref:parrot.interfaces.obsidian.okf).

## Alias `ObsidianCanvas`

Re-exported from [`parrot.interfaces.obsidian.models.ObsidianCanvas`](ref:parrot.interfaces.obsidian.models).

## Alias `ObsidianCanvasCard`

Re-exported from [`parrot.interfaces.obsidian.models.ObsidianCanvasCard`](ref:parrot.interfaces.obsidian.models).

## Alias `ObsidianLink`

Re-exported from [`parrot.interfaces.obsidian.models.ObsidianLink`](ref:parrot.interfaces.obsidian.models).

## Alias `ObsidianNote`

Re-exported from [`parrot.interfaces.obsidian.models.ObsidianNote`](ref:parrot.interfaces.obsidian.models).

## Alias `ObsidianNoteParser`

Re-exported from [`parrot.interfaces.obsidian.parser.ObsidianNoteParser`](ref:parrot.interfaces.obsidian.parser).

## Alias `ObsidianVaultInterface`

Re-exported from [`parrot.interfaces.obsidian.abstract.ObsidianVaultInterface`](ref:parrot.interfaces.obsidian.abstract).

## Alias `RestVaultBackend`

Re-exported from [`parrot.interfaces.obsidian.rest.RestVaultBackend`](ref:parrot.interfaces.obsidian.rest).

## Alias `VaultAccessError`

Re-exported from [`parrot.interfaces.obsidian.abstract.VaultAccessError`](ref:parrot.interfaces.obsidian.abstract).

## Alias `VaultFileInfo`

Re-exported from [`parrot.interfaces.obsidian.models.VaultFileInfo`](ref:parrot.interfaces.obsidian.models).

## Alias `VaultIndex`

Re-exported from [`parrot.interfaces.obsidian.index.VaultIndex`](ref:parrot.interfaces.obsidian.index).

## Alias `VaultIngestConfig`

Re-exported from [`parrot.interfaces.obsidian.models.VaultIngestConfig`](ref:parrot.interfaces.obsidian.models).

## Alias `VaultIngestReport`

Re-exported from [`parrot.interfaces.obsidian.models.VaultIngestReport`](ref:parrot.interfaces.obsidian.models).

## Alias `VaultSearchHit`

Re-exported from [`parrot.interfaces.obsidian.models.VaultSearchHit`](ref:parrot.interfaces.obsidian.models).

## Alias `apply_okf`

Re-exported from [`parrot.interfaces.obsidian.okf.apply_okf`](ref:parrot.interfaces.obsidian.okf).

## Function `create_vault_backend`

Factory for vault backends.

`create_vault_backend(backend: Literal['local', 'rest'] = 'local', **kwargs: Any) -> ObsidianVaultInterface`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `backend` | `Literal['local', 'rest']` | `'local'` | ``"local"`` (filesystem, requires ``vault_path``) or ``"rest"`` (Local REST API plugin, accepts ``base_url``, ``api_key``, ``verify_ssl``, ``timeout``). |
| `**kwargs` | `Any` | `{}` | Forwarded to the backend constructor. |

Returns: `ObsidianVaultInterface` — A configured, unopened backend instance.

Raises:

- `ValueError` — For an unknown backend name.

## Alias `normalize_relates_target`

Re-exported from [`parrot.interfaces.obsidian.okf.normalize_relates_target`](ref:parrot.interfaces.obsidian.okf).

## Alias `parse_canvas`

Re-exported from [`parrot.interfaces.obsidian.parser.parse_canvas`](ref:parrot.interfaces.obsidian.parser).

## Alias `project_okf_block`

Re-exported from [`parrot.interfaces.obsidian.okf.project_okf_block`](ref:parrot.interfaces.obsidian.okf).

## Alias `read_okf`

Re-exported from [`parrot.interfaces.obsidian.okf.read_okf`](ref:parrot.interfaces.obsidian.okf).

## Alias `validate_okf`

Re-exported from [`parrot.interfaces.obsidian.okf.validate_okf`](ref:parrot.interfaces.obsidian.okf).
