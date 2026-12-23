# parrot.auth.oauth2.reencrypt

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/oauth2/reencrypt.py)

Identity Vault re-encryption job (FEAT-773 M10, AC-18).

Dry-run by default; never prints token values.

## Attribute `RowClass`

## Attribute `logger`

## Function `main`

CLI entry point: --apply, --provider P (repeatable).

Bootstraps server helpers lazily (exit 2 when unavailable).
Never prints token values.

`main(argv: Optional[Sequence[str]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Optional[Sequence[str]]` | `None` |  |

Returns: `int`

## Function `reencrypt_identities`

Return {provider: {"current", "stale", "resealed", "failed"}}.

For each row:
- Acquire the principal lock (provider, user_id)
- Classify the row (current/stale/failed)
- If failed: count and continue (never write)
- If apply and not failed: re-seal the row, then verify with active key only
- Count resealed on success, failed on verification failure

Never logs or prints token values.

`reencrypt_identities(rows: Iterable[Any], lock: Callable[[str, str], AsyncContextManager[Any]], *, reseal_row: Callable[[Any], Awaitable[None]], verify_active: Callable[[Any], bool], classify: Callable[[Any], RowClass], apply: bool = False) -> Dict[str, Dict[str, int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `Iterable[Any]` |  |  |
| `lock` | `Callable[[str, str], AsyncContextManager[Any]]` |  |  |
| `reseal_row` | `Callable[[Any], Awaitable[None]]` |  |  |
| `verify_active` | `Callable[[Any], bool]` |  |  |
| `classify` | `Callable[[Any], RowClass]` |  |  |
| `apply` | `bool` | `False` |  |

Returns: `Dict[str, Dict[str, int]]`

## Function `retirement_allowed`

Global key retirement only after a full-store scan with stale == 0 and failed == 0.

`retirement_allowed(counts: Dict[str, Dict[str, int]], *, provider_filter: Sequence[str]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `counts` | `Dict[str, Dict[str, int]]` |  | Per-provider counts from reencrypt_identities |
| `provider_filter` | `Sequence[str]` |  | Non-empty means this was a filtered run (cannot authorize retirement) |

Returns: `bool` — True only if this was a full-store scan with no stale or failed rows.
