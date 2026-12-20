# parrot.experts.bootstrap

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/experts/bootstrap.py)

Load domain experts into an AgentRegistry from any host (FEAT-778 M14).

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Attribute `EXPERTS_WIKI_DIRNAME`

## Alias `ExpertRegistry`

Re-exported from [`parrot.experts.registry.ExpertRegistry`](API-Reference-parrot.experts.registry).

## Function `load_experts`

Discover, seed, and register experts without preventing host startup.

`load_experts(agent_registry: Any, *, agents_dir: Path | None = None, workspace: Path | None = None, wiki_toolkit: Any = None, bookstore: Any = None, enabled: bool = True) -> ExpertRegistry | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_registry` | `Any` |  | Registry receiving the loaded expert instances. |
| `agents_dir` | `Path \| None` | `None` | Optional root containing user-supplied agent bundles. |
| `workspace` | `Path \| None` | `None` | Optional workspace supplied to expert agents. |
| `wiki_toolkit` | `Any` | `None` | Optional host-provided wiki toolkit. |
| `bookstore` | `Any` | `None` | Optional host-provided bookstore dependency. |
| `enabled` | `bool` | `True` | Whether expert discovery is enabled for this host. |

Returns: `ExpertRegistry | None` — The populated registry, or ``None`` when disabled or loading fails.
