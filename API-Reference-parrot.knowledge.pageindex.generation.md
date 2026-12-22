# parrot.knowledge.pageindex.generation

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/generation.py)

Generation publication primitives for PageIndex trees (FEAT-831).

## Class `BodyRef`

Address of an immutable body blob: ``<flat_concept_id>.<sha16>``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `flat_concept_id` | `str` |  |  |
| `sha16` | `str` |  |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `key` | `str` | Return the serialized body reference. |

### Method `BodyRef.parse`

Parse ``value`` and validate both components of its key.

`parse(value: str) -> 'BodyRef'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  |  |

Returns: `'BodyRef'`

## Alias `DocumentRevision`

Re-exported from [`parrot.knowledge.pageindex.segments.DocumentRevision`](API-Reference-parrot.knowledge.pageindex.segments).

## Class `GenerationInfo`

Stored under ``tree["generation"]`` for published trees.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `int` |  |  |
| `published_at` | `str` |  |  |
| `parent` | `Optional[int]` | `None` |  |

## Alias `JSONTreeStore`

Re-exported from [`parrot.knowledge.pageindex.store.JSONTreeStore`](API-Reference-parrot.knowledge.pageindex.store).

## Alias `NodeContentStore`

Re-exported from [`parrot.knowledge.pageindex.content_store.NodeContentStore`](API-Reference-parrot.knowledge.pageindex.content_store).

## Alias `OffsetManifest`

Re-exported from [`parrot.knowledge.pageindex.partial.OffsetManifest`](API-Reference-parrot.knowledge.pageindex.partial).

## Class `PublishReport`

Returned by publication operations.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `generation` | `int` |  |  |
| `bodies_written` | `int` | `0` |  |
| `bodies_swept` | `int` | `0` |  |
| `okf_projected` | `bool` | `False` |  |

## Alias `SegmentStore`

Re-exported from [`parrot.knowledge.pageindex.segment_store.SegmentStore`](API-Reference-parrot.knowledge.pageindex.segment_store).

## Class `StaleGenerationError`

The candidate's base generation is no longer the live one.

## Alias `TreeLockTimeout`

Re-exported from [`parrot.knowledge.pageindex.locks.TreeLockTimeout`](API-Reference-parrot.knowledge.pageindex.locks).

## Class `WriteTransaction`

Copy-on-write unit of work for one tree; created only by ``PageIndexToolkit``.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree_name` | `str` |  |  |
| `base_tree` | `dict[str, Any]` |  |  |
| `base_signature` | `tuple[int, int] \| None` |  |  |
| `store` | `JSONTreeStore` |  |  |
| `content_store` | `NodeContentStore` |  |  |
| `storage_dir` | `Path` |  |  |
| `lock_timeout_s` | `float` |  |  |
| `grace_s` | `int` |  |  |
| `projector` | `Callable[[dict[str, Any], str], bool]` |  |  |
| `segment_store` | `Optional[SegmentStore]` | `None` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tree` | `dict[str, Any]` |  |
| `base_generation` | `Optional[GenerationInfo]` |  |
| `published_signature` | `tuple[int, int] \| None` |  |

### Method `WriteTransaction.set_body`

Stage ``markdown`` for ``node`` and set its immutable body reference.

`set_body(node: dict[str, Any], markdown: str) -> BodyRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict[str, Any]` |  |  |
| `markdown` | `str` |  |  |

Returns: `BodyRef`

### Method `WriteTransaction.set_revision`

Stage ``rev`` under ``(doc_id, revision)``; idempotent.

`set_revision(rev: DocumentRevision) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `rev` | `DocumentRevision` |  |  |

### Method `WriteTransaction.set_partial`

Stage a manifest and matching root references for atomic snapshot publication.

The manifest (and any embedding matrix it names) must be prepared by the caller beforehand: staging
and publication never call an embedding provider. Every root of the same document receives
``partial_ref={revision, manifest_id}``; nothing is mutated unless the manifest validates.

`set_partial(manifest: OffsetManifest) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `manifest` | `OffsetManifest` |  |  |

Raises:

- `ValueError` — When the manifest is invalid, its revision is unknown, or the tree has no matching root.

### Method `WriteTransaction.live_revisions`

Every ``(doc_id, revision)`` named by a node of ``self.tree``.

`live_revisions() -> set[tuple[str, str]]`

Returns: `set[tuple[str, str]]`

### Method `WriteTransaction.drop_body`

Remove ``body_ref`` from ``node``; the blob is left for the sweep.

`drop_body(node: dict[str, Any]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `dict[str, Any]` |  |  |

### Method `WriteTransaction.live_body_keys`

Return every ``body_ref`` in ``self.tree``.

`live_body_keys() -> set[str]`

Returns: `set[str]`

### Method `WriteTransaction.publish`

Publish the candidate under the tree lock.

`publish() -> PublishReport`

Returns: `PublishReport`

### Method `WriteTransaction.publish_locked`

Publish when the caller already holds ``tree_lock`` for this tree.

Use this when an existence check or cleanup must be atomic with the
publication itself (``create_tree``); the lock is not re-entrant.

`publish_locked() -> PublishReport`

Returns: `PublishReport`

## Function `body_sha16`

Return the first 16 hex characters of the markdown's SHA-256 digest.

`body_sha16(markdown: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `markdown` | `str` |  |  |

Returns: `str`

## Alias `derive_concept_id`

Re-exported from [`parrot.knowledge.pageindex.okf.concept_id.derive_concept_id`](API-Reference-parrot.knowledge.pageindex.okf.concept_id).

## Function `ensure_concept_ids`

Assign missing concept ids depth-first and return the number assigned.

Existing ids are preserved, and each child derives its id from its
parent's concept id.

`ensure_concept_ids(tree: dict[str, Any]) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  |  |

Returns: `int`

## Function `flatten_concept_id`

Flatten ``concept_id`` exactly like OKF sidecar filenames.

`flatten_concept_id(concept_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  |  |

Returns: `str`

## Alias `flatten_concept_id_for_filename`

Re-exported from [`parrot.knowledge.okf.utils.flatten_concept_id_for_filename`](API-Reference-parrot.knowledge.okf.utils).

## Function `generation_of`

Return generation metadata, or ``None`` for a legacy tree.

`generation_of(tree: dict[str, Any]) -> Optional[GenerationInfo]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `dict[str, Any]` |  |  |

Returns: `Optional[GenerationInfo]`

## Function `next_generation`

Return the next UTC generation after ``base`` or a new tree.

`next_generation(base: Optional[GenerationInfo]) -> GenerationInfo`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base` | `Optional[GenerationInfo]` |  |  |

Returns: `GenerationInfo`

## Alias `structure_to_list`

Re-exported from [`parrot.knowledge.pageindex.utils.structure_to_list`](API-Reference-parrot.knowledge.pageindex.utils).

## Alias `tree_lock`

Re-exported from [`parrot.knowledge.pageindex.locks.tree_lock`](API-Reference-parrot.knowledge.pageindex.locks).
