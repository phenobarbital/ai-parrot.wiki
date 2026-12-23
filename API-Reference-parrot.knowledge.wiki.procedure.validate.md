# parrot.knowledge.wiki.procedure.validate

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/wiki/procedure/validate.py)

Deterministic checks over a procedure graph (FEAT-891). Pure: no I/O.

## Attribute `ADVICE_MAX_CHARS`

## Class `GraphFinding`

One problem found in a procedure graph.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `code` | `str` |  |  |
| `severity` | `Literal['error', 'warning']` |  |  |
| `subjects` | `list[str]` |  |  |
| `message` | `str` |  |  |

## Alias `ProbeCost`

Re-exported from [`parrot.knowledge.wiki.procedure.models.ProbeCost`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Alias `ProcedureSpec`

Re-exported from [`parrot.knowledge.wiki.procedure.models.ProcedureSpec`](API-Reference-parrot.knowledge.wiki.procedure.models).

## Function `validate_graph`

Return every finding, sorted by ``(code, subjects)``.

`validate_graph(specs: Sequence[ProcedureSpec], *, known_probes: Mapping[str, ProbeCost], known_commands: Sequence[str] = ()) -> list[GraphFinding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `specs` | `Sequence[ProcedureSpec]` |  |  |
| `known_probes` | `Mapping[str, ProbeCost]` |  |  |
| `known_commands` | `Sequence[str]` | `()` |  |

Returns: `list[GraphFinding]`
