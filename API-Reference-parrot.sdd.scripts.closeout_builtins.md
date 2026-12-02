# parrot.sdd.scripts.closeout_builtins

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/sdd/scripts/closeout_builtins.py)

Builtin closeout-hook actions for /sdd-done (FEAT-764).

## Attribute `BUILTINS`

Type: `dict[str, BuiltinFn]`

## Attribute `BuiltinFn`

## Alias `Defaulting`

Re-exported from [`parrot.sdd.scripts.closeout_hooks_config.Defaulting`](API-Reference-parrot.sdd.scripts.closeout_hooks_config).

## Alias `HookContext`

Re-exported from [`parrot.sdd.scripts.closeout_hooks_config.HookContext`](API-Reference-parrot.sdd.scripts.closeout_hooks_config).

## Alias `HookKind`

Re-exported from [`parrot.sdd.scripts.closeout_hooks_config.HookKind`](API-Reference-parrot.sdd.scripts.closeout_hooks_config).

## Alias `HookResult`

Re-exported from [`parrot.sdd.scripts.closeout_hooks_config.HookResult`](API-Reference-parrot.sdd.scripts.closeout_hooks_config).

## Alias `HookSpec`

Re-exported from [`parrot.sdd.scripts.closeout_hooks_config.HookSpec`](API-Reference-parrot.sdd.scripts.closeout_hooks_config).

## Alias `PUSH_PROVIDERS`

Re-exported from [`parrot.sdd.scripts.closeout_hooks_config.PUSH_PROVIDERS`](API-Reference-parrot.sdd.scripts.closeout_hooks_config).

## Function `jira_transition`

Transition the spec-linked Jira ticket; skipped when the spec has none.

`jira_transition(hook: HookSpec, ctx: HookContext, artifact_dir: Path) -> HookResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hook` | `HookSpec` |  |  |
| `ctx` | `HookContext` |  |  |
| `artifact_dir` | `Path` |  |  |

Returns: `HookResult`

## Function `push_send`

Send a push notification through the configured provider (default ntfy).

`push_send(hook: HookSpec, ctx: HookContext, artifact_dir: Path) -> HookResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hook` | `HookSpec` |  |  |
| `ctx` | `HookContext` |  |  |
| `artifact_dir` | `Path` |  |  |

Returns: `HookResult`

## Function `run_builtin`

Run ``hook.builtin``; any unexpected exception becomes a ``fail`` result, never a crash.

`run_builtin(hook: HookSpec, ctx: HookContext, artifact_dir: Path) -> HookResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hook` | `HookSpec` |  |  |
| `ctx` | `HookContext` |  |  |
| `artifact_dir` | `Path` |  |  |

Returns: `HookResult`

## Function `telegram_send`

Send a Telegram message via the Bot API.

`telegram_send(hook: HookSpec, ctx: HookContext, artifact_dir: Path) -> HookResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hook` | `HookSpec` |  |  |
| `ctx` | `HookContext` |  |  |
| `artifact_dir` | `Path` |  |  |

Returns: `HookResult`

## Function `webhook_post`

POST the JSON context to a URL taken from an env var.

`webhook_post(hook: HookSpec, ctx: HookContext, artifact_dir: Path) -> HookResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `hook` | `HookSpec` |  |  |
| `ctx` | `HookContext` |  |  |
| `artifact_dir` | `Path` |  |  |

Returns: `HookResult`
