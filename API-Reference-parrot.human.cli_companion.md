# parrot.human.cli_companion

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/human/cli_companion.py)

CLI Companion for Human-in-the-Loop.

A standalone process that connects to Redis, listens for pending
HITL interactions, and lets the human respond interactively.

Used when agents run as daemon/background services and cannot
access stdin directly. The companion acts as a "chat client"
for the HITL system.

Features:
- Shows all pending questions on startup
- Listens for new questions via Redis pub/sub
- Renders questions using Rich (same UI as CLIHumanChannel)
- Sends responses back through Redis queues

## Alias `CLIHumanChannel`

Re-exported from [`parrot.human.channels.cli.CLIHumanChannel`](API-Reference-parrot.human.channels.cli).

## Attribute `HAS_CLICK`

## Attribute `HAS_RICH`

## Class `HITLCompanion`

Interactive CLI companion for the HITL daemon channel.

Connects to Redis, pulls pending interactions, and lets
the human respond through a Rich-formatted terminal UI.

The companion is designed to run alongside (or separately from)
the agent process. Multiple companions can run for different
users simultaneously.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_id` | `str` |  |  |
| `redis_url` | `str` | `'redis://localhost:6379'` |  |
| `queue_prefix` | `str` | `'hitl:cli_queue'` |  |

### Method `HITLCompanion.run`

Main loop: process pending + listen for new interactions.

`run() -> None`

### Method `HITLCompanion.shutdown`

Clean shutdown.

`shutdown() -> None`

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `HumanResponse`

Re-exported from [`parrot.human.models.HumanResponse`](API-Reference-parrot.human.models).

## Function `main`

CLI entry point.

`main() -> None`
