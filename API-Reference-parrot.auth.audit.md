# parrot.auth.audit

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/auth/audit.py)

DEPRECATED: Use ``parrot.security.audit_ledger`` instead.

This module is superseded by the canonical
:class:`parrot.security.audit_ledger.AuditLedger` (FEAT-264 / TASK-1675),
which provides KMS-signed entries and a unified single-ledger design.

Migration
---------
Old (deprecated)::

    from parrot.auth.audit import AuditLedger, AuditEntry
    ledger = AuditLedger()
    ledger.record(AuditEntry(timestamp=..., user_id=..., ...))

New (canonical)::

    from parrot.security.audit_ledger import AuditLedger
    ledger = AuditLedger()
    await ledger.append(user_id=..., channel=..., tool=...,
                        provider=..., credential_material=token)

This file is kept for backward-compatibility; both ``AuditLedger`` and
``AuditEntry`` will emit :class:`DeprecationWarning` on use in a future
release and will be removed in the version after that.

## Class `AuditEntry`

Single credential invocation record.

.. deprecated::
    Use :class:`parrot.security.audit_ledger.AuditLedgerEntry` instead.
    This class will be removed in a future release.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `timestamp` | `str` |  |  |
| `user_id` | `str` |  |  |
| `channel` | `str` |  |  |
| `tool` | `str` |  |  |
| `connection` | `str` |  |  |
| `key_fingerprint` | `str` |  |  |
| `action` | `str` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `timestamp` | `str` |  | ISO-8601 UTC timestamp of the invocation. |
| `user_id` | `str` |  | Canonical user identity (``aad_object_id`` or channel id). |
| `channel` | `str` |  | Integration channel (e.g. ``"msagentsdk"``). |
| `tool` | `str` |  | Tool name that requested credentials (e.g. ``"o365"``). |
| `connection` | `str` |  | OAuth connection name used (e.g. ``"graph_sso"``). |
| `key_fingerprint` | `str` |  | SHA-256 hex of the first 8 bytes of the resolved token. Never the raw token itself. |
| `action` | `str` |  | Either ``"resolve"`` (token fetched from token service) or ``"obo_exchange"`` (on-behalf-of exchange performed). |

## Class `AuditLedger`

DEPRECATED log-based audit ledger.

.. deprecated::
    Use :class:`parrot.security.audit_ledger.AuditLedger` instead.
    This class will be removed in a future release.

Records per-invocation credential usage for compliance.
Initially log-based (structured JSON lines).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `logger` | `Optional[logging.Logger]` | `None` | Logger to write audit records to. Defaults to a logger named ``parrot.auth.audit``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `logger` |  | Logger instance used for structured JSON output. |

### Method `AuditLedger.record`

Record a credential invocation entry.

.. deprecated::
    Prefer :meth:`parrot.security.audit_ledger.AuditLedger.append`.

Appends the entry to the in-memory list and emits it as a structured
JSON INFO log line prefixed with ``AUDIT``.

`record(entry: AuditEntry) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entry` | `AuditEntry` |  | The :class:`AuditEntry` to record. |

### Method `AuditLedger.flush`

Flush any buffered entries to the backing store (no-op).

`flush() -> None`

### Method `AuditLedger.entries`

Return a copy of all recorded entries (primarily for testing).

`entries() -> list[AuditEntry]`

Returns: `list[AuditEntry]` — A list of all recorded entries (converted from the internal deque).
