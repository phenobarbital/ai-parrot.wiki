# parrot.core.hooks.imap

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/core/hooks/imap.py)

IMAP watchdog hook — async email monitoring with optional tagged filtering.

## Class `IMAPWatchdogHook`

Monitors an IMAP mailbox for new emails using aioimaplib.

Supports basic auth and XOAUTH2.  Optional tagged-email filtering
(plus-addressing) when ``config.tag`` is set.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `IMAPHookConfig` |  |  |
| `**kwargs` |  | `{}` |  |

### Method `IMAPWatchdogHook.start`

`start() -> None`

### Method `IMAPWatchdogHook.stop`

`stop() -> None`
