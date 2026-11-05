# parrot_tools.google.base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/google/base.py)

Base classes for Google Workspace tools.

## Alias `AbstractTool`

Re-exported from [`parrot_tools.abstract.AbstractTool`](ref:parrot_tools.abstract).

## Alias `AbstractToolArgsSchema`

Re-exported from [`parrot_tools.abstract.AbstractToolArgsSchema`](ref:parrot_tools.abstract).

## Class `GoogleAuthMode`

Authentication modes available for Google tools.

## Class `GoogleBaseTool`

Base class for Google Workspace tools leveraging :class:`GoogleClient`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `credentials` | `Optional[Union[str, Dict[str, Any], Path]]` | `None` |  |
| `default_auth_mode` | `str` | `GoogleAuthMode.SERVICE_ACCOUNT` |  |
| `scopes` | `Optional[Union[str, List[str]]]` | `None` |  |
| `user_creds_cache_file` | `Optional[Union[str, Path]]` | `None` |  |
| `open_browser` | `bool` | `True` |  |
| `login_callback` | `Optional[Callable[[str], Optional[bool]]]` | `None` |  |
| `interactive_login_kwargs` | `Optional[Dict[str, Any]]` | `None` |  |
| `interactive_timeout` | `int` | `300` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` |  |
| `description` | `str` |  |
| `args_schema` | `Type[BaseModel]` |  |
| `return_direct` | `bool` |  |

### Method `GoogleBaseTool.clear_client_cache`

Clear cached client instances.

`clear_client_cache() -> None`

## Class `GoogleToolArgsSchema`

Base schema for Google tool arguments.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `auth_mode` | `Optional[str]` |  |
| `scopes` | `Optional[Union[str, List[str]]]` |  |
