# parrot.auth.oauth2.paste

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/auth/oauth2/paste.py)

Parse a pasted OAuth redirect URL (moved from parrot_tools/jira_cli.py, FEAT-774 M6).

## Function `parse_pasted_redirect`

Extract (code, state|None) from a pasted redirect URL or bare code.

`parse_pasted_redirect(text: str) -> Tuple[str, Optional[str]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The pasted redirect URL, or a bare authorization code. |

Returns: `Tuple[str, Optional[str]]` — A tuple of the authorization code and the ``state`` parameter (None for a bare code or a URL without ``state``).

Raises:

- `click.ClickException` — If the redirect carries ``error=`` or no ``code``.
