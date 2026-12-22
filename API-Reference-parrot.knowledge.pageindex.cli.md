# parrot.knowledge.pageindex.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/knowledge/pageindex/cli.py)

``parrot pageindex`` command group (FEAT-846).

## Function `optimize`

Dry-run (default) or apply the optimizer on TREE in STORAGE_DIR.

`optimize(tree: str, storage_dir: str, node: Optional[str], apply: bool, llm: Optional[str], target_tokens: Optional[int], as_json: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `str` |  |  |
| `storage_dir` | `str` |  |  |
| `node` | `Optional[str]` |  |  |
| `apply` | `bool` |  |  |
| `llm` | `Optional[str]` |  |  |
| `target_tokens` | `Optional[int]` |  |  |
| `as_json` | `bool` |  |  |

## Function `pageindex`

PageIndex trees (optimize, inspect).

`pageindex() -> None`
