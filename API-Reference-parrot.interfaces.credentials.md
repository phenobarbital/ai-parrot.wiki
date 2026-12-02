# parrot.interfaces.credentials

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/credentials.py)

## Class `CredentialsInterface`

Abstract Base Class for handling credentials and environment variables.
This class provides methods to process and validate credentials, as well as
retrieve values from environment variables or configuration files.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` |  | `()` |  |
| `**kwargs` |  | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `credentials` | `dict` |  |

### Method `CredentialsInterface.get_env_value`

Retrieves a value from the environment variables or the configuration.

:param key: The key for the environment variable.
:param default: The default value to return if the key is not found.
:return: The value of the environment variable or the default value.

`get_env_value(key, default: str = None, expected_type: object = None)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` |  |  |  |
| `default` | `str` | `None` |  |
| `expected_type` | `object` | `None` |  |

### Method `CredentialsInterface.processing_credentials`

`processing_credentials()`

## Attribute `P`

## Attribute `T`

## Attribute `valid_types`
