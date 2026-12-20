# parrot_tools.interfaces.workday

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-tools/src/parrot_tools/interfaces/workday/__init__.py)

parrot_tools.interfaces.workday — Workday operational interface package.

Intentionally lightweight: this __init__.py imports NOTHING heavy (no zeep,
httpx, redis) so that ``import parrot_tools.interfaces`` stays fast (G7).

Heavy symbols (WorkdayService, WorkdayConfig) are exposed via this package
only when explicitly imported by the caller:

    from parrot_tools.interfaces.workday.config import WorkdayConfig
    from parrot_tools.interfaces.workday.service import WorkdayService  # (TASK-103)

The lazy registration in ``parrot_tools/interfaces/__init__.py`` (TASK-106) will
make these available through ``parrot_tools.interfaces.WorkdayService`` without
eagerly loading zeep at startup.

## Submodules

- [`parrot_tools.interfaces.workday.config`](API-Reference-parrot_tools.interfaces.workday.config)
- [`parrot_tools.interfaces.workday.handlers`](API-Reference-parrot_tools.interfaces.workday.handlers)
- [`parrot_tools.interfaces.workday.models`](API-Reference-parrot_tools.interfaces.workday.models)
- [`parrot_tools.interfaces.workday.parsers`](API-Reference-parrot_tools.interfaces.workday.parsers)
- [`parrot_tools.interfaces.workday.rest`](API-Reference-parrot_tools.interfaces.workday.rest)
- [`parrot_tools.interfaces.workday.service`](API-Reference-parrot_tools.interfaces.workday.service)
- [`parrot_tools.interfaces.workday.utils`](API-Reference-parrot_tools.interfaces.workday.utils)
