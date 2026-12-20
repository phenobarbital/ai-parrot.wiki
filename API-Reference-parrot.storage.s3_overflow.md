# parrot.storage.s3_overflow

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/storage/s3_overflow.py)

S3 Overflow Manager — backward-compatible subclass of OverflowStore.

This module preserves the original ``S3OverflowManager`` public name for
callers that imported it directly in FEAT-103. New code should use
``OverflowStore`` from ``parrot.storage.overflow`` and pass any
``FileManagerInterface`` implementation.

FEAT-116: dynamodb-fallback-redis — Module 2 (OverflowStore generalization).

## Alias `OverflowStore`

Re-exported from [`parrot.storage.overflow.OverflowStore`](API-Reference-parrot.storage.overflow).

## Alias `S3FileManager`

Re-exported from [`parrot.interfaces.file.s3.S3FileManager`](API-Reference-parrot.interfaces.file.s3).

## Class `S3OverflowManager`

Back-compat subclass: OverflowStore bound to S3FileManager.

Preserves the original constructor signature so existing callers do not
need to change. The class now delegates all behaviour to ``OverflowStore``
which accepts any ``FileManagerInterface``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `s3_file_manager` | `S3FileManager` |  | Pre-configured ``S3FileManager`` pointing at the artifact bucket. |
