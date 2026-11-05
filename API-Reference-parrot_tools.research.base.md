# parrot_tools.research.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-tools/src/parrot_tools/research/base.py)

BaseResearchToolkit — cooperative mixin shared by every research toolkit
(FEAT-426).

Provides aiohttp session lifecycle management (FEAT-391 ``auto_open``
protocol), ``ToolCache`` integration, and citation/failure construction
helpers used by ``OpenDataToolkit`` and ``AcademicResearchToolkit``.

MUST be listed BEFORE ``AbstractToolkit`` in a subclass's bases, e.g.::

    class OpenDataToolkit(BaseResearchToolkit, AbstractToolkit):
        ...

so that ``super().__init__(**kwargs)`` / ``await super()._close()`` reach
``AbstractToolkit`` and initialise ``_opened``, ``_open_lock``, ``logger``,
and ``_tool_cache``.

## Class `BaseResearchToolkit`

Cooperative mixin. MUST be listed BEFORE AbstractToolkit in bases.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cache_ttl` | `int` | `3600` | Default TTL (seconds) for ``ToolCache`` entries. |
| `**kwargs` |  | `{}` | Forwarded to ``AbstractToolkit.__init__`` — MUST be forwarded via ``super().__init__(**kwargs)`` or ``_opened``, ``_open_lock``, ``logger``, and ``_tool_cache`` are never initialised. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `auto_open` | `bool` |  |

## Alias `Citation`

Re-exported from [`parrot_tools.research.models.Citation`](API-Reference-parrot_tools.research.models).

## Alias `ResearchResult`

Re-exported from [`parrot_tools.research.models.ResearchResult`](API-Reference-parrot_tools.research.models).

## Alias `ToolCache`

Re-exported from [`parrot_tools.cache.ToolCache`](API-Reference-parrot_tools.cache).
