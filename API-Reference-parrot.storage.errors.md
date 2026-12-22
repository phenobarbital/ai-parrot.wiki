# parrot.storage.errors

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/storage/errors.py)

Typed storage errors (FEAT-886).

Retry classification (used by ``ChatStorage.handle_turn_completed``):
retryable — :class:`StorageUnavailableError`, :class:`StorageWriteError`;
terminal — :class:`ConversationDeletedError`, :class:`InvalidTurnPayloadError`;
state — :class:`IndexNotReadyError` (the chronological index is not backfilled yet).

## Class `ConversationDeletedError`

The session (or turn) identity is tombstoned — terminal.

## Class `IndexNotReadyError`

The chronological index of the session is not backfilled (`pending` / `invalid`).

## Class `InvalidTurnPayloadError`

A permanent payload defect (missing identity or unparseable timestamp) — terminal.

## Alias `ParrotError`

Re-exported from [`parrot.exceptions.ParrotError`](API-Reference-parrot.exceptions).

## Class `StorageError`

Base class for every failure raised by the conversation storage layer.

## Class `StorageUnavailableError`

The backend is disconnected or the transport failed — retryable.

## Class `StorageWriteError`

The durable write failed — retryable.
