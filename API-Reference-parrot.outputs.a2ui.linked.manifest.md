# parrot.outputs.a2ui.linked.manifest

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/outputs/a2ui/linked/manifest.py)

Signed manifest of catalogued ``transform.ref`` modules (FEAT-598 M9, S6, AC9).

## Attribute `MANIFEST_KEY_ENV`

## Class `ManifestEntry`

One published module: file name (relative, ``<id>.js``), SRI integrity, deprecation flag.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `file` | `str` |  |  |
| `integrity` | `str` |  |  |
| `deprecated` | `bool` | `False` |  |

## Class `TransformManifest`

``{version: 1, entries: {id: ManifestEntry}, signature}`` — no absolute URLs anywhere (S6).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | `Literal[1]` | `1` |  |
| `entries` | `dict[str, ManifestEntry]` |  |  |
| `signature` | `str` | `''` |  |

## Alias `TransformRef`

Re-exported from [`parrot.outputs.a2ui.linked.models.TransformRef`](API-Reference-parrot.outputs.a2ui.linked.models).

## Function `canonical_entries`

Canonical bytes signed by the HMAC (sorted keys, compact separators, UTF-8).

`canonical_entries(entries: Mapping[str, ManifestEntry]) -> bytes`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `Mapping[str, ManifestEntry]` |  |  |

Returns: `bytes`

## Function `default_manifest_path`

``STATIC_DIR/a2ui/transforms/manifest.json``.

`default_manifest_path() -> Path`

Returns: `Path`

## Function `load_manifest`

Read and HMAC-verify the manifest; ``None`` when absent, invalid, unkeyed or tampered.

`load_manifest(path: Path | None = None) -> TransformManifest | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path \| None` | `None` |  |

Returns: `TransformManifest | None`

## Attribute `logger`

## Function `resolve_ref`

Return ``TransformRef(name, integrity)`` for an opaque id; ``KeyError`` when missing.

`resolve_ref(name: str, manifest: TransformManifest) -> TransformRef`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `manifest` | `TransformManifest` |  |  |

Returns: `TransformRef`

## Function `sign_entries`

Return the lowercase-hex HMAC-SHA256 of ``canonical_entries(entries)``.

`sign_entries(entries: Mapping[str, ManifestEntry], key: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `entries` | `Mapping[str, ManifestEntry]` |  |  |
| `key` | `str` |  |  |

Returns: `str`
