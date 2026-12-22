# parrot.sdd.scripts.hook_context

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/sdd/scripts/hook_context.py)

Write the /sdd-done closeout hook context JSON (FEAT-1043; replaces the inline python3 heredoc).

## Function `build_context`

Return the /sdd-done hook context: the keys of spec §2 Data Models, from the heredoc's env variables.

`build_context(env: Mapping[str, str]) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Mapping[str, str]` |  |  |

Returns: `dict[str, Any]`

Raises:

- `KeyError` — a required variable (FEAT_ID, SPEC_PATH, BRANCH, BASE_BRANCH, WORKTREE_PATH) is missing.

## Function `main`

``parrot sdd closeout context <out.json>``: write ``build_context(os.environ)``; 0, or 2 with ``ERROR:`` on a missing variable.

`main(argv: Sequence[str] | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Sequence[str] \| None` | `None` |  |

Returns: `int`
