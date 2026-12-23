# parrot.auth.manifest

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/auth/manifest.py)

In-package YAML manifest loader for per-agent credential configuration.

Parses a ``credentials:`` block (inline or from a file) into a list of
:class:`~parrot.auth.credentials.ProviderCredentialConfig` entries, with
env-var substitution for option values.

Expected YAML shape
-------------------
.. code-block:: yaml

    credentials:
      - provider: workiq
        auth: obo
        options:
          scope: api://workiq.svc.cloud.microsoft/WorkIQAgent.Ask

      - provider: jira
        auth: oauth2

      - provider: fireflies
        auth: static_key
        options:
          capture_url: ${FIREFLIES_CAPTURE_URL}
          vault_key: fireflies:api_key

      - provider: myservice
        auth: mcp
        options:
          vault_key: myservice:token
          auth_url: https://myservice.example.com/auth

Environment variable substitution
----------------------------------
Option values of the form ``${VAR_NAME}`` are substituted with the value of
the corresponding environment variable.  ``${VAR_NAME:-default}`` syntax is
also supported (the part after ``:-`` is used when the variable is unset or
empty).  Missing variables (without a default) are silently expanded to an
empty string.

## Function `load_credentials_manifest`

Load credential provider configs from a YAML file.

`load_credentials_manifest(source: Union[str, Path], *, key: str = 'credentials') -> List[ProviderCredentialConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | `Union[str, Path]` |  | Absolute or relative path to the YAML manifest file. |
| `key` | `str` | `'credentials'` | Top-level YAML key that holds the list.  Defaults to ``"credentials"``. |

Returns: `List[ProviderCredentialConfig]` — Parsed list of :class:`ProviderCredentialConfig` entries. Returns an empty list if the file does not exist or the key is absent.

Raises:

- `ImportError` — If PyYAML is not installed.
- `ValueError` — If the YAML structure under *key* is not a list.

## Function `parse_credentials_block`

Parse a raw ``credentials:`` list (already parsed from YAML) into configs.

`parse_credentials_block(block: Optional[List[Dict[str, Any]]], *, expand_env: bool = True) -> List[ProviderCredentialConfig]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `block` | `Optional[List[Dict[str, Any]]]` |  | List of raw dicts (the value of the ``credentials:`` YAML key). ``None`` and empty list are accepted and return ``[]``. |
| `expand_env` | `bool` | `True` | When ``True`` (default), expand ``${VAR}`` / ``${VAR:-default}`` substitutions in option string values. |

Returns: `List[ProviderCredentialConfig]` — Parsed list of :class:`ProviderCredentialConfig`.

Raises:

- `ValueError` — If *block* is not a list.
