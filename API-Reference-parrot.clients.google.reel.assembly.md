# parrot.clients.google.reel.assembly

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot-client-google/src/parrot/clients/google/reel/assembly.py)

Managed-process media assembly (FEAT-564, spec module M6).

Runs the actual MoviePy encode in a separate OS process — never a thread —
so cancellation can genuinely terminate in-progress encoding, per repository
convention ("new CPU-bound media work uses a managed process"). The worker
process is pure, blocking MoviePy code; ``assemble_reel()`` is the only
public entry point, and it owns the process's full lifecycle (start,
result handoff via a queue, and termination on timeout/cancellation).

Verified codec findings (offline, real ``ffmpeg``/MoviePy 2.1.2 probes in
this environment — not guessed, see this task's Completion Note for the
full diagnostic trail):

- MoviePy's ``audio_codec="libopus"`` write silently produces a ZERO-BYTE
  file unless the audio sample rate is one Opus actually supports (8000,
  12000, 16000, 24000 or 48000 Hz) — 44100 Hz (AAC's usual default) fails
  with no error raised. WebM/Opus output therefore forces ``audio_fps``
  to 48000.
- MoviePy's internal codec→extension lookup table has no entry for
  ``"libopus"`` at all, so ``write_videofile`` raises
  ``ValueError: The audio_codec you chose is unknown by MoviePy`` unless an
  explicit ``temp_audiofile`` path with a recognized extension (``.ogg``) is
  supplied, bypassing that lookup.

## Class `AssemblyFailure`

Raised when the managed assembly process fails or its deadline elapses.

## Attribute `AudioMode`

## Alias `TimelinePlan`

Re-exported from [`parrot.clients.google.reel.timeline.TimelinePlan`](API-Reference-parrot.clients.google.reel.timeline).

## Function `assemble_reel`

Assembles the final reel video in a managed (spawned) process.

Trims every clip to its planned edit duration, applies the planned
crossfade overlap, and wires audio per ``audio_mode``: ``"native"`` keeps
each clip's own audio untouched; ``"separate"`` strips it and attaches
narration (padded with silence to the segment's duration, never
stretched) plus background music aligned to the final assembled length;
``"muted"`` emits no audio track at all.

`assemble_reel(plan: TimelinePlan, *, music_path: Optional[Path], audio_mode: AudioMode, output_format: Literal['mp4', 'webm'], work_dir: Path, deadline: float) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `plan` | `TimelinePlan` |  | The explicit timeline plan (TASK-3328) to assemble. |
| `music_path` | `Optional[Path]` |  | Background music WAV path, used only when ``audio_mode == "separate"``. |
| `audio_mode` | `AudioMode` |  | ``"separate"``, ``"native"`` or ``"muted"``. |
| `output_format` | `Literal['mp4', 'webm']` |  | ``"mp4"`` (H.264/AAC) or ``"webm"`` (VP8/Opus). |
| `work_dir` | `Path` |  | Per-job working directory the output file is written into (caller-owned; never deleted by this function). |
| `deadline` | `float` |  | Absolute ``time.monotonic()``-comparable deadline for the whole assembly. |

Returns: `Path` — The path to the assembled output file, inside ``work_dir``.

Raises:

- `ValueError` — Unsupported ``output_format``.
- `AssemblyFailure` — The managed process failed, produced no result, or
the deadline elapsed before it finished.
- `asyncio.CancelledError` — Propagated unchanged — the managed process
is terminated and joined first.
