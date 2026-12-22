# parrot.experts.registry

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/experts/registry.py)

ExpertRegistry: discover, seed, build and register domain experts (FEAT-778 M2).

## Alias `ADRSource`

Re-exported from [`parrot.experts.knowledge.sources.adr.ADRSource`](API-Reference-parrot.experts.knowledge.sources.adr).

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `BUNDLED_EXPERTS_DIR`

Re-exported from [`parrot.experts.loader.BUNDLED_EXPERTS_DIR`](API-Reference-parrot.experts.loader).

## Alias `BookstoreSource`

Re-exported from [`parrot.experts.knowledge.sources.bookstore.BookstoreSource`](API-Reference-parrot.experts.knowledge.sources.bookstore).

## Alias `BundledSource`

Re-exported from [`parrot.experts.knowledge.sources.bundled.BundledSource`](API-Reference-parrot.experts.knowledge.sources.bundled).

## Alias `DuplicateExpertError`

Re-exported from [`parrot.experts.models.DuplicateExpertError`](API-Reference-parrot.experts.models).

## Alias `EXPERTS_DIRNAME`

Re-exported from [`parrot.experts.loader.EXPERTS_DIRNAME`](API-Reference-parrot.experts.loader).

## Alias `EpisodeSource`

Re-exported from [`parrot.experts.knowledge.sources.episodes.EpisodeSource`](API-Reference-parrot.experts.knowledge.sources.episodes).

## Alias `ExpertAgent`

Re-exported from [`parrot.experts.agent.ExpertAgent`](API-Reference-parrot.experts.agent).

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](API-Reference-parrot.experts.models).

## Alias `ExpertKnowledgeError`

Re-exported from [`parrot.experts.models.ExpertKnowledgeError`](API-Reference-parrot.experts.models).

## Class `ExpertRegistry`

Own expert bundles and the ExpertAgents built from them.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_registry` | `Any` |  | Registry that owns the constructed expert agents. |
| `agents_dir` | `Path \| None` | `None` | Workspace root containing local expert bundles. |
| `workspace` | `Path \| None` | `None` | Governance workspace used during knowledge resolution. |
| `bundled_dir` | `Path \| None` | `BUNDLED_EXPERTS_DIR` | Optional root containing bundled expert bundles. |
| `wiki_toolkit` | `Any` | `None` | Optional host wiki toolkit. |
| `bookstore` | `Any` | `None` | Optional host bookstore service. |
| `decisions` | `Any` | `None` | Optional host decision service. |
| `seed_knowledge` | `bool` | `True` | Whether empty expert wiki namespaces may be seeded. |
| `model_overrides` | `Mapping[str, Mapping[str, Any]] \| None` | `None` | Per-manifest-name model settings applied over tier defaults. |

### Method `ExpertRegistry.report`

Return a shallow copy of the loading report.

`report() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `ExpertRegistry.names`

Return loaded expert names in deterministic order.

`names() -> list[str]`

Returns: `list[str]`

### Method `ExpertRegistry.get`

Return the global phase-one expert instance by name.

Tenant-specific expert views are intentionally not built during phase one.

`get(name: str, *, tenant: str | None = None) -> ExpertAgent`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Loaded expert name. |
| `tenant` | `str \| None` | `None` | Accepted for forward compatibility; ignored with a warning in phase one. |

Returns: `ExpertAgent` — The global expert instance.

Raises:

- `KeyError` — No expert with that name is loaded.

### Method `ExpertRegistry.load`

Discover, admit, build, register, and apply PBAC policies for experts.

`load() -> int`

Returns: `int`

### Method `ExpertRegistry.effective_model`

Return an isolated copy of a loaded expert's selected model configuration.

`effective_model(name: str) -> ModelConfig`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Loaded expert manifest name. |

Returns: `ModelConfig` — A deep copy of the runtime agent model configuration.

Raises:

- `KeyError` — The expert has not loaded successfully.

## Alias `ExpertView`

Re-exported from [`parrot.experts.view.ExpertView`](API-Reference-parrot.experts.view).

## Alias `GraphIndexSource`

Re-exported from [`parrot.experts.knowledge.sources.graphindex.GraphIndexSource`](API-Reference-parrot.experts.knowledge.sources.graphindex).

## Alias `KnowledgeResolver`

Re-exported from [`parrot.experts.knowledge.resolver.KnowledgeResolver`](API-Reference-parrot.experts.knowledge.resolver).

## Alias `ModelConfig`

Re-exported from [`parrot.models.basic.ModelConfig`](API-Reference-parrot.models.basic).

## Alias `WikiSource`

Re-exported from [`parrot.experts.knowledge.sources.wiki.WikiSource`](API-Reference-parrot.experts.knowledge.sources.wiki).

## Alias `WorkspaceSource`

Re-exported from [`parrot.experts.knowledge.sources.workspace.WorkspaceSource`](API-Reference-parrot.experts.knowledge.sources.workspace).

## Alias `discover_expert_bundles`

Re-exported from [`parrot.experts.loader.discover_expert_bundles`](API-Reference-parrot.experts.loader).

## Alias `effective_allowlist`

Re-exported from [`parrot.experts.policy.effective_allowlist`](API-Reference-parrot.experts.policy).

## Alias `effective_toolkits`

Re-exported from [`parrot.experts.policy.effective_toolkits`](API-Reference-parrot.experts.policy).

## Alias `expert_policy_rules`

Re-exported from [`parrot.experts.policy.expert_policy_rules`](API-Reference-parrot.experts.policy).

## Alias `model_config_for`

Re-exported from [`parrot.experts.policy.model_config_for`](API-Reference-parrot.experts.policy).
