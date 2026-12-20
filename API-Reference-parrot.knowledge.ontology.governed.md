# parrot.knowledge.ontology.governed

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/ontology/governed.py)

Governed ontology context for one authorized caller (FEAT-1007 M6).

## Alias `ContextEnvelope`

Re-exported from [`parrot.knowledge.ontology.schema.ContextEnvelope`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `EnrichedContext`

Re-exported from [`parrot.knowledge.ontology.schema.EnrichedContext`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `GraphPolicy`

Re-exported from [`parrot.knowledge.ontology.policy.GraphPolicy`](API-Reference-parrot.knowledge.ontology.policy).

## Alias `MergedOntology`

Re-exported from [`parrot.knowledge.ontology.schema.MergedOntology`](API-Reference-parrot.knowledge.ontology.schema).

## Alias `OntologyToolBundle`

Re-exported from [`parrot.knowledge.ontology.guarded_tools.OntologyToolBundle`](API-Reference-parrot.knowledge.ontology.guarded_tools).

## Alias `Principal`

Re-exported from [`parrot.knowledge.ontology.principal.Principal`](API-Reference-parrot.knowledge.ontology.principal).

## Function `build_governed_context`

Return ``state='ok'`` with ``context.source='ontology'``.

``graph_context[0]`` = {caller, today, authorized_groups, **extra}; then one row per
authorized group, sorted: group, title, description, source_status, knowledge, skills,
operations (policy_id, operation_id, revision, description, scope, max_rows, allowed_tools
as ``'<toolkit>.<method>'``). ``tool_hint`` names ``bundle.authorized_tool_names`` or states
that no business tool is available. ``metadata``: tenant, groups, policy_ids, revisions,
operations, skills, authorized_tools, source_status.

`build_governed_context(*, ontology: MergedOntology, tenant_id: str, principal: Principal, policies: Mapping[str, GraphPolicy], knowledge: Mapping[str, dict[str, Any]], group_titles: Mapping[str, str], skills: Mapping[str, str], bundle: OntologyToolBundle, today: date, extra: Mapping[str, Any] | None = None) -> ContextEnvelope`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ontology` | `MergedOntology` |  | Merged ontology containing ``governance`` and ``operations``. |
| `tenant_id` | `str` |  | Active tenant identifier recorded in metadata. |
| `principal` | `Principal` |  | Resolved authenticated principal for the turn. |
| `policies` | `Mapping[str, GraphPolicy]` |  | Authorized policies keyed by operation id. |
| `knowledge` | `Mapping[str, dict[str, Any]]` |  | Knowledge documents keyed by knowledge id. |
| `group_titles` | `Mapping[str, str]` |  | Optional display titles keyed by group id. |
| `skills` | `Mapping[str, str]` |  | Loaded skill bodies keyed by skill name. |
| `bundle` | `OntologyToolBundle` |  | Turn tool bundle providing ``source_status`` and ``authorized_tool_names``. |
| `today` | `date` |  | Current date serialized as ISO-8601 in ``graph_context[0]``. |
| `extra` | `Mapping[str, Any] \| None` | `None` | Optional extra keys merged into ``graph_context[0]``; must not use reserved keys. |

Returns: `ContextEnvelope` — ``ContextEnvelope`` with ``state='ok'`` and ``EnrichedContext(source='ontology', ...)``.

Raises:

- `ValueError` — When ``extra`` uses a reserved key.
