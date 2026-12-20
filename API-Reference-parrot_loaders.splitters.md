# parrot_loaders.splitters

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-loaders/src/parrot_loaders/splitters/__init__.py)

Backward-compatibility shim.

The text splitters now live in ai-parrot **core**
(:mod:`parrot.loaders.splitters`) to break the circular dependency:
``ai-parrot-loaders`` depends on ``ai-parrot``, so core must not import
from ``parrot_loaders``. This module re-exports the core implementations
so existing imports keep working:

    from parrot_loaders.splitters import TokenTextSplitter        # ok
    from parrot_loaders.splitters.base import BaseTextSplitter    # ok

## Alias `BaseTextSplitter`

Re-exported from `parrot.loaders.splitters.BaseTextSplitter`.

## Alias `MarkdownTextSplitter`

Re-exported from `parrot.loaders.splitters.MarkdownTextSplitter`.

## Alias `SemanticTextSplitter`

Re-exported from `parrot.loaders.splitters.SemanticTextSplitter`.

## Alias `TokenTextSplitter`

Re-exported from `parrot.loaders.splitters.TokenTextSplitter`.
