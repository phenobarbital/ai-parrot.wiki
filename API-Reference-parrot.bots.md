# parrot.bots

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/__init__.py)

Bot and Agent implementations.

Every export is resolved lazily on first access (PEP 562), the base hierarchy
(``AbstractBot``, ``BaseBot``, ``BasicAgent``, ``Agent``) included, so
``from parrot.bots import X`` works as before while ``import parrot.bots``
imports nothing. Importing any submodule (``parrot.bots.flows.core.gates``,
say) runs this package first. An eager base hierarchy pulled the navconfig
bootstrap into import-light consumers such as the ``parrot sdd`` helpers,
which run in repositories without ``env/`` (issue:f82571ff889e).

## Alias `AbstractBot`

Re-exported from [`parrot.bots.abstract.AbstractBot`](API-Reference-parrot.bots.abstract).

## Alias `Agent`

Re-exported from [`parrot.bots.agent.Agent`](API-Reference-parrot.bots.agent).

## Alias `BaseBot`

Re-exported from [`parrot.bots.base.BaseBot`](API-Reference-parrot.bots.base).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](API-Reference-parrot.bots.agent).
