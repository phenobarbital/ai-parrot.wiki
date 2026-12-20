# parrot.knowledge.wiki.languages.luau_guard

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/knowledge/wiki/languages/luau_guard.py)

Measured Luau parse admission/cancellation/fallback guard (FEAT-532 TASK-2899).

Implements the three combined resource-policy guards TASK-2896 measured
and recorded in ``wiki/knowledge/design/luau-parser-resource-policy.md`` §3:

1. **Pre-parse size admission** (:func:`admit_for_treesitter`) — the
   primary, cheap defense. At the 1 MiB cap the worst measured shape
   (nested table constructors) parses in ≈0.53s, ~4x under the deadline.
2. **ERROR-node density** (:func:`error_density`) — a post-parse
   diagnostic signal, never a cancellation mechanism (TASK-2896 measured
   that tree-sitter's own error recovery does not hang at these sizes —
   there is nothing left to interrupt once ``parse()`` has returned).
3. **Enforceable parse timeout** (:func:`run_isolated`) — genuine
   OS-level cancellation. TASK-2896 confirmed the installed
   ``tree_sitter.Parser`` exposes no cancellation/timeout attribute, so
   neither an ``asyncio`` cancellation nor a ``threading.Thread`` join
   can interrupt a stalled native parse; only process termination can.
   This guard forks a child process per call and terminates (SIGTERM,
   escalating to SIGKILL) it on deadline expiry.

   Per ``wiki/knowledge/design/luau-parser-resource-policy.md`` §1/§3, this is
   **NOT** wired into :meth:`~parrot.knowledge.wiki.languages.luau.LuauScanner.outline`'s
   per-file production hot path — the measured pre-parse byte cap
   (:func:`admit_for_treesitter`) already bounds worst-case wall time to
   well under the deadline, and tree-sitter's own error recovery does
   not hang or raise at these sizes, so there is nothing left for a
   per-file fork to usefully cancel there. :func:`run_isolated` is
   reserved for the *offline benchmark/CI regression* path
   (``scripts/benchmarks/luau_parser_limits.py``,
   ``test_resource_corpus.py``) — the guard against a future
   tree-sitter-luau grammar regression that reintroduces a genuine hang.

   Deliberately uses the ``"fork"`` start method where available (cheap:
   no full interpreter re-init) rather than ``"spawn"``: TASK-2896 used
   ``"spawn"`` for its own benchmark specifically to avoid measuring
   around a shared already-loaded parser/module state across *repeated*
   calls in one long-lived benchmark process. Here every call forks a
   brand-new, short-lived child that parses exactly once and exits
   immediately — there is no reused parser or carried-over state to
   contaminate, so ``"fork"``'s cheaper cost is safe. Falls back to
   ``"spawn"`` on platforms without ``"fork"`` (job callables passed to
   :func:`run_isolated` must then be plain module-level functions, not
   closures, since ``"spawn"`` pickles them by reference).

## Attribute `BYTE_LIMIT`

## Attribute `DEADLINE_SECONDS`

## Attribute `DENSITY_THRESHOLD`

## Attribute `FALLBACK_BYTE_LIMIT`

## Attribute `T`

## Function `admit_for_heuristic`

Whether ``source_bytes`` is small enough for the bounded heuristic path.

`admit_for_heuristic(source_bytes: bytes) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_bytes` | `bytes` |  | The encoded source. |

Returns: `bool` — ``True`` when at or under :data:`FALLBACK_BYTE_LIMIT`.

## Function `admit_for_treesitter`

Whether ``source_bytes`` is small enough to attempt a tree-sitter parse.

`admit_for_treesitter(source_bytes: bytes) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source_bytes` | `bytes` |  | The encoded source, pre-parse. |

Returns: `bool` — ``True`` when at or under :data:`BYTE_LIMIT`.

## Function `error_density`

ERROR-node density of a parsed tree-sitter tree: ``errors / total``.

Iterative (explicit stack), never recursive — TASK-2896 measured a
naive recursive walk raising ``RecursionError`` on deeply nested Luau
trees; this must never repeat that mistake.

`error_density(root: Any) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Any` |  | A tree-sitter ``Node`` (typically ``tree.root_node``). |

Returns: `float` — The fraction of nodes with type ``"ERROR"`` (``0.0`` for an empty tree).

## Function `run_isolated`

Run ``fn(*args)`` in a freshly forked, killable child process.

`run_isolated(fn: Callable[..., T], args: tuple[Any, ...], deadline_seconds: float = DEADLINE_SECONDS) -> tuple[T | None, str | None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `fn` | `Callable[..., T]` |  | A plain, module-level callable (required for the ``"spawn"`` fallback to pickle it by reference; a closure or bound method only works under ``"fork"``). Must return a picklable value. |
| `args` | `tuple[Any, ...]` |  | Positional arguments passed to ``fn``, must be picklable. |
| `deadline_seconds` | `float` | `DEADLINE_SECONDS` | Wall-clock budget. On expiry the child is terminated (SIGTERM), then killed (SIGKILL) if still alive. |

Returns: `tuple[T | None, str | None]` — ``(result, None)`` on success, or ``(None, reason)`` on timeout, child exception, or unexpected exit. Never raises. Always joins the child before returning — no zombie/leaked process.
