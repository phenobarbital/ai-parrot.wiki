# parrot.manager.studio_builder

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/manager/studio_builder.py)

Build a Studio agent instance from one storage snapshot (spec §2.7). Never registers anything.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](ref:parrot.bots.abstract).

## Alias `AgentMCPServerSpec`

Re-exported from [`parrot.tools.spec.AgentMCPServerSpec`](ref:parrot.tools.spec).

## Alias `AgentRegistry`

Re-exported from [`parrot.registry.registry.AgentRegistry`](ref:parrot.registry.registry).

## Alias `BotConfig`

Re-exported from [`parrot.registry.registry.BotConfig`](ref:parrot.registry.registry).

## Alias `IDENTITY_FILES`

Re-exported from [`parrot.bots.prompts.identity.IDENTITY_FILES`](ref:parrot.bots.prompts.identity).

## Class `StudioAgentBuilder`

§2.7 build: gate → factory with the explicit constructor map → versioned asset dir → stamps → configure.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `registry` | `'AgentRegistry'` |  |  |
| `runtime_dir` | `Path` |  |  |
| `tooling_gate` | `StudioToolingGate` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `runtime_dir` | `Path` | Root of the versioned asset directories (``<root>/<agent_id>/v<version>``). |

### Method `StudioAgentBuilder.build`

Build one instance; on failure clean the half-built bot once, remove its directory and raise.

`build(snapshot: StudioAgentSnapshot, app: 'web.Application', *, part: StudioPartition) -> tuple['AbstractBot', Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `snapshot` | `StudioAgentSnapshot` |  |  |
| `app` | `'web.Application'` |  |  |
| `part` | `StudioPartition` |  |  |

Returns: `tuple['AbstractBot', Path]`

Raises:

- `StudioToolingRefused` — the tenant policy refuses the stored tooling (fails the build closed).
- `AgentReloadError` — any other failure (class refused/unknown, factory error, ``configure()`` error).

## Alias `StudioAgentSnapshot`

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentSnapshot`](ref:parrot.handlers.studio.storage.models).

## Alias `StudioClassAllowlist`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioClassAllowlist`](ref:parrot.handlers.studio.storage.services._common).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](ref:parrot.handlers.studio.storage.models).

## Alias `StudioToolingGate`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioToolingGate`](ref:parrot.handlers.studio.storage.services._common).

## Alias `StudioToolingRefused`

Re-exported from [`parrot.handlers.studio.storage.models.StudioToolingRefused`](ref:parrot.handlers.studio.storage.models).

## Alias `ToolConfig`

Re-exported from [`parrot.models.basic.ToolConfig`](ref:parrot.models.basic).

## Alias `ToolkitSpec`

Re-exported from [`parrot.tools.spec.ToolkitSpec`](ref:parrot.tools.spec).

## Attribute `logger`

## Alias `normalized_tooling_for`

Re-exported from [`parrot.handlers.studio.storage.services._common.normalized_tooling_for`](ref:parrot.handlers.studio.storage.services._common).

## Alias `studio_conversation_kwargs`

Re-exported from [`parrot.handlers.studio.conversation.studio_conversation_kwargs`](ref:parrot.handlers.studio.conversation).
