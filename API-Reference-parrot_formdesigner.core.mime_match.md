# parrot_formdesigner.core.mime_match

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/parrot-formdesigner/src/parrot_formdesigner/core/mime_match.py)

One MIME matcher for every upload gate in the form API.

``FieldConstraints.allowed_mime_types`` holds what the Form Designer's presets
write, and **those presets are wildcards**: "Images only" writes ``image/*``
and "Images or PDF" writes ``image/*`` plus ``application/pdf``. An exact
membership test (``content_type not in allowed_mimes``) rejects every real
file against one, because a picked photo arrives as ``image/jpeg`` and nothing
is ever literally ``image/*``.

That is exactly what the three upload gates did, so a field configured with
either of those two presets refused every file with a 415 — while the client
had already accepted it, since navigator-svelte's own matcher
(``domain/mime-match.ts``) understands the wildcard. The two ends disagreed
about what the field accepts, and the one the author configured through the
UI was the one that could never work.

Kept as a module rather than a local helper for the same reason the frontend
extracted its own: there are several call sites, and the last time each wrote
its own check they all wrote the same bug.

The name mirrors the frontend's ``fileTypeAllowed``, whose semantics this
shares — an empty allow-list means "no restriction" and returns ``True``. It is
deliberately NOT called ``mimeMatches``/``mime_matches``: the TS function with
that name returns ``False`` for an empty list, and a reader who assumed the two
matched would get the empty case backwards.

## Function `file_type_allowed`

Does this file satisfy any of the allowed patterns?

Three pattern shapes are accepted, matching what the Form Designer can
write and what ``domain/mime-match.ts`` accepts on the client:

* an exact type — ``image/png``
* a wildcard — ``image/*``
* a bare extension — ``.heic``. Matched on the file NAME, whatever content
  type came with it: the case it exists for is a browser that reports no
  usable type, but an author who allows an extension is allowing that
  format, so a file that also declares a real type is not refused for it.

`file_type_allowed(allowed_mime_types: list[str] | None, mime_type: str | None, file_name: str | None = None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed_mime_types` | `list[str] \| None` |  | The configured patterns. ``None`` or empty means no restriction, and returns ``True`` — the caller does not have to remember which way an empty list goes. |
| `mime_type` | `str \| None` |  | The file's reported content type, if any. |
| `file_name` | `str \| None` | `None` | The file's name, used only for a bare-extension pattern. |

Returns: `bool` — ``True`` when the file is allowed.
