# parrot_formdesigner.audio.session_store

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/audio/session_store.py)

Redis snapshot store for resumable audio form sessions (FEAT-649, Module 7).

## Attribute `AUDIO_KEY_PREFIX`

## Class `ActiveHolder`

Who holds a user's active-session slot (value of ``parrot:audio:active:{user_id}``).

``form_uid`` / ``tenant`` are None only for a legacy bare-string marker.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `session_id` | `str` |  |  |
| `form_uid` | `str \| None` | `None` |  |
| `tenant` | `str \| None` | `None` |  |

## Class `AudioSessionStore`

Snapshots under ``parrot:audio:{form_uid}:{session_id}`` reusing the partial store's Redis client.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `partial_store` | `PartialSaveStore` |  |  |
| `resume_ttl_seconds` | `int` | `3600` |  |
| `active_ttl_seconds` | `int` | `600` |  |

### Method `AudioSessionStore.save`

Compare-and-set on ``revision``; returns the new revision; no-op without Redis.

Atomicity: the write is a Lua ``EVAL`` that only SETs when the stored raw value
still equals the value read just before; on a lost race it re-reads and retries.

`save(form_uid: str, session_id: str, snapshot: AudioSnapshot, *, expected_revision: int | None = None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form_uid` | `str` |  |  |
| `session_id` | `str` |  |  |
| `snapshot` | `AudioSnapshot` |  |  |
| `expected_revision` | `int \| None` | `None` |  |

Returns: `int`

### Method `AudioSessionStore.load`

Return the snapshot, None when absent; raises ResumeUnavailable without Redis.

`load(form_uid: str, session_id: str) -> AudioSnapshot | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form_uid` | `str` |  |  |
| `session_id` | `str` |  |  |

Returns: `AudioSnapshot | None`

### Method `AudioSessionStore.delete`

Delete the snapshot and release the active marker held by this session.

``user_id`` is the connection's known user: it releases the marker even when no snapshot was ever
saved (a session ended before its first answer would otherwise block the user until the TTL).

`delete(form_uid: str, session_id: str, *, user_id: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form_uid` | `str` |  |  |
| `session_id` | `str` |  |  |
| `user_id` | `str \| None` | `None` |  |

### Method `AudioSessionStore.release_active`

Release the active marker only (the snapshot stays resumable); best effort.

`release_active(user_id: str, session_id: str) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |

### Method `AudioSessionStore.claim_active`

SET NX the holder JSON with EX ``active_ttl_seconds``; the same session re-claims (and rewrites) it.

Returns False when another session holds the slot. Without Redis it cannot enforce → True.

`claim_active(user_id: str, session_id: str, *, form_uid: str, tenant: str | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `session_id` | `str` |  |  |
| `form_uid` | `str` |  |  |
| `tenant` | `str \| None` |  |  |

Returns: `bool`

### Method `AudioSessionStore.active_holder`

Current holder of the user's slot; None without Redis, when absent, or on a Redis error.

`active_holder(user_id: str) -> ActiveHolder | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |

Returns: `ActiveHolder | None`

## Class `AudioSnapshot`

Private audio-engine snapshot; never exposed through /partial.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `revision` | `int` | `0` |  |
| `form_version` | `str` |  |  |
| `phase` | `Phase` |  |  |
| `cursor` | `str \| None` | `None` |  |
| `history` | `list[str]` |  |  |
| `review_cursor` | `int` | `0` |  |
| `return_to_review` | `bool` | `False` |  |
| `locale` | `str` | `'en'` |  |
| `config` | `VoiceFormConfig \| None` | `None` |  |
| `blob_refs` | `dict[str, str]` |  |  |
| `answer_meta` | `dict[str, dict[str, Any]]` |  |  |
| `plausibility` | `PlausibilityReport \| None` | `None` |  |
| `flagged` | `dict[str, int]` |  |  |
| `submit_mode` | `Literal['server', 'client']` | `'server'` |  |
| `submission_id` | `str` |  |  |
| `user_id` | `str` |  |  |
| `tenant` | `str \| None` | `None` |  |
| `saved_at` | `datetime \| None` | `None` |  |
| `expires_at` | `datetime \| None` | `None` |  |

## Alias `PartialSaveStore`

Re-exported from [`parrot_formdesigner.services.partial_saves.PartialSaveStore`](API-Reference-parrot_formdesigner.services.partial_saves).

## Alias `Phase`

Re-exported from [`parrot_formdesigner.audio.models.Phase`](API-Reference-parrot_formdesigner.audio.models).

## Alias `PlausibilityReport`

Re-exported from [`parrot_formdesigner.core.llm_validation.PlausibilityReport`](API-Reference-parrot_formdesigner.core.llm_validation).

## Class `ResumeUnavailable`

Redis is not configured — resume cannot work (wire code RESUME_UNAVAILABLE).

## Class `SnapshotConflict`

Stored revision differs from ``expected_revision`` (S5 compare-and-set).

## Alias `VoiceFormConfig`

Re-exported from [`parrot_formdesigner.core.voice.VoiceFormConfig`](API-Reference-parrot_formdesigner.core.voice).
