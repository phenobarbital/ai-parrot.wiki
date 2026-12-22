# parrot.autonomous.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-server/src/parrot/autonomous/cli.py)

CLI commands for AutonomousOrchestrator deployment.

## Function `autonomous`

Manage AutonomousOrchestrator agents.

`autonomous() -> None`

## Function `create`

Generate a sample AutonomousOrchestrator agent script.

Example:

    parrot autonomous create --agent ./my_agent.py

`create(agent: str, force: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `force` | `bool` |  |  |

## Function `install`

Generate gunicorn, supervisord, and systemd configs for an agent.

Example:

    parrot autonomous install --agent ./my_agent.py --bind 0.0.0.0:8080

With service registration:

    parrot autonomous install --agent ./my_agent.py --enable-service

`install(agent: str, name: str | None, bind: str, workers: int | None, venv: str | None, enable_service: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent` | `str` |  |  |
| `name` | `str \| None` |  |  |
| `bind` | `str` |  |  |
| `workers` | `int \| None` |  |  |
| `venv` | `str \| None` |  |  |
| `enable_service` | `bool` |  |  |
