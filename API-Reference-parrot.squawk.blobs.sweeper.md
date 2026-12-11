# parrot.squawk.blobs.sweeper

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-squawk/src/parrot/squawk/blobs/sweeper.py)

Periodic TTL garbage collection for any Squawk blob store.

## Class `BlobSweeper`

Run a blob store's TTL sweep periodically in a background task.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `SquawkBlobStore` |  | Blob store whose expired objects are removed. |
| `interval_s` | `int` | `300` | Delay between sweep attempts in seconds. |

### Method `BlobSweeper.start`

Start the loop unless it is already running.

`start() -> None`

### Method `BlobSweeper.stop`

Cancel and await the running loop, if any.

`stop() -> None`

## Alias `SquawkBlobStore`

Re-exported from [`parrot.squawk.blobs.store.SquawkBlobStore`](API-Reference-parrot.squawk.blobs.store).
