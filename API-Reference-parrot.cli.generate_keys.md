# parrot.cli.generate_keys

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/cli/generate_keys.py)

Generate cryptographic API keys and HMAC secrets for AI-Parrot services.

## Attribute `DEFAULT_API_KEY_BYTES`

## Attribute `DEFAULT_HMAC_BYTES`

## Function `generate_keys`

Generate an API key and HMAC secret for a service.


Examples:
  parrot generate-keys
  parrot generate-keys --prefix MYAPP
  parrot generate-keys --write .env
  parrot generate-keys --prefix WEBHOOK --hmac-bytes 64 --write .env

`generate_keys(prefix: str, api_key_bytes: int, hmac_bytes: int, env_file: str | None, force: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `prefix` | `str` |  |  |
| `api_key_bytes` | `int` |  |  |
| `hmac_bytes` | `int` |  |  |
| `env_file` | `str \| None` |  |  |
| `force` | `bool` |  |  |
