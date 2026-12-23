# parrot.knowledge.okf.utils

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/okf/utils.py)

Shared filesystem utilities for the OKF package.

Functions here are domain-agnostic helpers used by both PageIndex and
GraphIndex projection layers.  They live in ``okf`` (the neutral shared
package) rather than in either index's sub-package to avoid cross-domain
import dependencies.

## Function `flatten_concept_id_for_filename`

Convert a slash-containing concept_id to a flat filename stem.

Slashes in ``concept_id`` are replaced with ``--`` (double-dash) for
filesystem compatibility.  ``NodeContentStore._NODE_ID_RE`` only allows
``[A-Za-z0-9_-]{1,64}``; slashes are not in that set.

If the resulting string exceeds ``_MAX_FLAT_ID_LENGTH`` characters, a
deterministic SHA-1 hash suffix is appended to preserve uniqueness.

`flatten_concept_id_for_filename(concept_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_id` | `str` |  | OKF concept_id (may contain ``/`` path separators). |

Returns: `str` — Flat filename stem safe for both the local filesystem and ``NodeContentStore.save()``.
