# parrot_tools.hooba.settings

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/hooba/settings.py)

Hooba configuration from the environment (FEAT-602 M2).

## Class `HoobaSettings`

Connection and account settings for api.hooba.com.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` | `'https://api.hooba.com'` |  |
| `account_id` | `int` |  |  |
| `member_id` | `Optional[int]` | `None` |  |
| `user_id` | `Optional[int]` | `None` |  |
| `subscription_id` | `Optional[int]` | `None` |  |
| `language` | `str` | `'es'` |  |
| `origin` | `str` | `'https://app.hooba.com'` |  |
| `catalog_dir` | `Optional[str]` | `None` |  |
| `spec_path` | `Optional[str]` | `None` |  |
| `include_tags` | `Optional[list[str]]` | `None` |  |
| `credential_provider` | `str` | `'hooba'` |  |
| `credential_user_id` | `str` | `'hooba'` |  |

### Method `HoobaSettings.from_env`

Build settings from ``HOOBA_*`` variables (default ``os.environ``).

`from_env(env: Optional[Mapping[str, str]] = None) -> 'HoobaSettings'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Optional[Mapping[str, str]]` | `None` |  |

Returns: `'HoobaSettings'`

Raises:

- `ValueError` — ``HOOBA_ACCOUNT_ID`` is missing or not an integer (message names the variable).

### Method `HoobaSettings.default_headers`

Headers every Hooba API call carries (captured from the web app).

`default_headers() -> Dict[str, str]`

Returns: `Dict[str, str]`
