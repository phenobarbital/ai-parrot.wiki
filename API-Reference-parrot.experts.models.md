# parrot.experts.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/experts/models.py)

Domain-expert data models, manifest invariants and errors (FEAT-778, spec §2/M1).

## Class `DuplicateExpertError`

Two bundles in the same root declare the same name.

## Class `ExpertBundle`

The validated files and metadata that make up one expert bundle.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest` | `ExpertManifest` |  |  |
| `root` | `Path` |  |  |
| `identity_dir` | `Path` |  |  |
| `persona_doc` | `Path \| None` | `None` |  |
| `knowledge_files` | `list[Path]` |  |  |
| `rules` | `RuleSet \| None` | `None` |  |
| `adr_dir` | `Path \| None` | `None` |  |
| `tenant` | `str \| None` | `None` |  |
| `origin` | `Literal['bundled', 'workspace']` | `'workspace'` |  |

## Class `ExpertBundleError`

A bundle directory is malformed (manifest, identity, `$` placeholder…).

## Class `ExpertCapabilityError`

A tool needs a capability the manifest does not declare.

## Class `ExpertError`

Base class for every domain-expert error.

## Class `ExpertKnowledgeError`

A knowledge source cannot be resolved (e.g. empty or unwritable wiki namespace).

## Class `ExpertManifest`

Machine-read expert.yaml.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `display_name` | `str` |  |  |
| `description` | `str` |  |  |
| `tier` | `ExpertTier` | `ExpertTier.BALANCED` |  |
| `toolkits` | `list[str]` |  |  |
| `tools_allow` | `list[str]` |  |  |
| `knowledge` | `list[KnowledgeSourceSpec]` |  |  |
| `capabilities` | `list[Literal['validate', 'write', 'review']]` |  |  |
| `produces` | `list[str]` |  |  |
| `global_only` | `bool` | `False` |  |

## Class `ExpertPolicyError`

A policy invariant would be violated (e.g. spawn tool in the allowlist).

## Class `ExpertTier`

Policy tier used to select an expert model configuration.

## Class `KnowledgeContext`

Resolved knowledge made available to a domain expert.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `expert` | `str` |  |  |
| `stage` | `str \| None` | `None` |  |
| `budget_tokens` | `int` |  |  |
| `layers` | `list[KnowledgeLayer]` |  |  |
| `trimmed` | `list[KnowledgeLayer]` |  |  |

### Method `KnowledgeContext.inline_text`

Concatenate inline contents for one layer name in their original order.

`inline_text(layer: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `layer` | `str` |  |  |

Returns: `str`

### Method `KnowledgeContext.retrieval_handles`

Return retrieval layers in their original order.

`retrieval_handles() -> list[KnowledgeLayer]`

Returns: `list[KnowledgeLayer]`

## Class `KnowledgeLayer`

One resolved inline or retrieval knowledge layer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `layer` | `LayerName` |  |  |
| `source` | `str` |  |  |
| `mode` | `KnowledgeMode` |  |  |
| `revision` | `str` |  |  |
| `tokens` | `int` | `0` |  |
| `content` | `str \| None` | `None` |  |
| `handle` | `dict[str, Any] \| None` | `None` |  |

## Class `KnowledgeMode`

How an expert knowledge source is made available.

## Class `KnowledgeSourceKind`

Supported expert knowledge source types.

## Class `KnowledgeSourceSpec`

One `knowledge:` entry of expert.yaml.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `KnowledgeSourceKind` |  |  |
| `mode` | `KnowledgeMode` |  |  |
| `scope` | `dict[str, list[str]]` |  |  |
| `filter` | `dict[str, list[str]]` |  |  |

## Attribute `LayerName`

## Class `RuleSet`

Parsed governance rules for one scope layer.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `layer` | `Literal['org', 'team', 'project', 'expert', 'stage']` |  |  |
| `source` | `Path` |  |  |
| `revision` | `str` |  |  |
| `mandated` | `list[str]` |  |  |
| `forbidden` | `list[str]` |  |  |

## Class `RuleSyntaxError`

A governance rules file contains a line outside the ALWAYS/NEVER grammar.

## Attribute `SPAWN_TOOL_NAME`

Type: `Final[str]`
