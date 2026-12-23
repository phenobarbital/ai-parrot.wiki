# parrot.knowledge.ontology.guarded_tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/ontology/guarded_tools.py)

Request-local, policy-guarded tools for governed ontology agents (FEAT-1007 M4).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](API-Reference-parrot.tools.abstract).

## Alias `AbstractToolkit`

Re-exported from [`parrot.tools.toolkit.AbstractToolkit`](API-Reference-parrot.tools.toolkit).

## Alias `GraphPolicy`

Re-exported from [`parrot.knowledge.ontology.policy.GraphPolicy`](API-Reference-parrot.knowledge.ontology.policy).

## Attribute `Guard`

Raises PermissionError to deny a call, ValueError for a malformed argument.

## Attribute `GuardFactory`

Build a named guard (an argument Guard, or a NamedGuard with argument and/or result checks) from one grant.

## Alias `MergedOntology`

Re-exported from [`parrot.knowledge.ontology.schema.MergedOntology`](API-Reference-parrot.knowledge.ontology.schema).

## Class `NamedGuard`

What a GuardFactory may return when its guard also (or only) checks results.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `arguments` | `Guard \| None` | `None` |  |
| `result` | `ResultGuard \| None` | `None` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `arguments` | `Guard \| None` | `None` |  |
| `result` | `ResultGuard \| None` | `None` |  |

## Class `OntologyToolBuilder`

Build the guarded tools the authorized policies grant for one turn.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology` | `MergedOntology` |  | Merged ontology containing the operation contracts. |
| `catalog` | `PolicyCatalog` |  | Catalog used for role-based guard exceptions. |
| `toolkit_factories` | `Mapping[str, ToolkitFactory]` |  | Factories keyed by ``ToolGrant.toolkit``. |
| `guard_factories` | `Mapping[str, GuardFactory] \| None` | `None` | Named guard factories keyed by declaration name. |

### Method `OntologyToolBuilder.build`

Build tools granted by the authorized policies.

With ``materialize=False``, no toolkit factory is called. Otherwise, each needed
toolkit is built once, its original tools remain owned by one local manager, and only
guarded wrappers are published. Factory availability failures become source statuses;
propagated build failures and cancellation release all partial resources first.

`build(policies: Mapping[str, GraphPolicy], principal: Principal, *, materialize: bool = True) -> OntologyToolBundle`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policies` | `Mapping[str, GraphPolicy]` |  | Authorized policies, conventionally keyed by operation id. |
| `principal` | `Principal` |  | Authenticated caller for declarative and named guards. |
| `materialize` | `bool` | `True` | Whether to instantiate toolkits and wrappers. |

Returns: `OntologyToolBundle` — The request-local tool bundle.

## Class `OntologyToolBundle`

Tools of one turn plus the resources that own them.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `list[AbstractTool]` | `list()` |  |
| `toolkits` | `list[AbstractToolkit]` | `list()` |  |
| `local_managers` | `list[ToolManager]` | `list()` |  |
| `source_status` | `dict[str, str]` | `dict()` |  |
| `authorized_tool_names` | `list[str]` | `list()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tools` | `list[AbstractTool]` | `field(default_factory=list)` |  |
| `toolkits` | `list[AbstractToolkit]` | `field(default_factory=list)` |  |
| `local_managers` | `list[ToolManager]` | `field(default_factory=list)` |  |
| `source_status` | `dict[str, str]` | `field(default_factory=dict)` |  |
| `authorized_tool_names` | `list[str]` | `field(default_factory=list)` |  |

### Method `OntologyToolBundle.cleanup`

Idempotently release every distinct owning manager via ``cleanup_toolkits()``.

Cancellation of the caller propagates only after release attempts finish.

`cleanup() -> None`

## Alias `PolicyCatalog`

Re-exported from [`parrot.knowledge.ontology.policy.PolicyCatalog`](API-Reference-parrot.knowledge.ontology.policy).

## Class `PolicyGuardedTool`

Wrap a local read-only tool; run ontology guards before it; keep its framework gates.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inner` | `AbstractTool` |  |  |
| `guards` | `Sequence[Guard]` | `()` |  |
| `result_guards` | `Sequence[ResultGuard]` | `()` |  |
| `policy_note` | `str \| None` | `None` |  |

### Method `PolicyGuardedTool.get_schema`

Inner schema with this wrapper's name and policy-annotated description.

`get_schema() -> dict[str, Any]`

Returns: `dict[str, Any]`

## Alias `Principal`

Re-exported from [`parrot.knowledge.ontology.principal.Principal`](API-Reference-parrot.knowledge.ontology.principal).

## Attribute `ResultGuard`

Check one call's guarded kwargs and the inner tool's raw result; raise PermissionError to withhold it.

## Class `SourceUnavailable`

Raised by a toolkit factory; ``str(exc)`` is a safe, user-visible reason.

## Class `ToolBuildRequest`

What a toolkit factory receives for one turn.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |
| `policies` | `Mapping[str, GraphPolicy]` |  |  |
| `local_managers` | `list[ToolManager]` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `principal` | `Principal` |  |  |
| `policies` | `Mapping[str, GraphPolicy]` |  |  |
| `local_managers` | `list[ToolManager]` |  |  |

## Alias `ToolGrant`

Re-exported from [`parrot.knowledge.ontology.schema.ToolGrant`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `ToolManager`

Re-exported from [`parrot.tools.manager.ToolManager`](API-Reference-parrot.tools.manager).

## Attribute `ToolkitFactory`

Return a request-owned toolkit and register resource ownership before fallible setup awaits.

## Alias `effective_access`

Re-exported from [`parrot.tools.toolkit.effective_access`](API-Reference-parrot.tools.toolkit).

## Attribute `logger`
