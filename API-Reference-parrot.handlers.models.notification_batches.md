# parrot.handlers.models.notification_batches

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/handlers/models/notification_batches.py)

Database model for CommCenter batch/recipient tracking.

``navigator.notification_batch_recipients`` is a FLAT tracking table — one
row per recipient, with ``batch_id`` repeated across every row in a batch.
There is **no separate batches table**: totals are computed by aggregation
(see ``CommCenterService`` fan-out/aggregation logic, spec §3 Module 6).

The ``status`` column encodes the duplicate-delivery containment state
machine (spec §2): ``pending`` -> ``publishing`` (written immediately
before the ``xadd`` call) -> ``queued`` (terminal) or ``publish_failed``
(retryable), with ``skipped`` (terminal) for rows that fail validation.

## Class `NotificationBatchRecipient`

One tracked recipient row within a CommCenter send batch.

``batch_id`` is repeated across every row belonging to the same batch;
batch-level totals are obtained by aggregating over this flat table
rather than joining against a separate header row.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `uuid.UUID` |  |
| `batch_id` | `uuid.UUID` |  |
| `row_number` | `Optional[int]` |  |
| `provider` | `str` |  |
| `recipient_name` | `Optional[str]` |  |
| `recipient_address` | `Optional[str]` |  |
| `status` | `str` |  |
| `reason` | `Optional[str]` |  |
| `message_id` | `Optional[str]` |  |
| `published_at` | `Optional[datetime]` |  |
| `attempts` | `int` |  |
| `template_ref` | `Optional[str]` |  |
| `subject` | `Optional[str]` |  |
| `created_at` | `datetime` |  |
| `created_by` | `Optional[int]` |  |
| `updated_at` | `datetime` |  |

### Class `NotificationBatchRecipient.Meta`

Meta NotificationBatchRecipient.

## Alias `PARROT_SCHEMA`

Re-exported from [`parrot.conf.PARROT_SCHEMA`](API-Reference-parrot.conf).
