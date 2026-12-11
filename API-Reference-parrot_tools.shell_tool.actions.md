# parrot_tools.shell_tool.actions

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/shell_tool/actions.py)

## Alias `ActionResult`

Re-exported from [`parrot_tools.shell_tool.models.ActionResult`](API-Reference-parrot_tools.shell_tool.models).

## Alias `BaseAction`

Re-exported from [`parrot_tools.shell_tool.models.BaseAction`](API-Reference-parrot_tools.shell_tool.models).

## Class `CheckExists`

Check if a file/directory exists.

## Class `CopyFile`

Copy a file or directory.
- If source is a directory, set recursive=True to copy its tree.
- overwrite=True will replace an existing destination.
- make_dirs=True will create the destination parent directory.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  |  |
| `dest` | `str` |  |  |
| `recursive` | `bool` | `False` |  |
| `overwrite` | `bool` | `True` |  |
| `make_dirs` | `bool` | `True` |  |
| `work_dir` | `Optional[str]` | `None` |  |
| `ignore_errors` | `Optional[bool]` | `None` |  |
| `sanitizer` | `Optional[Any]` | `None` |  |

## Class `DeleteFile`

Deletes a file or directory (with optional recursion).
Options:
  - recursive: remove directories recursively
  - missing_ok: do not error if path does not exist

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `recursive` | `bool` | `False` |  |
| `missing_ok` | `bool` | `True` |  |
| `work_dir` | `Optional[str]` | `None` |  |
| `ignore_errors` | `Optional[bool]` | `None` |  |
| `sanitizer` | `Optional[Any]` | `None` |  |

## Class `ExecFile`

Execute a file/script via /bin/sh {file_or_cmd}.

## Class `ListFiles`

List files in a directory, optionally with flags/args.

## Class `MoveFile`

Move/rename a file or directory.
- recursive flag is accepted for parity (moving dirs is allowed by default).
- overwrite=True will replace an existing destination.
- make_dirs=True will create the destination parent directory.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `str` |  |  |
| `dest` | `str` |  |  |
| `recursive` | `bool` | `True` |  |
| `overwrite` | `bool` | `True` |  |
| `make_dirs` | `bool` | `True` |  |
| `work_dir` | `Optional[str]` | `None` |  |
| `ignore_errors` | `Optional[bool]` | `None` |  |
| `sanitizer` | `Optional[Any]` | `None` |  |

## Class `ReadFile`

Read a file's content, with optional max bytes and encoding.

## Class `RunCommand`

Run a shell command via ``/bin/sh -lc 'command'``.

Under a ``sandbox_dir`` the shell is ``/bin/sh -c``: a login shell sources
``/etc/profile`` and ``$HOME/.profile``, code the sanitizer never sees.
There, while ``run()`` holds the sandbox's lock, the command is checked again,
and a command that runs git first gets the repository check
(``_git_preflight_problem``).

## Class `WriteFile`

Writes text content to a file relative to work_dir.
Options:
  - append: append instead of overwrite
  - make_dirs: create parent dirs
  - encoding: text encoding

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |
| `content` | `str` |  |  |
| `encoding` | `str` | `'utf-8'` |  |
| `append` | `bool` | `False` |  |
| `make_dirs` | `bool` | `True` |  |
| `overwrite` | `bool` | `True` |  |
| `work_dir` | `Optional[str]` | `None` |  |
| `ignore_errors` | `Optional[bool]` | `None` |  |
| `sanitizer` | `Optional[Any]` | `None` |  |
