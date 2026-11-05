# parrot.stores.parents

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/stores/parents/__init__.py)

Parent document searcher package for FEAT-128 — Parent-Child Retrieval.

This package provides the composable :class:`AbstractParentSearcher` interface
and the default :class:`InTableParentSearcher` implementation that fetches
parent documents from the same vector table as child chunks.

Usage::

    from parrot.stores.parents import AbstractParentSearcher, InTableParentSearcher

    # Default in-table searcher (postgres / pgvector)
    searcher = InTableParentSearcher(store=pg_store)
    parents = await searcher.fetch(['parent-id-1', 'parent-id-2'])

## Alias `AbstractParentSearcher`

Re-exported from [`parrot.stores.parents.abstract.AbstractParentSearcher`](API-Reference-parrot.stores.parents.abstract).

## Alias `InTableParentSearcher`

Re-exported from [`parrot.stores.parents.in_table.InTableParentSearcher`](API-Reference-parrot.stores.parents.in_table).
