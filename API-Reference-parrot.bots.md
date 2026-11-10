# parrot.bots

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/bots/__init__.py)

Bot and Agent implementations.

Only the base hierarchy is imported eagerly — ``AbstractBot``, ``BaseBot``,
``BasicAgent`` and ``Agent`` — so ``import parrot.bots`` stays cheap and never
drags optional satellites (ai-parrot-server, ai-parrot-tools, google-genai…)
into the process. Every concrete bot class is still reachable as
``from parrot.bots import X`` but is resolved lazily on first access.

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `Agent`

Re-exported from [`parrot.bots.agent.Agent`](API-Reference-parrot.bots.agent).

## Alias `BaseBot`

Re-exported from [`parrot.bots.base.BaseBot`](API-Reference-parrot.bots.base).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).
