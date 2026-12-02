# parrot.clients.google.reel

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-client-google/src/parrot/clients/google/reel/__init__.py)

Video-reel reliability package (FEAT-564).

Deliberately has no eager exports: sub-modules (``errors``, ``profiles``,
``clip``, ``veo``, ``omni``, ``timeline``, ``music``) are populated by
dependent tasks and should be imported explicitly by their consumers,
e.g. ``from parrot.clients.google.reel.errors import ReelErrorCode``.

## Submodules

- [`parrot.clients.google.reel.assembly`](API-Reference-parrot.clients.google.reel.assembly)
- [`parrot.clients.google.reel.clip`](API-Reference-parrot.clients.google.reel.clip)
- [`parrot.clients.google.reel.download`](API-Reference-parrot.clients.google.reel.download)
- [`parrot.clients.google.reel.errors`](API-Reference-parrot.clients.google.reel.errors)
- [`parrot.clients.google.reel.music`](API-Reference-parrot.clients.google.reel.music)
- [`parrot.clients.google.reel.omni`](API-Reference-parrot.clients.google.reel.omni)
- [`parrot.clients.google.reel.profiles`](API-Reference-parrot.clients.google.reel.profiles)
- [`parrot.clients.google.reel.timeline`](API-Reference-parrot.clients.google.reel.timeline)
- [`parrot.clients.google.reel.veo`](API-Reference-parrot.clients.google.reel.veo)
