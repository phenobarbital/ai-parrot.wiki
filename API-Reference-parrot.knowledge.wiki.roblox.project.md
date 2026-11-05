# parrot.knowledge.wiki.roblox.project

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/knowledge/wiki/roblox/project.py)

Bounded Roblox mapping reader and unique require resolver (FEAT-532 TASK-2898).

Two independent resolution paths, per spec §"Local scanning and resolution":

1. **DataModel-mapping resolution** — reads ``sourcemap.json`` (preferred)
   or ``default.project.json`` (fallback when the sourcemap is
   missing/invalid) to build a :class:`RobloxInstanceIndex`
   (:func:`build_instance_index`), then resolves ``script.Parent.Foo`` /
   ``game.Service.Path`` / ``game:GetService("X").Path`` chains against it
   (:func:`resolve_roblox_require`).
2. **Relative-string resolution** — ``"./Foo"``/``"../Foo"``-style string
   requires, resolved directly against the discovered file set
   (:func:`_resolve_relative_string`), independent of any DataModel
   mapping and always available regardless of mapping mode (spec: "Relative
   strings remain available regardless of mapping mode").

Byte/depth limits are the TASK-2896 reviewed policy
(``wiki/knowledge/design/luau-parser-resource-policy.md`` §3): a 16 MiB mapping
JSON byte cap and a 200-level nesting depth cap, enforced **before**
``json.loads`` (bounded pre-scan, not exception-driven) so a hostile or
corrupted mapping file degrades to a diagnostic instead of an expensive
parse or a native recursion crash.

No network access, no external executables (Rojo/luau-lsp/git), and no
production Luau parsing — this module is independent of TASK-2899's
scanner and only consumes the file set the wiki's own repository
discovery already produced.

## Attribute `MAPPING_JSON_BYTE_LIMIT`

## Attribute `MAPPING_JSON_DEPTH_LIMIT`

## Alias `RobloxInstanceIndex`

Re-exported from [`parrot.knowledge.wiki.roblox.models.RobloxInstanceIndex`](API-Reference-parrot.knowledge.wiki.roblox.models).

## Function `build_instance_index`

Build a :class:`RobloxInstanceIndex` for one repository scan.

Reads ``sourcemap.json`` first; falls back to
``default.project.json`` only when the sourcemap is absent or
invalid (a valid-but-stale sourcemap is *not* silently supplemented
by the project-file fallback — spec: "A valid but stale sourcemap
entry is unresolved, not silently remapped through the project
fallback"). Returns ``source_kind="none"`` with only
:attr:`~RobloxInstanceIndex.diagnostics` populated when neither
mapping source is usable — callers then proceed with relative-string
resolution and local requires only.

`build_instance_index(scan_root: Path | None, discovered_paths: Any) -> RobloxInstanceIndex`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scan_root` | `Path \| None` |  | Absolute repository root, or ``None`` (no mapping is attempted without a root). |
| `discovered_paths` | `Any` |  | POSIX-style relative paths of every file the wiki's own repository discovery already found. |

Returns: `RobloxInstanceIndex` — The built index. Never raises.

## Attribute `logger`

## Function `resolve_roblox_require`

Resolve one raw Luau require specifier to a unique repository file.

Recognizes, in order:

1. ``script`` / ``script.Parent...`` chains, relative to
   ``from_file``'s own DataModel instance position(s).
2. ``game.Service.Path...`` and ``game:GetService("Service").Path...``
   absolute chains.
3. Relative string requires (``"./Foo"``, ``"../Foo/Bar"``), resolved
   directly against ``discovered_paths`` — independent of ``index``,
   always available regardless of mapping mode.

Rejects (returns ``None``) numeric asset requires, computed
expressions, ambiguous instance names (a chain that resolves to more
than one file), absolute/out-of-root paths, and any target not
present in ``discovered_paths``. Never guesses through a stale or
unresolved instance path.

`resolve_roblox_require(spec: str, from_file: str, index: RobloxInstanceIndex, discovered_paths: Any) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `spec` | `str` |  | Raw require argument text (already extracted from source), e.g. ``"script.Parent.Foo"`` or ``'"./Foo"'``. |
| `from_file` | `str` |  | POSIX-relative path of the requiring file. |
| `index` | `RobloxInstanceIndex` |  | The :class:`RobloxInstanceIndex` built by :func:`build_instance_index` (may be ``source_kind="none"``). |
| `discovered_paths` | `Any` |  | Every file the wiki's own discovery found. |

Returns: `str | None` — The resolved repository-relative path, or ``None``.
