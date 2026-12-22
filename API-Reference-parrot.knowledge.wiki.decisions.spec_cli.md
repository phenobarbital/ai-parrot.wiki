# parrot.knowledge.wiki.decisions.spec_cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/decisions/spec_cli.py)

``wikitoolkit spec`` / ``wikitoolkit decisions`` decision-audit CLI.

## Function `consequences`

Render or check the generated governing-decision sections.

`consequences() -> None`

## Function `consequences_check`

Check generated sections using the decision-audit exit matrix.

`consequences_check(spec_path: str, path_: str | None, as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec_path` | `str` |  |  |
| `path_` | `str \| None` |  |  |
| `as_json` | `bool` |  |  |

## Function `consequences_render`

Write generated sections into a spec and exit with its report code.

`consequences_render(spec_path: str, path_: str | None, budget: int, as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec_path` | `str` |  |  |
| `path_` | `str \| None` |  |  |
| `budget` | `int` |  |  |
| `as_json` | `bool` |  |  |

## Function `decisions`

Publish approved decision batches into the decision plane.

`decisions() -> None`

## Function `decisions_publish`

Publish one approved batch all-or-nothing.

`decisions_publish(batch_id: str, path_: str | None, as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `batch_id` | `str` |  |  |
| `path_` | `str \| None` |  |  |
| `as_json` | `bool` |  |  |

## Function `spec`

Decision audit for SDD specs: governing decisions and consequences.

`spec() -> None`

## Function `spec_governing`

Render the governing-decisions dossier to stdout without writing it.

`spec_governing(spec_path: str, path_: str | None, budget: int, as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec_path` | `str` |  |  |
| `path_` | `str \| None` |  |  |
| `budget` | `int` |  |  |
| `as_json` | `bool` |  |  |
