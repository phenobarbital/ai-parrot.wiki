# parrot.knowledge.wiki.roblox.generations

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/roblox/generations.py)

Atomic active-generation metadata and writer coordination (FEAT-532 TASK-2902).

The Roblox API plane lives at ``parrot_home()/roblox/`` (never inside the
repository):

```
parrot_home()/roblox/
    active.json              <- ActivePointer (generation_id + manifest)
    current -> generations/<generation_id>/   (atomically re-pointed symlink)
    .publish.lock             <- exclusive-lock file, never opened for content
    generations/
        <generation_id>/
            wiki.db           <- one immutable SQLite generation
```

``current`` is the **stable path** a namespace registration
(``wikitoolkit ns add roblox --store <current>``) should point ``store``
at — never a per-generation directory, so a namespace declaration never
needs updating across refreshes. Publication atomically re-points
``current`` (an ``os.symlink`` into a fresh temp name, then
``os.replace`` — never mutates an existing symlink in place) and
``active.json`` together, under a real OS-level exclusive lock
(POSIX ``fcntl.flock``) so two concurrent publishers can never interleave
a read-compare-write into a lost update (spec: "atomic replace alone
does not prevent lost updates").

## Attribute `ACTIVE_POINTER_FILENAME`

## Class `ActivePointer`

The currently-published generation's identity + manifest.

A plain value object (not a Pydantic model): it round-trips an
already-serialized manifest dict verbatim without importing
``roblox/models.py``'s ``RobloxApiManifest`` here — this module
stays a leaf dependency for ``ingest.py`` to build on, not the other
way around.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `generation_id` | `str` |  |  |
| `manifest` | `dict[str, Any]` |  |  |

### Method `ActivePointer.to_json`

`to_json() -> dict[str, Any]`

Returns: `dict[str, Any]`

### Method `ActivePointer.from_json`

`from_json(data: dict[str, Any]) -> ActivePointer`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict[str, Any]` |  |  |

Returns: `ActivePointer`

## Attribute `CURRENT_LINK_NAME`

## Attribute `GENERATIONS_DIRNAME`

## Attribute `GENERATIONS_SUBDIR`

## Attribute `LOCK_FILENAME`

## Function `current_store_dir`

The stable path a namespace registration should point ``--store`` at.

`current_store_dir() -> Path`

Returns: `Path`

## Function `generation_dir_for`

The (possibly not-yet-built) directory for one generation id.

`generation_dir_for(generation_id: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `generation_id` | `str` |  |  |

Returns: `Path`

## Function `generation_is_valid`

Whether ``generation_id``'s directory contains an openable ``wiki.db``.

A cheap existence + non-empty-file check — the real "does it open and
answer queries" validation happens once, right after building a new
generation (:func:`~parrot.knowledge.wiki.roblox.ingest.ingest_roblox_api`),
not on every read of an already-published pointer.

`generation_is_valid(generation_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `generation_id` | `str` |  |  |

Returns: `bool`

## Function `generations_dir`

Directory holding every immutable generation, past and present.

`generations_dir() -> Path`

Returns: `Path`

## Alias `parrot_home`

Re-exported from [`parrot.knowledge.wiki.project.parrot_home`](API-Reference-parrot.knowledge.wiki.project).

## Function `publish_generation_cas`

Atomically promote ``new_pointer``, iff nobody else got there first.

Compares the *currently active* generation id against
``expected_current_id`` (the id this caller observed before doing its
— possibly slow — acquisition/render/build work) and only then writes
``active.json`` + re-points ``current``. The whole check-and-write
happens inside :func:`publish_lock`, so no concurrent publisher can
observe a stale "no conflict" result (the lock, not the compare
alone, is what prevents the lost update — the compare is a second,
belt-and-suspenders guard against a caller that forgot to hold it).

`publish_generation_cas(expected_current_id: str | None, new_pointer: ActivePointer) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expected_current_id` | `str \| None` |  | The generation id this caller last observed as active (``None`` if none was ever published). |
| `new_pointer` | `ActivePointer` |  | The freshly built, already-validated generation to promote. |

Returns: `bool` — ``True`` if promoted. ``False`` if a concurrent publisher already changed the active generation since ``expected_current_id`` was observed — the caller's own newly-built generation directory is left on disk (never deleted here; not garbage collection's job) and the caller should treat the now-current generation as authoritative rather than retry-clobber it.

## Function `publish_lock`

Exclusive OS-level lock (POSIX ``fcntl.flock``) around one CAS publish.

Held only around the metadata read-compare-write in
:func:`publish_generation_cas` — never around the (potentially slow)
SQLite generation build itself, so a slow renderer never blocks other
readers/writers from checking the current pointer.

`publish_lock()`

## Function `read_active_pointer`

Read the active-generation pointer, or ``None``.

Never raises: a missing, unreadable, or malformed pointer file is
treated identically to "no generation published yet" — the caller
(``ingest.py``) is responsible for turning that into an actionable
"run --refresh" message rather than a stack trace.

`read_active_pointer() -> ActivePointer | None`

Returns: `ActivePointer | None`

## Function `roblox_root`

Root of the Roblox API plane, under ``PARROT_HOME`` — never the repo.

`roblox_root() -> Path`

Returns: `Path`
