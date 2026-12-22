# parrot.services.comm_center

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/services/comm_center/__init__.py)

CommCenterService — transport-agnostic bulk notification sending core.

Ships the request/response ``datamodel`` models and the recipient
ingestion, rendering/validation, and fan-out logic consumed by
``parrot.handlers.comm_center.CommCenterHandler`` (spec §2 G12: the
sending core must be reusable without aiohttp, e.g. by a future toolkit).

## Submodules

- [`parrot.services.comm_center.dispatch`](API-Reference-parrot.services.comm_center.dispatch)
- [`parrot.services.comm_center.ingest`](API-Reference-parrot.services.comm_center.ingest)
- [`parrot.services.comm_center.models`](API-Reference-parrot.services.comm_center.models)
- [`parrot.services.comm_center.render`](API-Reference-parrot.services.comm_center.render)
