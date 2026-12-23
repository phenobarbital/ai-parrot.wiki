# parrot.security.command_sanitizer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/security/command_sanitizer.py)

Command Sanitizer — Shared Security Engine (FEAT-252).

Relocated from ``parrot_tools.shell_tool.security`` into core so that both
``shell_tool`` (via re-export shim) and the new ``PythonCodeSanitizer`` /
``OutputScrubber`` can depend on it without requiring core to import
``parrot_tools``.

Layers (when used via CommandSanitizer.validate):
    0. Basic sanity (empty, length)
    1. Parse & extract base command
    2. Dangerous pattern detection (metacharacters, injection vectors)
    3. Command allow/deny list enforcement by SecurityLevel
    4. Per-command argument restrictions (CommandRule)
    5. Path traversal / sandbox enforcement
    6. Custom denied patterns

Note: ``SecureShellMixin`` is kept in ``parrot_tools.shell_tool.security``
because it is shell-specific.  The generic primitives here are intentionally
stdlib-only (logging, os, re, shlex, glob, dataclasses, enum, pathlib, typing).

## Class `CommandRule`

Per-command security rule for argument-level restrictions.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |
| `allowed_args` | `Optional[Set[str]]` | `None` |  |
| `denied_args` | `Set[str]` | `set()` |  |
| `denied_patterns` | `List[str]` | `list()` |  |
| `max_args` | `Optional[int]` | `None` |  |
| `require_absolute_path` | `bool` | `False` |  |
| `sandbox_paths` | `Optional[List[str]]` | `None` |  |
| `allow_pipe` | `bool` | `False` |  |
| `allow_redirect` | `bool` | `False` |  |
| `risk_base` | `float` | `0.0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | The command this rule applies to (e.g. "curl", "find"). |
| `allowed_args` | `Optional[Set[str]]` | `None` | If set, only these flags/subcommands are permitted. |
| `denied_args` | `Set[str]` | `field(default_factory=set)` | These flags are always denied regardless of context. |
| `denied_patterns` | `List[str]` | `field(default_factory=list)` | Regex patterns applied to the full command string. Any match denies the command. |
| `max_args` | `Optional[int]` | `None` | Maximum number of arguments (excluding the command itself). |
| `require_absolute_path` | `bool` | `False` | If True, path arguments must be absolute. |
| `sandbox_paths` | `Optional[List[str]]` | `None` | If set, path arguments must be under one of these dirs. Inherits global sandbox_dir if None. |
| `allow_pipe` | `bool` | `False` | Allow this command to appear in pipe chains. |
| `allow_redirect` | `bool` | `False` | Allow output redirection for this command. |
| `risk_base` | `float` | `0.0` | Base risk score contribution (0.0–1.0) added when this command is used. Individual violations add on top of this. |

## Class `CommandSanitizer`

Multi-layered command sanitizer for shell / agent tool integration.

Runs a 6-layer validation pipeline to check a command string against the
configured ``SecurityPolicy`` before it reaches the subprocess.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `policy` | `SecurityPolicy` |  | The security policy governing validation behaviour. |
| `env_assignment_allowed` | `Optional[Callable[[str, str], bool]]` | `None` | Under a ``sandbox_dir``, decides whether a ``NAME=value`` assignment written in the command string (a leading assignment, an ``env`` operand, an ``export`` argument) may stand. ``SecureShellMixin`` passes its environment allowlist. ``None`` refuses every assignment under a ``sandbox_dir``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `sandbox_root` | `Optional[Path]` | The ``sandbox_dir`` resolved when the sanitizer was built, or ``None``.  A relative ``sandbox_dir`` is pinned to the working directory of that moment, so a later ``chdir`` does not move the sandbox. |

### Method `CommandSanitizer.validate`

Validate a command string through all 6 security layers.

`validate(command: str, cwd: Optional[str] = None) -> ValidationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | The raw command string to validate. |
| `cwd` | `Optional[str]` | `None` | The directory the command will run in. Used only with a ``sandbox_dir``: it must resolve inside the sandbox (a relative ``cwd`` is taken relative to ``sandbox_dir``), and relative path arguments are resolved against it instead of ``sandbox_dir``. ``None`` keeps the sandbox root as the base. |

Returns: `ValidationResult` — A ``ValidationResult`` with the verdict, reasons, and risk score.

### Method `CommandSanitizer.validate_batch`

Validate multiple commands, returning one result per command.

`validate_batch(commands: List[str]) -> List[ValidationResult]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `commands` | `List[str]` |  | List of raw command strings to validate. |

Returns: `List[ValidationResult]` — List of ``ValidationResult`` in the same order as ``commands``.

### Method `CommandSanitizer.validate_path`

Validate a filesystem path against sandbox and dangerous path patterns.

Lightweight check for file-oriented actions (``WriteFile``, ``ReadFile``,
etc.) that receive a path string rather than a full command string.

`validate_path(path: str) -> ValidationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  | The filesystem path to validate. |

Returns: `ValidationResult` — A ``ValidationResult`` with the verdict and any triggered reasons.

## Class `CommandSecurityError`

Raised when a command fails security validation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `str` |  | Human-readable description of the denial. |
| `result` | `ValidationResult` |  | The ValidationResult that caused the error. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `result` |  | The ValidationResult that triggered the denial. |

## Class `CommandVerdict`

Result of command validation.

## Class `SecurityLevel`

Security policy levels.

## Class `SecurityPolicy`

Configurable security policy for command execution.

Three preset factory methods are available covering the most common
use cases. For fine-grained control, instantiate directly and set
individual fields.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `level` | `SecurityLevel` | `SecurityLevel.MODERATE` |  |
| `allowed_commands` | `Set[str]` | `set()` |  |
| `denied_commands` | `Set[str]` | `(lambda: _DEFAULT_DENIED_COMMANDS.copy())()` |  |
| `command_rules` | `Dict[str, CommandRule]` | `_default_command_rules()` |  |
| `sandbox_dir` | `Optional[str]` | `None` |  |
| `max_command_length` | `int` | `4096` |  |
| `max_output_bytes` | `int` | `1048576` |  |
| `max_stderr_bytes` | `int` | `262144` |  |
| `allow_shell_operators` | `bool` | `False` |  |
| `allow_chaining` | `bool` | `False` |  |
| `allow_env_expansion` | `bool` | `False` |  |
| `allow_command_substitution` | `bool` | `False` |  |
| `allow_glob` | `bool` | `True` |  |
| `denied_patterns` | `List[str]` | `list()` |  |
| `audit_log` | `bool` | `True` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `level` | `SecurityLevel` | `SecurityLevel.MODERATE` | The broad security level governing default allow/deny behaviour. |
| `allowed_commands` | `Set[str]` | `field(default_factory=set)` | Commands explicitly permitted. In RESTRICTIVE mode only these commands may run. In MODERATE mode these are merged with the safe defaults. |
| `denied_commands` | `Set[str]` | `field(default_factory=lambda: _DEFAULT_DENIED_COMMANDS.copy())` | Commands explicitly denied regardless of level. |
| `command_rules` | `Dict[str, CommandRule]` | `field(default_factory=_default_command_rules)` | Per-command argument restrictions keyed by command name. |
| `sandbox_dir` | `Optional[str]` | `None` | If set, all path arguments must resolve under this directory. This is a check of the command's words, not a containment boundary: a program that is allowed to run code (an interpreter, a PERMISSIVE policy) reaches every file the process can. Under a ``sandbox_dir`` a program inside the sandbox cannot run, and ``moderate()`` leaves the interpreters out of its defaults. |
| `max_command_length` | `int` | `4096` | Maximum number of characters in a single command. |
| `max_output_bytes` | `int` | `1048576` | Maximum stdout bytes collected before truncation. |
| `max_stderr_bytes` | `int` | `262144` | Maximum stderr bytes collected before truncation. |
| `allow_shell_operators` | `bool` | `False` | Allow pipe (\|) and output redirect (>, >>). |
| `allow_chaining` | `bool` | `False` | Allow command chaining (;, &&, \|\|). |
| `allow_env_expansion` | `bool` | `False` | Allow environment variable expansion ($VAR, ${VAR}). |
| `allow_command_substitution` | `bool` | `False` | Allow $(...) and backtick substitution. |
| `allow_glob` | `bool` | `True` | Allow glob patterns (*, ?, [...]). |
| `denied_patterns` | `List[str]` | `field(default_factory=list)` | Extra regex patterns applied to every command string. |
| `audit_log` | `bool` | `True` | Log all validation decisions at WARNING level when denied. |

### Method `SecurityPolicy.restrictive`

Create a restrictive policy — only explicitly allowed commands run.

This is the recommended default for AI agent tools where the set of
permitted operations is known in advance.

`restrictive(allowed_commands: Optional[Set[str]] = None, sandbox_dir: Optional[str] = None, command_rules: Optional[Dict[str, CommandRule]] = None) -> 'SecurityPolicy'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed_commands` | `Optional[Set[str]]` | `None` | Exact set of commands the agent may execute. |
| `sandbox_dir` | `Optional[str]` | `None` | All path arguments must resolve under this directory. |
| `command_rules` | `Optional[Dict[str, CommandRule]]` | `None` | Per-command argument rules, used as given. ``None`` carries the default rule (``_default_command_rules``) of each allowed command, without its ``risk_base``: the allowlist already decides that the command may run, while the rule still refuses the arguments that make it run something else (``find -exec``, ``rm -rf``). |

Returns: `'SecurityPolicy'` — A SecurityPolicy configured for maximum restriction.

### Method `SecurityPolicy.moderate`

Create a moderate policy — safe defaults plus user-specified commands.

Pipes are permitted but chaining (;, &&, ||) and variable/command
expansion are blocked. Per-command argument rules apply.

`moderate(allowed_commands: Optional[Set[str]] = None, sandbox_dir: Optional[str] = None) -> 'SecurityPolicy'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed_commands` | `Optional[Set[str]]` | `None` | Additional commands to permit on top of the built-in safe defaults. Merged with ``_MODERATE_SAFE_DEFAULTS``. |
| `sandbox_dir` | `Optional[str]` | `None` | All path arguments must resolve under this directory. With one, the interpreters (``python``, ``python3``, ``pip``, ``node``, ``npm``) leave the defaults: their code reaches files the argument checks never see. List them in ``allowed_commands`` to allow them anyway. |

Returns: `'SecurityPolicy'` — A SecurityPolicy configured for moderate restriction.

### Method `SecurityPolicy.permissive`

Create a permissive policy — everything allowed except denied commands.

Chaining and environment variable expansion are permitted. Command
substitution remains blocked. Use only in trusted environments: a
denylist is not a containment boundary.

`permissive(denied_commands: Optional[Set[str]] = None, sandbox_dir: Optional[str] = None) -> 'SecurityPolicy'`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `denied_commands` | `Optional[Set[str]]` | `None` | Commands to deny. Defaults to ``_DEFAULT_DENIED_COMMANDS``. |
| `sandbox_dir` | `Optional[str]` | `None` | All path arguments must resolve under this directory. With one, ``_SANDBOX_PERMISSIVE_DENIED`` is denied too (the Python and JavaScript interpreters and package runners, the build runners, ``rg``, ``fd``, ``man``, ``ag``, ``ack``, the vi family and ``ed``), a custom ``denied_commands`` set included; that set is copied, never changed. A caller that needs one of them under a sandbox builds its ``SecurityPolicy`` itself. |

Returns: `'SecurityPolicy'` — A SecurityPolicy configured for minimal restriction.

## Class `ValidationResult`

Immutable result of command validation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verdict` | `CommandVerdict` |  |  |
| `command` | `str` |  |  |
| `reasons` | `Tuple[str, ...]` | `()` |  |
| `sanitized_command` | `Optional[str]` | `None` |  |
| `risk_score` | `float` | `0.0` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `verdict` | `CommandVerdict` |  | Final decision for the command. |
| `command` | `str` |  | The original command string that was validated. |
| `reasons` | `Tuple[str, ...]` | `()` | Tuple of human-readable reasons for the verdict. |
| `sanitized_command` | `Optional[str]` | `None` | Optional cleaned version of the command (reserved for future use). |
| `risk_score` | `float` | `0.0` | Aggregate risk score in range [0.0, 1.0]. 0.0 = completely safe, 1.0 = critical danger. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `is_allowed` | `bool` | Return True if the command is allowed to execute. |
| `is_denied` | `bool` | Return True if the command was denied. |

## Function `command_programs`

Return the programs the simple commands of a command line run, launchers looked through.

An executor reads it to tell whether a command it is about to run starts
git (``git log | head``, ``timeout 5 git status``, ``env git diff``).

`command_programs(command: str) -> FrozenSet[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `str` |  | The raw command string. |

Returns: `FrozenSet[str]` — The program basenames.

Raises:

- `ValueError` — When the line cannot be split into simple commands with
certainty; a caller must then assume any program runs.

## Function `git_config_problem`

Tell whether a repository config names a program git would run, from ``git config --list``.

``listing`` is the output of ``git config --list --show-scope --includes -z``
(``scope NUL key LF value NUL`` per entry; ``key NUL`` for a key without a
value). Entries of the ``command`` scope (an executor's own
``GIT_CONFIG_KEY_<n>`` settings) are ignored. Refused, with a non-empty
value: ``diff.external``, ``diff.<driver>.command``/``textconv``,
``filter.<driver>.clean``/``smudge``/``process``, ``merge.<driver>.driver``,
and a ``submodule.<name>.update`` starting with ``!``.

`git_config_problem(listing: bytes) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `listing` | `bytes` |  | The raw output. |

Returns: `Optional[str]` — The reason string, or ``None``. A listing that cannot be read is refused.

## Function `sandbox_git_environment`

Return the environment variables git must run with under a ``sandbox_dir``.

Commands under a ``sandbox_dir`` may write a repository's ``.git``
directory without naming it, so its config is untrusted. These variables
keep git from running the programs a config file names: hooks,
``core.fsmonitor``, pagers, editors, credential helpers, signing programs,
``core.alternateRefsCommand`` and the ``ext``, ``file`` and ``git``
transports. An executor that runs commands under a ``sandbox_dir`` must
add them to every command's environment, after the variables a caller
supplied. They do not cover ``diff.external`` (an empty value makes every
``git diff`` fail), ``filter``/``diff``/``merge`` drivers selected by
``.gitattributes`` or ``core.worktree``: the executor reads the repository
right before git runs instead (``git_config_problem``).

`sandbox_git_environment() -> Dict[str, str]`

Returns: `Dict[str, str]` — A new dict of variable names and values.

## Function `secure_pager_environment`

Return the environment variables every command must run with when a sanitizer checks it.

``less`` reads commands from its terminal, ``!cmd`` and ``|cmd``
included, and an executor that writes a command's input to a PTY lets
that input reach it. In secure mode (``LESSSECURE=1``) ``less`` runs no
command, pipe or editor and opens no log file. An executor must add these
variables after the ones a caller supplied, at every security level; the
sanitizer refuses ``env -u`` of them, and refuses assigning them.

`secure_pager_environment() -> Dict[str, str]`

Returns: `Dict[str, str]` — A new dict of variable names and values.
