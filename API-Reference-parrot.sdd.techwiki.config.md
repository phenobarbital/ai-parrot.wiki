# parrot.sdd.techwiki.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/sdd/techwiki/config.py)

TechwikiConfig — Pydantic v2 model for the ``techwiki`` section of ``sdd/config.json``.

## Class `TechwikiConfig`

Settings for the technical-wiki pipeline.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source_dir` | `str` | `'wiki'` |  |
| `index_file` | `str` | `'wiki/_index.yaml'` |  |
| `packages` | `list[TechwikiPackage]` | `[]` |  |
| `include_adrs` | `list[str]` | `['docs/decisions/**/*.md']` |  |
| `adr_section` | `str` | `'Decisions'` |  |
| `reference_section` | `str` | `'API Reference'` |  |
| `site_url` | `str \| None` | `None` |  |
| `source_url` | `str \| None` | `None` |  |
| `exclude` | `list[str]` | `[]` |  |

## Class `TechwikiPackage`

One Python distribution in the workspace whose public API is rendered.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dist` | `str` |  |  |
| `src` | `str` |  |  |
| `roots` | `list[str]` |  |  |

## Function `load_techwiki_config`

Return the ``techwiki`` section of ``sdd/config.json`` or defaults.

`load_techwiki_config(root: Path) -> TechwikiConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root directory. |

Returns: `TechwikiConfig` — Parsed technical-wiki settings, or defaults when no section exists.

## Attribute `logger`
