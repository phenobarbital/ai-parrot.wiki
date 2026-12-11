# parrot_tools.shell_tool.security

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/shell_tool/security.py)

ShellTool Security — re-export shim (FEAT-252).

The generic security engine (``CommandSanitizer`` / ``SecurityPolicy`` /
``SecurityLevel`` / ``ValidationResult`` / ``CommandVerdict`` /
``CommandRule`` / ``CommandSecurityError``) has been relocated into core
``parrot.security.command_sanitizer`` so that ``PythonCodeSanitizer`` and
``OutputScrubber`` can depend on it without creating an upward import.

All public names are re-exported verbatim here so every existing import of
the form ``from parrot_tools.shell_tool.security import ...`` keeps working
without any change at the call-site.

## Alias `CommandRule`

Re-exported from `parrot.security.command_sanitizer.CommandRule`.

## Alias `CommandSanitizer`

Re-exported from `parrot.security.command_sanitizer.CommandSanitizer`.

## Alias `CommandSecurityError`

Re-exported from `parrot.security.command_sanitizer.CommandSecurityError`.

## Alias `CommandVerdict`

Re-exported from `parrot.security.command_sanitizer.CommandVerdict`.

## Class `SecureShellMixin`

Mixin that adds security validation to ShellTool via composition.

Provides these public methods:

- ``set_security_policy(policy)`` — attach a ``SecurityPolicy``; creates
  a ``CommandSanitizer`` internally.
- ``validate_command(command, cwd=None)`` — return a ``ValidationResult``.
- ``assert_command_safe(command, cwd=None)`` — raise ``CommandSecurityError``
  if the command is denied or requires review.
- ``confine_work_dir(work_dir, base=None)`` — the working directory a
  command must run in; under a ``sandbox_dir`` it must lie inside it.
- ``assert_env_safe(env)`` — under a ``sandbox_dir``, refuse environment
  overrides outside ``allowed_env_keys`` / ``allowed_env_prefixes``.

Backward-compatible design: if no policy has been set (``_sanitizer`` is
``None``), ``validate_command`` returns ALLOWED for every command, matching
the old no-security behaviour. ``confine_work_dir`` and ``assert_env_safe``
change nothing unless the policy sets ``sandbox_dir``.

The environment allowlist holds only variables that never make a program
load code or read configuration from a caller-chosen path. ``HOME`` (the
``/bin/sh -lc`` login shell sources ``$HOME/.profile``), ``PATH``, ``LD_*``,
``BASH_ENV``, ``PYTHONPATH``, ``GIT_*`` and similar would let the caller run
code the sanitizer never sees. The value of an allowed key may not name a
file either: libc reads ``TZ=:/path`` and ``TZ=/path`` as a zone file, and
under PERMISSIVE a value such as ``CI=/etc/passwd`` reaches a ``"$CI"``
argument the path check never expands. So ``TZ`` must stay below the
system zoneinfo directory (no absolute path, no ``..``) and every other
value must contain no ``/`` and not be ``..``. Extend the allowlist on a
subclass when a deployment needs more keys; if such a key must carry a
path or URL, override ``env_value_allowed`` for that key too.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `allowed_env_keys` | `FrozenSet[str]` |  |
| `allowed_env_prefixes` | `Tuple[str, ...]` |  |

### Method `SecureShellMixin.set_security_policy`

Attach a security policy, replacing any previously set policy.

`set_security_policy(policy: SecurityPolicy) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `SecurityPolicy` |  | The ``SecurityPolicy`` to enforce on subsequent calls. |

### Method `SecureShellMixin.env_assignment_allowed`

Tell whether a ``NAME=value`` assignment in a command string may stand.

The sanitizer asks this under a ``sandbox_dir`` for a leading assignment
(``LC_ALL=C sort f``), an ``env`` operand and an ``export``-style
argument, so the command string obeys the same allowlist as the ``env``
argument (``allowed_env_keys``, ``allowed_env_prefixes`` and
``env_value_allowed``).

`env_assignment_allowed(key: str, value: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | The variable name. |
| `value` | `str` |  | The value, after quote removal. |

Returns: `bool` — ``True`` when the key is allowlisted and the value is acceptable.

### Method `SecureShellMixin.validate_command`

Validate a command string against the active security policy.

If no policy has been set, every command is ALLOWED (backward compat).

`validate_command(command: str, cwd: Optional[str] = None) -> ValidationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | The raw command string to validate. |
| `cwd` | `Optional[str]` | `None` | The directory the command will run in (see ``CommandSanitizer.validate``). ``None`` means the sandbox root. |

Returns: `ValidationResult` — A ``ValidationResult`` with the verdict, reasons, and risk score.

### Method `SecureShellMixin.confine_work_dir`

Return the working directory a command must run in.

Without a ``sandbox_dir`` this keeps the historical behaviour: the
tool-level directory (``base is None``) is resolved against the process
working directory, as ``ShellToolArgs`` used to do, and a per-command or
per-step directory is ``work_dir or base`` unresolved; with neither, the
process working directory. With a ``sandbox_dir``, a relative
``work_dir`` is joined to ``base`` (or to the sandbox when ``base`` is
``None``), the result is checked with ``CommandSanitizer.validate_path``
and returned resolved, so the check and the subprocess use the same
directory.

`confine_work_dir(work_dir: Optional[str], base: Optional[str] = None) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `work_dir` | `Optional[str]` |  | The requested working directory, or ``None``. |
| `base` | `Optional[str]` | `None` | The directory a relative ``work_dir`` is relative to, and the default when ``work_dir`` is empty. Must already be confined. |

Returns: `str` — The working directory to pass to the subprocess.

Raises:

- `CommandSecurityError` — If the directory resolves outside the sandbox
or matches a dangerous path pattern.

### Method `SecureShellMixin.env_value_allowed`

Tell whether an allowlisted environment variable may take ``value``.

Override this on a subclass for an added key whose value is legitimately
a path or URL, and defer to ``super()`` for every other key.

`env_value_allowed(key: str, value: object) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | The environment variable name (already on the allowlist). |
| `value` | `object` |  | The value the caller wants to set. |

Returns: `bool` — ``False`` when the value could name a file (see ``_env_value_names_path``).

### Method `SecureShellMixin.assert_env_safe`

Refuse environment overrides outside the allowlist under a sandbox.

Does nothing without a ``sandbox_dir`` policy.

`assert_env_safe(env: Optional[Dict[str, str]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env` | `Optional[Dict[str, str]]` |  | The environment variables the caller wants to add or override. |

Raises:

- `CommandSecurityError` — If any key is neither in ``allowed_env_keys``
nor starts with one of ``allowed_env_prefixes``, or if the value
of an allowed key is refused by ``env_value_allowed``.

### Method `SecureShellMixin.assert_command_safe`

Validate and raise if the command is denied or needs review.

``NEEDS_REVIEW`` is treated as ``DENIED`` in automated contexts
(per Open Q1 resolution in FEAT-038 spec).

`assert_command_safe(command: str, cwd: Optional[str] = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | The raw command string to validate. |
| `cwd` | `Optional[str]` | `None` | The directory the command will run in (see ``validate_command``). |

Raises:

- `CommandSecurityError` — If the command verdict is DENIED or
NEEDS_REVIEW.

## Alias `SecurityLevel`

Re-exported from `parrot.security.command_sanitizer.SecurityLevel`.

## Alias `SecurityPolicy`

Re-exported from `parrot.security.command_sanitizer.SecurityPolicy`.

## Alias `ValidationResult`

Re-exported from `parrot.security.command_sanitizer.ValidationResult`.
