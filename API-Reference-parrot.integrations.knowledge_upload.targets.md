# parrot.integrations.knowledge_upload.targets

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/knowledge_upload/targets/__init__.py)

Target factory for knowledge uploads (lazy: no knowledge imports when disabled).

## Alias `IngestTarget`

Re-exported from [`parrot.integrations.knowledge_upload.targets.base.IngestTarget`](API-Reference-parrot.integrations.knowledge_upload.targets.base).

## Function `build_targets`

Instantiate the configured targets; availability is checked by the service.

`build_targets(config: KnowledgeUploadConfig) -> dict[UploadTargetKind, IngestTarget]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `KnowledgeUploadConfig` |  |  |

Returns: `dict[UploadTargetKind, IngestTarget]`
