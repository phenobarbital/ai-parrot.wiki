# parrot.knowledge.wiki.experience.fastpath

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/wiki/experience/fastpath.py)

Bounded, standard-library-only helpers for the experience hook fast path.

## Attribute `EVENTS_FILE`

## Attribute `EXPERIENCE_DIR`

## Attribute `MAX_EVENT_BYTES`

## Attribute `ROOTS_ENV`

## Attribute `SESSIONS_DIR`

## Attribute `TRIGGERS_FILE`

## Function `agy_exit_code`

Read agy's host header exit code without accepting command-output spoofing.

`agy_exit_code(tool_output: str) -> int | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tool_output` | `str` |  | Full tool step text emitted by agy. |

Returns: `int | None` — The header exit code, or ``None`` when it is absent or malformed.

## Function `append_event`

Append one bounded JSON event and synchronously flush it to disk.

The append holds the log's advisory lock, which log rotation also takes
before renaming the active log. An append that opened a log which was
rotated away meanwhile reopens the fresh active log, so no event lands in
a sealed segment after rotation.

`append_event(plane_dir: Path, record: Mapping[str, Any]) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  | Repository experience plane. |
| `record` | `Mapping[str, Any]` |  | JSON-serializable event mapping. |

Returns: `bool` — ``True`` after a complete durable append, otherwise ``False``.

## Function `best_trigger`

Return the highest-ranked matching published trigger stub.

`best_trigger(stubs: list[Mapping[str, Any]] | tuple[Mapping[str, Any], ...], executable: str, subcommand: str, error: str, *, min_score: float) -> Mapping[str, Any] | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `stubs` | `list[Mapping[str, Any]] \| tuple[Mapping[str, Any], ...]` |  | Candidate stubs for an executable family. |
| `executable` | `str` |  | Observed executable basename. |
| `subcommand` | `str` |  | Observed command family. |
| `error` | `str` |  | Observed command failure. |
| `min_score` | `float` |  | Minimum accepted normalized-signature similarity. |

Returns: `Mapping[str, Any] | None` — The best matching stub, or ``None`` for malformed or nonmatching input.

## Function `failure_signature`

Build a stable failure signature.

`failure_signature(executable: str, subcommand: str, error: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `executable` | `str` |  | Leading executable basename. |
| `subcommand` | `str` |  | Parsed command family. |
| `error` | `str` |  | Host-reported error text. |

Returns: `str` — The normalized signature.

## Function `frozen_plane_dir`

Resolve the launcher-pinned experience plane for a frozen worktree.

`frozen_plane_dir(cwd: Path, env: Mapping[str, str]) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `Path` |  | Directory reported by the hook payload. |
| `env` | `Mapping[str, str]` |  | Environment visible to the hook. |

Returns: `Path | None` — The frozen shared experience plane, or ``None`` when roots are absent or the cwd is outside the worktree.

## Function `is_current_file`

Return whether an open descriptor still refers to the file named by ``path``.

`is_current_file(descriptor: int, path: Path) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `descriptor` | `int` |  | Open file descriptor. |
| `path` | `Path` |  | Path the descriptor was opened from. |

Returns: `bool` — ``False`` when the path was renamed, removed, or replaced since opening.

## Function `is_repo_local_command`

Classify a raw command trigger using the shared tier-routing rule.

`is_repo_local_command(root: Path | None, executable: str, scope_paths: Sequence[str] = ()) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `root` | `Path \| None` |  | Shared repository root when available. |
| `executable` | `str` |  | Raw executable or command text before basename normalization. |
| `scope_paths` | `Sequence[str]` | `()` | Declared repository-relative scope paths. |

Returns: `bool` — ``True`` for scoped, relative, or repository-contained absolute commands.

## Function `leading_command`

Return the executable and up-to-two-word subcommand of the first real segment.

`leading_command(command: str) -> tuple[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | Shell command as reported by a host. |

Returns: `tuple[str, str]` — A pair of executable basename and subcommand, or empty strings when unparseable.

## Function `lesson_id_for`

Return the deterministic lesson identifier for a signature.

`lesson_id_for(signature: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `signature` | `str` |  | Normalized failure signature. |

Returns: `str` — ``pit-`` plus the signature SHA-1 prefix.

## Function `load_hook_limits`

Load bounded hook runtime limits, returning defaults for absent or invalid data.

`load_hook_limits(plane_dir: Path) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  | Repository experience plane containing published fast-path metadata. |

Returns: `dict[str, Any]` — A validated copy of the hook limits suitable for stdlib-only callers.

## Function `load_triggers`

Load a bounded, trusted-shape trigger index without following special files.

`load_triggers(plane_dir: Path, *, max_bytes: int) -> dict[str, list[dict[str, Any]]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  | Repository experience plane. |
| `max_bytes` | `int` |  | Largest accepted serialized trigger index. |

Returns: `dict[str, list[dict[str, Any]]]` — Executable-keyed lesson stubs, or an empty dictionary for absent or malformed input.

## Function `lock_exclusive`

Take an exclusive advisory lock on an open descriptor within a bounded wait.

`lock_exclusive(descriptor: int, timeout_s: float) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `descriptor` | `int` |  | Open file descriptor to lock; closing it releases the lock. |
| `timeout_s` | `float` |  | Maximum seconds to wait while another holder owns the lock. |

Returns: `bool` — ``True`` once the lock is held, ``False`` on timeout or lock failure.

## Function `normalize_error`

Remove unstable and sensitive portions of error text.

`normalize_error(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Error text collected from a host tool result. |

Returns: `str` — Stable whitespace-collapsed text, limited to 300 characters.

## Function `redact`

Mask common secret-bearing values before persistence.

`redact(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Arbitrary host-provided text. |

Returns: `str` — Text with secret values replaced by ``[REDACTED]``.

## Function `resolve_plane_dir`

Resolve a checkout or linked worktree to its shared experience plane.

`resolve_plane_dir(cwd: Path) -> Path | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `Path` |  | Directory inside a Git checkout. |

Returns: `Path | None` — The shared ``.parrot/experience`` directory, or ``None`` outside Git.

## Function `safe_open`

Open a regular file without following links or blocking on special files.

`safe_open(path: Path, flags: int) -> int | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `Path` |  | File to open. |
| `flags` | `int` |  | Flags passed to :func:`os.open`. |

Returns: `int | None` — An open descriptor for a regular file, or ``None`` when opening is unsafe or fails.

## Function `session_file`

Return the hashed, single-component session path for ``session_key``.

`session_file(plane_dir: Path, session_key: str) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  | Repository experience plane. |
| `session_key` | `str` |  | Opaque host session identifier. |

Returns: `Path` — The deterministic JSON session-file path.

## Function `signature_similarity`

Return the normalized Jaccard similarity of two error signatures.

`signature_similarity(expected_signature: str, error: str) -> float`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expected_signature` | `str` |  | The signature recorded by a lesson trigger. |
| `error` | `str` |  | The observed command failure. |

Returns: `float` — One for equal normalized signatures, otherwise their token Jaccard similarity, or zero when neither signature supplies tokens.

## Function `update_session`

Apply ``mutate`` under a stable advisory lock and atomically replace a session file.

`update_session(plane_dir: Path, session_key: str, mutate: Callable[[dict], dict], *, timeout_s: float = 1.0) -> dict | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plane_dir` | `Path` |  | Repository experience plane. |
| `session_key` | `str` |  | Opaque host session identifier. |
| `mutate` | `Callable[[dict], dict]` |  | Function which receives and returns a JSON-object session state. |
| `timeout_s` | `float` | `1.0` | Maximum wait for the per-session lock. |

Returns: `dict | None` — The updated state, or ``None`` when the state is unsafe, invalid, too large, or locked.
