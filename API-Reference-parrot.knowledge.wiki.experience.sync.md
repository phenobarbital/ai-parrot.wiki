# parrot.knowledge.wiki.experience.sync

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/experience/sync.py)

Synchronize and export the experience-memory event plane.

## Attribute `ATTESTATION_KINDS`

## Attribute `DEFINITION_KINDS`

## Attribute `EXPERIENCE_STORE`

## Alias `ExperienceEvent`

Re-exported from [`parrot.knowledge.wiki.experience.models.ExperienceEvent`](API-Reference-parrot.knowledge.wiki.experience.models).

## Alias `Lesson`

Re-exported from [`parrot.knowledge.wiki.experience.models.Lesson`](API-Reference-parrot.knowledge.wiki.experience.models).

## Attribute `SHARED_DIR`

## Alias `append_event`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.append_event`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Function `export_shared`

Export new definitions and derived lifecycle attestations immutably.

One export never exceeds the bounded readers' cap. When more is pending,
it holds the first events by identity and the next export continues.

`export_shared(repo_plane: Path, checkout: Path) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_plane` | `Path` |  | Repository experience plane containing the local event log. |
| `checkout` | `Path` |  | Checkout that receives a new content-addressed shared file. |

Returns: `Path | None` — Path to a newly created export, or ``None`` when nothing new can be exported safely.

## Alias `find_shared_root`

Re-exported from [`parrot.knowledge.wiki.project.find_shared_root`](API-Reference-parrot.knowledge.wiki.project).

## Function `global_plane_dir`

Return the user-global experience plane directory.

`global_plane_dir() -> Path`

Returns: `Path`

## Alias `is_current_file`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.is_current_file`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Alias `load_effective_config`

Re-exported from [`parrot.knowledge.wiki.project.load_effective_config`](API-Reference-parrot.knowledge.wiki.project).

## Alias `lock_exclusive`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.lock_exclusive`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Attribute `logger`

## Alias `parrot_home`

Re-exported from [`parrot.launcher.parrot_home`](API-Reference-parrot.launcher).

## Alias `reduce_events`

Re-exported from [`parrot.knowledge.wiki.experience.reducer.reduce_events`](API-Reference-parrot.knowledge.wiki.experience.reducer).

## Function `register_namespace`

Register the primary experience store, repository-relative, without clobbering config.

The entry is ``{"store": ".parrot/experience"}``: ``.parrot/wiki.json`` may be committed, so it must
not carry a path of this machine. A linked worktree still reaches the primary store, because
:func:`parrot.knowledge.wiki.project.resolve_entry_base` falls back to the primary checkout. An
absolute entry written by an older installer is rewritten in place.

`register_namespace(root: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Primary checkout or any linked worktree path. |

Returns: `bool` — ``True`` only when the ``experience`` namespace was written or rewritten.

## Function `rotate_repo_log`

Bring every repository event source back within the bounded readers' cap.

An over-cap active log is first sealed under a unique ``events-*.jsonl``
name while holding the append lock, so recorders move on to a fresh
active log. Every over-cap sealed segment, including one sealed earlier
without being split, is then split at line boundaries into cap-bounded
parts. The over-cap original is removed only after all of its parts are
durable; until then it stays in the source set and the bounded readers
fail closed, so no reader ever observes a partial history.

`rotate_repo_log(repo_plane: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_plane` | `Path` |  | Repository experience plane. |

Returns: `bool` — ``True`` when every repository source is within the cap, otherwise ``False``.

## Alias `safe_open`

Re-exported from [`parrot.knowledge.wiki.experience.fastpath.safe_open`](API-Reference-parrot.knowledge.wiki.experience.fastpath).

## Function `shared_event_ids`

Return validated event IDs from immutable shared definition files.

`shared_event_ids(checkout: Path) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `checkout` | `Path` |  | Checkout whose tracked ``sdd/experience/lessons`` directory should be inspected. |

Returns: `set[str]` — Validated event identities, or an empty set when the bounded snapshot cannot be read safely.

## Function `sync_global`

Copy shared-attested, globally routed repository events into the user-global log.

Only events backed by a shared attestation cross into ``$PARROT_HOME`` and
therefore into other repositories: an event travels when it is tier
``global`` (resolved through its lesson definition) **and** its
``event_id`` appears in the primary checkout's reviewed
``sdd/experience/lessons`` files (:func:`shared_event_ids`). In practice
that is an attested lesson's definition (``lesson.recorded``) and its
reviewed lifecycle attestations (``lesson.confirmed`` / ``quarantined`` /
``retired`` / ``graduated``). Evidence events (``lesson.validated`` /
``refuted`` / ``injected``) are never exported to the shared directory and
so never cross: the sandbox-writable repository log can forge them, and
letting them travel would let a worker confirm or kill a lesson in every
other repository. For an attested lesson the shared attestation is what
carries its confirmed / quarantined / retired state globally; forged
evidence stays in its own repository plane. Unattested events keep working
locally. When no shared root can be resolved nothing crosses (fail closed).

Evidence events do not carry their tier. Their tier is resolved from the
matching lesson definition, including its solution revision when present.

`sync_global(repo_plane: Path) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `repo_plane` | `Path` |  | Repository experience plane containing ``events.jsonl``. |

Returns: `int` — Number of previously absent events durably appended to the global log.

## Alias `validate_event`

Re-exported from [`parrot.knowledge.wiki.experience.models.validate_event`](API-Reference-parrot.knowledge.wiki.experience.models).
