# parrot.knowledge.contracts.evidence

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/contracts/evidence.py)

Immutable, tenant- and version-scoped evidence storage (FEAT-539 M4).

Two responsibilities live here:

* :class:`StagingArea` — a PageIndex storage root per tenant, split into a
  ``published`` tree store and a ``staging`` one. A refresh builds the new
  tree in staging and only *promotes* it once the new card/evidence pair is
  complete, so a failure never destroys the currently published tree (this
  is deliberately **not** the bookstore's delete-before-reimport refresh).
* :class:`EvidenceArchive` — immutable copies of the *derived* node text for
  one ``(tenant, contract, version, revision, source hash)``, so a citation
  released months ago still resolves to the exact text it quoted. Original
  binaries are never copied: only the indexed markdown and its physical-page
  metadata.

Every path segment is validated; a tenant can never read another tenant's
evidence even when both reuse the same contract slug and node ids.

## Class `EvidenceArchive`

Immutable archive of derived node text per contract version.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `str \| Path` |  | Root directory of the evidence archive. |
| `tenant_id` | `str` |  | Tenant this archive is bound to; never an argument on the read/write methods, so cross-tenant reads are impossible. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tenant_id` | `str` | The tenant this archive is bound to. |

### Method `EvidenceArchive.reference`

Build a tenant-bound reference for this archive.

`reference(contract_id: str, *, version_n: int = 1, revision: int = 1, source_sha256: str = '') -> EvidenceRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |
| `version_n` | `int` | `1` |  |
| `revision` | `int` | `1` |  |
| `source_sha256` | `str` | `''` |  |

Returns: `EvidenceRef`

### Method `EvidenceArchive.archive`

Archive one version's derived node text immutably.

`archive(ref: EvidenceRef, bodies: Mapping[str, str], *, pages: Optional[Mapping[str, int]] = None, overwrite: bool = False) -> EvidenceRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `EvidenceRef` |  | The version this evidence belongs to. |
| `bodies` | `Mapping[str, str]` |  | ``node_id -> markdown`` for every indexed node. |
| `pages` | `Optional[Mapping[str, int]]` | `None` | Physical page per node, when the source was a PDF. |
| `overwrite` | `bool` | `False` | Allow rewriting an existing archive (refresh retry). |

Returns: `EvidenceRef` — The reference that was written.

Raises:

- `EvidenceError` — On an invalid node id, a cross-tenant reference,
or an existing archive when ``overwrite`` is False.

### Method `EvidenceArchive.archive_from_loader`

Archive node text read through a content-store loader.

The synchronous reads are offloaded; only derived index text is
copied — never the original document.

`archive_from_loader(ref: EvidenceRef, loader: Callable[[str], Optional[str]], node_ids: Iterable[str], *, pages: Optional[Mapping[str, int]] = None, overwrite: bool = False) -> EvidenceRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `EvidenceRef` |  |  |
| `loader` | `Callable[[str], Optional[str]]` |  |  |
| `node_ids` | `Iterable[str]` |  |  |
| `pages` | `Optional[Mapping[str, int]]` | `None` |  |
| `overwrite` | `bool` | `False` |  |

Returns: `EvidenceRef`

### Method `EvidenceArchive.manifest`

Return one archived version's manifest, or ``None``.

`manifest(ref: EvidenceRef) -> Optional[dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `EvidenceRef` |  |  |

Returns: `Optional[dict[str, Any]]`

### Method `EvidenceArchive.load_body`

Read one archived node body.

`load_body(ref: EvidenceRef, node_id: str) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `EvidenceRef` |  |  |
| `node_id` | `str` |  |  |

Returns: `Optional[str]`

Raises:

- `EvidenceError` — On a traversal attempt or a cross-tenant read.

### Method `EvidenceArchive.versions`

List archived references for one contract, oldest first.

`versions(contract_id: str) -> list[EvidenceRef]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `list[EvidenceRef]`

### Method `EvidenceArchive.resolve`

Resolve one citation against a specific archived version.

A citation resolves only when the version's archive exists, the
cited node exists in it, the quote is nonempty and appears verbatim
in that archived body, and the recorded page matches.

`resolve(citation: Citation, ref: EvidenceRef) -> EvidenceLookup`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `citation` | `Citation` |  | The citation to check. |
| `ref` | `EvidenceRef` |  | The archived version it claims to come from. |

Returns: `EvidenceLookup` — class:`EvidenceLookup` with an explicit failure reason.

### Method `EvidenceArchive.map_evidence`

Rebind quotes to the node that now contains them.

Only **nonempty exact** quotes can be rebound: an empty quote never
proves that evidence is unchanged, so it maps to ``None`` and its
field stays stale pending review. When the same quote appears in
several nodes the lowest node id wins, deterministically.

`map_evidence(quotes: Mapping[str, str], new_bodies: Mapping[str, str]) -> dict[str, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `quotes` | `Mapping[str, str]` |  | ``field path -> previously verified quote``. |
| `new_bodies` | `Mapping[str, str]` |  | ``node_id -> markdown`` of the refreshed tree. |

Returns: `dict[str, Optional[str]]` — ``field path -> node id`` (or ``None`` when unmapped).

## Class `EvidenceError`

Evidence could not be archived, promoted or resolved.

## Class `EvidenceLookup`

The result of resolving a citation against archived evidence.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `found` | `bool` | `False` |  |
| `body` | `Optional[str]` | `None` |  |
| `page` | `Optional[int]` | `None` |  |
| `reason` | `str` | `''` |  |

## Class `EvidenceRef`

A stable pointer to one archived evidence set.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tenant_id` | `str` |  |  |
| `contract_id` | `str` |  |  |
| `version_n` | `int` | `1` |  |
| `revision` | `int` | `1` |  |
| `source_sha256` | `str` | `''` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `directory` | `str` | The archive directory name for this reference. |

### Method `EvidenceRef.as_string`

Serialise to the compact reference stored on a version row.

`as_string() -> str`

Returns: `str`

### Method `EvidenceRef.parse`

Parse a reference produced by :meth:`as_string`.

`parse(value: str) -> 'EvidenceRef'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  |  |

Returns: `'EvidenceRef'`

Raises:

- `EvidenceError` — When the reference is malformed.

## Class `StagingArea`

Per-tenant PageIndex storage split into published and staging roots.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `str \| Path` |  | Root directory holding every tenant's contract storage. |
| `tenant_id` | `str` |  | Tenant this area is bound to. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `tenant_id` | `str` | The tenant this area is bound to. |
| `published_root` | `Path` | Storage root of the currently published trees. |
| `staging_root` | `Path` | Storage root where a refresh builds its replacement tree. |

### Method `StagingArea.published_tree`

Path of one published tree's JSON index.

`published_tree(contract_id: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `Path`

### Method `StagingArea.staged_tree`

Path of one staged tree's JSON index.

`staged_tree(contract_id: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `Path`

### Method `StagingArea.has_published`

Whether a published tree exists for ``contract_id``.

`has_published(contract_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `bool`

### Method `StagingArea.begin`

Prepare a clean staging directory for ``contract_id``.

Only *staging* data is discarded — the published tree and its
content directory are untouched.

`begin(contract_id: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Returns: `Path` — The staging storage root to hand to a PageIndex toolkit.

### Method `StagingArea.promote`

Atomically replace the published tree with the staged one.

`promote(contract_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

Raises:

- `EvidenceError` — When nothing was staged for ``contract_id``.

### Method `StagingArea.discard`

Drop staged data only; published evidence is never touched.

`discard(contract_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `contract_id` | `str` |  |  |

## Function `normalize_quote`

Collapse whitespace so a re-wrapped quote still matches its source.

`normalize_quote(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`

## Function `validate_path_segment`

Validate one on-disk path segment.

`validate_path_segment(value: str, *, what: str = 'segment') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `str` |  | Tenant id, contract id or node id. |
| `what` | `str` | `'segment'` | Label used in the error message. |

Returns: `str` — The validated segment.

Raises:

- `EvidenceError` — On empty values, separators or traversal attempts
(``..``, ``/``, absolute paths, NUL bytes).
