# parrot.tools.working_memory.task_memory.redaction

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/tools/working_memory/task_memory/redaction.py)

Secret redaction and payload bounding for the journal (FEAT-538).

Stage 0 normalization is **not** a secret-redaction policy. That is the
whole reason this module exists: ``normalize_invocation`` canonicalizes
JSON, normalizes text and condenses tracebacks, and it contains no
credential redactor at all. Anything heading for the journal, the
omission store, an archive or a cache key goes through Stage 0 *first*
and then through here.

The ordering matters and is not interchangeable. Normalizing after
redacting would re-expand structures the redactor had already collapsed;
redacting after normalizing means the redactor sees one canonical shape
instead of every spelling a tool might have produced.

What this module guarantees about what it emits:

- **No denied key's value survives.** Key matching is case-insensitive
  and punctuation-insensitive, over a *normalized* key name, and it is a
  substring test — ``Authorization``, ``API_KEY``, ``x-api-key`` and
  ``refreshToken`` are all caught.
- **Errors are redacted too.** A traceback is a perfectly good place to
  find ``Authorization: Bearer ...``, so free text is scanned for
  ``<denied-key><separator><value>`` and the value is replaced.
- **Nothing arbitrary is embedded.** Bytes, over-deep structures,
  over-long strings and over-long collections are replaced by bounded
  markers that state what was omitted, rather than being carried into
  the journal.
- **The result always fits and is always valid JSON.** Bounding shrinks
  the *structure* and re-serializes; it never truncates serialized JSON
  text, which would produce a payload that cannot be parsed back.
- **Recalled task data is data, not instructions.** Markers are inert
  bracketed tokens, never imperative sentences a model might follow.

Deliberate over-redaction
-------------------------

Substring matching means ``token_count`` is redacted along with
``token``. That is the intended trade: a hidden integer is an
inconvenience, a leaked credential in an archived journal is an
incident. The bias is documented and tested rather than left to be
discovered.

Known limit of free-text redaction
----------------------------------

:func:`redact_text` targets **structured** credential shapes —
``key: value``, ``key=value``, JSON fragments, HTTP headers and the
``Bearer``-style schemes that prefix them. That is where credentials
actually appear in tool arguments, HTTP errors and tracebacks.

It does **not** catch a credential narrated in free-form English
("the api key was set to: sk-live-..."), because doing so would require
matching a denied name across arbitrary whitespace, which would in turn
match unrelated prose and redact it. No key-name-based redactor can
close that gap, and claiming otherwise would be worse than stating it.

Structured data is unaffected by this limit: :func:`redact_value`
normalizes key names before matching, so a mapping key spelled
``"api key"`` is redacted exactly like ``api_key``. The gap is narration
inside a message body only, and it is pinned by a test so it stays
visible.

## Attribute `REDACTED`

Type: `str`

## Class `RedactionPolicy`

Bounds and denied names applied before anything is persisted.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `denied_keys` | `FrozenSet[str]` | `DEFAULT_REDACTED_KEYS` |  |
| `max_depth` | `int` | `6` |  |
| `max_string_chars` | `int` | `1000` |  |
| `max_string_bytes` | `int` | `2000` |  |
| `max_collection_items` | `int` | `50` |  |
| `max_mapping_items` | `int` | `50` |  |
| `max_payload_bytes` | `int` | `Limits.MAX_EVENT_PAYLOAD_BYTES` |  |
| `_normalized` | `Tuple[str, ...]` | `()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `denied_keys` | `FrozenSet[str]` | `DEFAULT_REDACTED_KEYS` | Key names whose values are always replaced. Matched case- and punctuation-insensitively as substrings of the normalized key. |
| `max_depth` | `int` | `6` | Maximum nesting depth retained. Deeper structures are replaced by a marker rather than walked. |
| `max_string_chars` | `int` | `1000` | Maximum characters retained per string. |
| `max_string_bytes` | `int` | `2000` | Maximum UTF-8 bytes retained per string. Both bounds apply, because a multibyte string can be short in characters and long in bytes. |
| `max_collection_items` | `int` | `50` | Maximum list/tuple items retained. |
| `max_mapping_items` | `int` | `50` | Maximum mapping entries retained. |
| `max_payload_bytes` | `int` | `Limits.MAX_EVENT_PAYLOAD_BYTES` | Serialized UTF-8 ceiling for a whole journal payload. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `normalized_denied` | `Tuple[str, ...]` | The denied names, normalized for matching. |

### Method `RedactionPolicy.from_config`

Build a policy from a task-memory configuration.

`from_config(config: TaskMemoryConfig, **overrides: Any) -> 'RedactionPolicy'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `TaskMemoryConfig` |  | The configuration whose ``redacted_keys`` to adopt. |
| `**overrides` | `Any` | `{}` | Bounds to override. |

Returns: `'RedactionPolicy'` — The policy.

## Function `bounded_payload`

Redact a payload and shrink it until it fits the byte ceiling.

Shrinking is **structural**: strings get shorter, collections lose
items, and finally whole keys are dropped in favour of a marker. The
serialized JSON text is never truncated, so the result always parses.

`bounded_payload(payload: Mapping[str, Any], policy: Optional[RedactionPolicy] = None, *, preserve: Sequence[str] = ()) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `payload` | `Mapping[str, Any]` |  | The payload mapping. |
| `policy` | `Optional[RedactionPolicy]` | `None` | The policy; the default is used when ``None``. |
| `preserve` | `Sequence[str]` | `()` | Keys that must survive shrinking, in priority order. Everything else is dropped before these are touched. |

Returns: `Dict[str, Any]` — A redacted, bounded, JSON-serializable dictionary.

## Function `is_denied_key`

Whether a key's value must be redacted.

`is_denied_key(key: Any, policy: Optional[RedactionPolicy] = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `Any` |  | The mapping key. |
| `policy` | `Optional[RedactionPolicy]` | `None` | The policy; the default is used when ``None``. |

Returns: `bool` — ``True`` when the normalized key contains a denied name.

## Function `normalize_key`

Normalize a mapping key for denied-name matching.

`normalize_key(key: Any) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `Any` |  | Any key, including a non-string one. |

Returns: `str` — The key lower-cased with punctuation and whitespace removed.

## Function `redact_arguments`

Redact a tool call's arguments for journal storage.

A convenience wrapper over :func:`redact_value` that always returns a
dictionary, so a journal payload's ``input`` field has one shape.

`redact_arguments(arguments: Mapping[str, Any], policy: Optional[RedactionPolicy] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `arguments` | `Mapping[str, Any]` |  | The call arguments. |
| `policy` | `Optional[RedactionPolicy]` | `None` | The policy; the default is used when ``None``. |

Returns: `Dict[str, Any]` — The redacted arguments.

## Function `redact_invocation`

Normalize with Stage 0, then redact, in that order.

`redact_invocation(invocation: ToolInvocation, policy: Optional[RedactionPolicy] = None) -> ToolInvocation`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `invocation` | `ToolInvocation` |  | The captured invocation. |
| `policy` | `Optional[RedactionPolicy]` | `None` | The policy; the default is used when ``None``. |

Returns: `ToolInvocation` — A new :class:`ToolInvocation` safe to persist. Never mutates the input.

## Function `redact_text`

Redact credentials embedded in free text, then bound its length.

Used for error messages and condensed tracebacks, which routinely
carry request headers.

This scans text for *credential shapes*, which is emphatically not
the same thing as parsing text to infer an outcome — that remains
forbidden and lives in :mod:`.adapters`.

`redact_text(text: Optional[str], policy: Optional[RedactionPolicy] = None) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `Optional[str]` |  | The text, or ``None``. |
| `policy` | `Optional[RedactionPolicy]` | `None` | The policy; the default is used when ``None``. |

Returns: `Optional[str]` — The redacted, bounded text, or ``None``.

## Function `redact_value`

Recursively redact and bound an arbitrary value.

`redact_value(value: Any, policy: Optional[RedactionPolicy] = None, *, _depth: int = 0) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `Any` |  | The value to sanitize. |
| `policy` | `Optional[RedactionPolicy]` | `None` | The policy; the default is used when ``None``. |
| `_depth` | `int` | `0` | Internal recursion depth. |

Returns: `Any` — A JSON-serializable structure with denied values replaced, bytes omitted, and depth/size bounds applied.

## Function `safe_key_component`

Render a value safe to embed in a storage or cache key.

Storage and cache keys must never contain credentials, and must never
contain a separator a component value could use to forge another
key's identity.

`safe_key_component(text: Any, *, max_chars: int = 64) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `Any` |  | The component value. |
| `max_chars` | `int` | `64` | Maximum characters retained. |

Returns: `str` — A bounded string of ``[a-z0-9_-]`` only. A value whose name or content is denied never reaches a key: callers pass the *name* func:`is_denied_key` first, and this function guarantees only that whatever it emits is inert.
