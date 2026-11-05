# parrot.auth.pending

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/auth/pending.py)

Request-scoped collector of tool needs-auth payloads (FEAT-775 M5 / FEAT-776 M1 / FEAT-777 M4).

## Function `collect_auth_requirements`

Bind a fresh list for the current context; reset the ContextVar token on exit.

`collect_auth_requirements() -> Iterator[List[AuthRequiredPayload]]`

Returns: `Iterator[List[AuthRequiredPayload]]`

## Function `record_auth_requirement`

Append ``payload`` when a collector is bound; otherwise do nothing.

`record_auth_requirement(payload: AuthRequiredPayload) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `AuthRequiredPayload` |  |  |
