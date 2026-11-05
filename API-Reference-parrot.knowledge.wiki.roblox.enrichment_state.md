# parrot.knowledge.wiki.roblox.enrichment_state

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/roblox/enrichment_state.py)

Atomic per-plane local enrichment digest state (FEAT-532 TASK-2909).

Tracks, per Luau source file, the last
:attr:`~parrot.knowledge.wiki.roblox.models.RobloxFileEnrichment.dependency_digest`
enrichment was computed against — one small JSON file inside the ACTIVE
LOCAL PLANE's own storage directory (``<storage_dir>/roblox-enrichment.json``),
written atomically (temp file + ``os.replace``, matching the convention
already used by ``project.py``'s ``save_global_registry``/
``roblox/generations.py``'s pointer writes).

Deliberately a **separate** file from the source manifest's raw file
hashes (``sources.py``) — this state answers "did the enrichment
*context* (mapping/catalog/renderer schema/namespace) change", never
"did the file's bytes change", and must never be confused with or
overwrite that unrelated structural-freshness state.

## Attribute `STATE_FILENAME`

## Function `files_needing_enrichment`

rel_paths whose freshly computed digest differs from (or was never
recorded in) ``stored`` — these need enrichment even when their
source bytes are byte-for-byte unchanged, because the mapping, the
active API generation, the renderer schema, or the configured
namespace changed underneath them.

`files_needing_enrichment(candidates: dict[str, str], stored: dict[str, str]) -> set[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `candidates` | `dict[str, str]` |  | ``rel_path -> freshly computed dependency_digest`` for every Luau file in the current scan. |
| `stored` | `dict[str, str]` |  | The previously recorded state (:func:`load_state`). |

Returns: `set[str]` — The set of rel_paths needing enrichment.

## Function `load_state`

Load the ``rel_path -> last-recorded dependency_digest`` map.

Never raises: a missing, unreadable, or malformed state file is
treated identically to "nothing recorded yet" (every Luau file then
looks like it needs enrichment, which is the safe default — a false
"needs enrichment" costs a re-render, a false "up to date" would
silently skip a real change).

`load_state(storage_dir: Path) -> dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage_dir` | `Path` |  |  |

Returns: `dict[str, str]`

## Function `save_state`

Atomically persist the full digest map.

Writes to a temp file in the same directory, then ``os.replace``s it
into place — a crash mid-write can never leave a truncated or
half-written state file behind.

`save_state(storage_dir: Path, state: dict[str, str]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage_dir` | `Path` |  |  |
| `state` | `dict[str, str]` |  |  |

## Function `state_path`

Path of the digest state file inside one plane's storage directory.

`state_path(storage_dir: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage_dir` | `Path` |  |  |

Returns: `Path`
