# parrot.roost

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/roost/__init__.py)

Roost — local inter-agent sub-protocol over the Squawk envelope (FEAT-747).

Exports are resolved lazily (PEP 562) so ``import parrot.roost`` stays cheap and no submodule is imported
until a name is used. Every later Roost task adds its module WITHOUT editing this file: the map below
already names it.

## Submodules

- [`parrot.roost.audit`](API-Reference-parrot.roost.audit)
- [`parrot.roost.blackboard`](API-Reference-parrot.roost.blackboard)
- [`parrot.roost.carriers`](API-Reference-parrot.roost.carriers)
- [`parrot.roost.codec`](API-Reference-parrot.roost.codec)
- [`parrot.roost.directory`](API-Reference-parrot.roost.directory)
- [`parrot.roost.endpoint`](API-Reference-parrot.roost.endpoint)
- [`parrot.roost.gating`](API-Reference-parrot.roost.gating)
- [`parrot.roost.grant`](API-Reference-parrot.roost.grant)
- [`parrot.roost.hosting`](API-Reference-parrot.roost.hosting)
- [`parrot.roost.messages`](API-Reference-parrot.roost.messages)
- [`parrot.roost.peers`](API-Reference-parrot.roost.peers)
- [`parrot.roost.performatives`](API-Reference-parrot.roost.performatives)
- [`parrot.roost.protocols`](API-Reference-parrot.roost.protocols)
- [`parrot.roost.scoring`](API-Reference-parrot.roost.scoring)
- [`parrot.roost.squawk_bridge`](API-Reference-parrot.roost.squawk_bridge)
- [`parrot.roost.toolkit`](API-Reference-parrot.roost.toolkit)
