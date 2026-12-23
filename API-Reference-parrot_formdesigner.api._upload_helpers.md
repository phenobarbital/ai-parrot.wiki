# parrot_formdesigner.api._upload_helpers

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/api/_upload_helpers.py)

Shared streaming/auth helpers for upload handlers (FEAT-460).

Extracted from ``api/uploads.py`` so that both the REST upload handler
(``handle_rest_upload``) and the new file-upload handler
(``handle_file_upload``) share the same size-limited streaming and
auth-context extraction logic without importing one handler module from
the other.

## Alias `AuthContext`

Re-exported from [`parrot_formdesigner.services.auth_context.AuthContext`](API-Reference-parrot_formdesigner.services.auth_context).
