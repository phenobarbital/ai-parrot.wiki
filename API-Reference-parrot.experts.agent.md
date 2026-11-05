# parrot.experts.agent

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/experts/agent.py)

The runtime agent an expert bundle produces (FEAT-778 M3).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](ref:parrot.tools.toolkit).

## Alias `Agent`

Re-exported from [`parrot.bots.agent.Agent`](ref:parrot.bots.agent).

## Class `ExpertAgent`

Agent configured from an ExpertBundle: identity, knowledge layers, and tool allowlist.

``ask`` and ``invoke`` tag usage with the expert tier. ``ask_stream`` intentionally retains
the base async-generator behavior and is not tagged by this class.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bundle` | `ExpertBundle` |  | The validated expert bundle. |
| `resolver` | `KnowledgeResolver` |  | Knowledge resolver used at configure time. |
| `model_config` | `ModelConfig` |  | Resolved model configuration. |
| `toolkits` | `Sequence[AbstractToolkit]` |  | Toolkits whose tools are filtered by ``allowed_tools``. |
| `allowed_tools` | `Sequence[str]` |  | Tool names permitted for this expert. |
| `workspace` | `Path \| None` | `None` | Optional workspace root for knowledge resolution. |
| `**kwargs` | `Any` | `{}` | Forwarded to ``Agent.__init__``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `enable_identity` | `bool` |  |
| `knowledge_context` | `KnowledgeContext \| None` |  |

### Method `ExpertAgent.ask`

Run ``Agent.ask`` with usage tagged as this expert's tier (FEAT-796).

`ask(*args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any`

### Method `ExpertAgent.invoke`

Run ``Agent.invoke`` with usage tagged as this expert's tier (FEAT-796).

`invoke(*args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any`

### Method `ExpertAgent.configure`

Base configure, identity layers, then the resolved knowledge as literal layers.

Runs last so it also covers tools registered by the base ``Agent``: the final
tool list never contains ``spawn_sub_agent``.

`configure(app: Any = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` | `Any` | `None` |  |

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](ref:parrot.experts.models).

## Alias `IdentityMixin`

Re-exported from [`parrot.bots.mixins.identity.IdentityMixin`](ref:parrot.bots.mixins.identity).

## Alias `KnowledgeContext`

Re-exported from [`parrot.experts.models.KnowledgeContext`](ref:parrot.experts.models).

## Alias `KnowledgeResolver`

Re-exported from [`parrot.experts.knowledge.resolver.KnowledgeResolver`](ref:parrot.experts.knowledge.resolver).

## Alias `ModelConfig`

Re-exported from [`parrot.models.basic.ModelConfig`](ref:parrot.models.basic).

## Alias `SPAWN_TOOL_NAME`

Re-exported from [`parrot.experts.models.SPAWN_TOOL_NAME`](ref:parrot.experts.models).

## Alias `install_layers`

Re-exported from [`parrot.experts.knowledge.render.install_layers`](ref:parrot.experts.knowledge.render).

## Alias `resolve_component_api_key`

Re-exported from [`parrot.llm_defaults.resolve_component_api_key`](ref:parrot.llm_defaults).

## Alias `usage_component`

Re-exported from [`parrot.observability.context.usage_component`](ref:parrot.observability.context).
