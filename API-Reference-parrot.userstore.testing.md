# parrot.userstore.testing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/userstore/testing.py)

Test support for FEAT-878 Redis-backed tests.

## Attribute `TEST_REDIS_URL`

## Function `redis_test_settings`

Point the user store at db 15 and delete only this test's unique prefix.

`redis_test_settings(monkeypatch: Any) -> AsyncIterator[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `monkeypatch` | `Any` |  |  |

Returns: `AsyncIterator[str]`
