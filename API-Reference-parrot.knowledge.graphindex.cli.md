# parrot.knowledge.graphindex.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/graphindex/cli.py)

GraphIndex CLI — build a knowledge graph from a code repository.

A local-first, Graphify-style command that turns an existing code repository
into a ``graphindex`` directory containing:

* ``graph.html``   — an interactive, clickable force-directed map (communities
  as colours, god nodes highlighted);
* ``graph.json``   — the serialized graph for programmatic reuse;
* ``GRAPH_REPORT.md`` — a deterministic report (god nodes, communities,
  surprising connections, suggested questions).

The code pass is **deterministic and LLM-free**: files are parsed with
tree-sitter, the graph is assembled in-process with ``rustworkx``, communities
come from Louvain, and centrality identifies god nodes. Nothing leaves the
machine and no API keys, database, or embedding model are required.

Usage::

    parrot-graphindex .                     # index the current repo
    parrot-graphindex ./src -o ./graphindex # choose the output directory
    parrot-graphindex . --no-communities    # skip community detection
    python -m parrot.knowledge.graphindex .

The heavy semantic pass over docs/PDFs/media (which does use a model) lives in
the full :class:`~parrot.knowledge.graphindex.builder.GraphIndexBuilder`
pipeline; this CLI intentionally covers only the local code path.

## Alias `CodeExtractor`

Re-exported from [`parrot.knowledge.graphindex.extractors.code.CodeExtractor`](API-Reference-parrot.knowledge.graphindex.extractors.code).

## Attribute `DEFAULT_OUTPUT_DIRNAME`

## Alias `GraphAssembler`

Re-exported from [`parrot.knowledge.graphindex.assemble.GraphAssembler`](API-Reference-parrot.knowledge.graphindex.assemble).

## Alias `SCAN_EXCLUDE_DIRS`

Re-exported from [`parrot.knowledge.scan_excludes.SCAN_EXCLUDE_DIRS`](API-Reference-parrot.knowledge.scan_excludes).

## Alias `UniversalEdge`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalEdge`](API-Reference-parrot.knowledge.graphindex.schema).

## Alias `UniversalNode`

Re-exported from [`parrot.knowledge.graphindex.schema.UniversalNode`](API-Reference-parrot.knowledge.graphindex.schema).

## Function `build_code_graph`

Build the code knowledge graph and write the ``graphindex`` artefacts.

`build_code_graph(paths: Sequence[Path], output_dir: Path, *, tenant_id: str = 'default', detect_comms: bool = True, community_resolution: float = 1.0, ignore_file: Optional[Path] = None, title: Optional[str] = None, allow_cdn_fallback: bool = True) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `paths` | `Sequence[Path]` |  | Repository roots and/or individual ``.py`` files to index. |
| `output_dir` | `Path` |  | Directory to write ``graph.html`` / ``graph.json`` / ``GRAPH_REPORT.md`` into (created if missing). |
| `tenant_id` | `str` | `'default'` | Tenant id used for node namespacing. |
| `detect_comms` | `bool` | `True` | Whether to run Louvain community detection. |
| `community_resolution` | `float` | `1.0` | Louvain γ resolution (>1.0 → smaller communities). |
| `ignore_file` | `Optional[Path]` | `None` | Optional ``.graphindexignore`` path (gitignore syntax). |
| `title` | `Optional[str]` | `None` | Graph title shown in the page header; defaults to the first path's name. |
| `allow_cdn_fallback` | `bool` | `True` | Fall back to the ECharts CDN when the vendored offline asset is unavailable. |

Returns: `dict` — A summary dict with counts, output paths, top god nodes and top communities.

## Alias `compute_analytics`

Re-exported from [`parrot.knowledge.graphindex.analytics.compute_analytics`](API-Reference-parrot.knowledge.graphindex.analytics).

## Alias `detect_communities`

Re-exported from [`parrot.knowledge.graphindex.communities.detect_communities`](API-Reference-parrot.knowledge.graphindex.communities).

## Function `discover_python_files`

Recursively find Python source files under ``root``.

Skips well-known noise directories (``.git``, ``__pycache__``,
``node_modules``, virtualenvs, build output, …) and any path matching the
optional gitignore-style ``ignore_spec``.

`discover_python_files(root: Path, ignore_spec: Optional[pathspec.PathSpec] = None) -> list[Path]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path` |  | Repository root (or a single ``.py`` file). |
| `ignore_spec` | `Optional[pathspec.PathSpec]` | `None` | Optional compiled ``pathspec`` for ``.graphindexignore``. |

Returns: `list[Path]` — A sorted list of ``.py`` file paths (deterministic order).

## Alias `export_graph`

Re-exported from [`parrot.knowledge.graphindex.export_html.export_graph`](API-Reference-parrot.knowledge.graphindex.export_html).

## Alias `generate_report`

Re-exported from [`parrot.knowledge.graphindex.analytics.generate_report`](API-Reference-parrot.knowledge.graphindex.analytics).

## Attribute `logger`

## Function `main`

CLI entry point.

`main(argv: Optional[Sequence[str]] = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `argv` | `Optional[Sequence[str]]` | `None` | Optional argument vector (defaults to ``sys.argv[1:]``). |

Returns: `int` — Process exit code (0 on success, non-zero on error).
