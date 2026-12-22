# parrot.handlers.studio.storage.testing

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/handlers/studio/storage/testing/__init__.py)

In-memory Studio repositories with the same invariants and signals as Postgres (spec §2.5). Tests only.

Enforces UNIQUE(tenant, name) (tenant NULL included), the CHECKs, version bumps (child writes included) and the write
guards; absent rows give None/False/[]. Concurrency is only tested on Postgres.

## Class `InMemoryStudioRepositories`

Same method set as the five repositories; usable wherever a ``StudioRepositories`` is.
