# parrot.manager.studio_builder

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/manager/studio_builder.py)

Build a Studio agent instance from one storage snapshot (spec §2.7). Never registers anything.

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `AgentMCPServerSpec`

Re-exported from [`parrot.tools.spec.AgentMCPServerSpec`](API-Reference-parrot.tools.spec).

## Alias `AgentRegistry`

Re-exported from [`parrot.registry.registry.AgentRegistry`](API-Reference-parrot.registry.registry).

## Alias `BotConfig`

Re-exported from [`parrot.registry.registry.BotConfig`](API-Reference-parrot.registry.registry).

## Alias `IDENTITY_FILES`

Re-exported from [`parrot.bots.prompts.identity.IDENTITY_FILES`](API-Reference-parrot.bots.prompts.identity).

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

Re-exported from [`parrot.handlers.studio.storage.models.StudioAgentSnapshot`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioClassAllowlist`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioClassAllowlist`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioPartition`

Re-exported from [`parrot.handlers.studio.storage.models.StudioPartition`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `StudioToolingGate`

Re-exported from [`parrot.handlers.studio.storage.services._common.StudioToolingGate`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `StudioToolingRefused`

Re-exported from [`parrot.handlers.studio.storage.models.StudioToolingRefused`](API-Reference-parrot.handlers.studio.storage.models).

## Alias `ToolConfig`

Re-exported from [`parrot.models.basic.ToolConfig`](API-Reference-parrot.models.basic).

## Alias `ToolkitSpec`

Re-exported from [`parrot.tools.spec.ToolkitSpec`](API-Reference-parrot.tools.spec).

## Attribute `logger`

## Alias `normalized_tooling_for`

Re-exported from [`parrot.handlers.studio.storage.services._common.normalized_tooling_for`](API-Reference-parrot.handlers.studio.storage.services._common).

## Alias `studio_conversation_kwargs`

Re-exported from [`parrot.handlers.studio.conversation.studio_conversation_kwargs`](API-Reference-parrot.handlers.studio.conversation).
