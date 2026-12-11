# parrot.semantic.accounting.runtime

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-semantic/src/parrot/semantic/accounting/runtime/__init__.py)

Accounting runtime targets (FEAT-713 M6): in-memory frames on DuckDB, or a database through the Executor.

Every public name resolves lazily, so importing this package loads neither DuckDB nor the governed stack.

## Submodules

- [`parrot.semantic.accounting.runtime.database`](API-Reference-parrot.semantic.accounting.runtime.database)
- [`parrot.semantic.accounting.runtime.duckdb`](API-Reference-parrot.semantic.accounting.runtime.duckdb)
