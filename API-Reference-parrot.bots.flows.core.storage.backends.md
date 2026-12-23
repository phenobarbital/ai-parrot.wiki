# parrot.bots.flows.core.storage.backends

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/flows/core/storage/backends/__init__.py)

Pluggable result-storage backends for AgentCrew and AgentsFlow (FEAT-147).

Public API
----------
* ``ResultStorage``           — abstract base class (ABC).
* ``DocumentDbResultStorage`` — default backend (wraps DocumentDb).
* ``RedisResultStorage``      — Redis backend (one key per execution + TTL).
* ``PostgresResultStorage``   — Postgres backend (jsonb row per execution).
* ``get_result_storage``      — factory: resolves a name/instance/env-var.

## Alias `DocumentDbResultStorage`

Re-exported from [`parrot.bots.flows.core.storage.backends.documentdb.DocumentDbResultStorage`](API-Reference-parrot.bots.flows.core.storage.backends.documentdb).

## Alias `PostgresResultStorage`

Re-exported from [`parrot.bots.flows.core.storage.backends.postgres.PostgresResultStorage`](API-Reference-parrot.bots.flows.core.storage.backends.postgres).

## Alias `RedisResultStorage`

Re-exported from [`parrot.bots.flows.core.storage.backends.redis.RedisResultStorage`](API-Reference-parrot.bots.flows.core.storage.backends.redis).

## Alias `ResultStorage`

Re-exported from [`parrot.bots.flows.core.storage.backends.base.ResultStorage`](API-Reference-parrot.bots.flows.core.storage.backends.base).

## Alias `get_result_storage`

Re-exported from [`parrot.bots.flows.core.storage.backends.factory.get_result_storage`](API-Reference-parrot.bots.flows.core.storage.backends.factory).
