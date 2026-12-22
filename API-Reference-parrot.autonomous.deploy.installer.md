# parrot.autonomous.deploy.installer

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-server/src/parrot/autonomous/deploy/installer.py)

Generates deployment configs for AutonomousOrchestrator agents.

## Class `AgentInstaller`

Generates gunicorn, supervisord, and systemd configs for an agent.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `agent_path` | `Path` |  |  |
| `name` | `Optional[str]` | `None` |  |
| `bind` | `str` | `'0.0.0.0:8080'` |  |
| `workers` | `Optional[int]` | `None` |  |
| `venv_path` | `Optional[str]` | `None` |  |
| `user` | `Optional[str]` | `None` |  |

### Method `AgentInstaller.generate_gunicorn_config`

Write a ``<name>_gunicorn.py`` file next to the agent script.

`generate_gunicorn_config() -> Path`

Returns: `Path`

### Method `AgentInstaller.generate_supervisord_config`

Write a ``<name>.supervisor.conf`` file next to the agent script.

`generate_supervisord_config() -> Path`

Returns: `Path`

### Method `AgentInstaller.generate_systemd_service`

Write a ``<name>.service`` file next to the agent script.

`generate_systemd_service() -> Path`

Returns: `Path`

### Method `AgentInstaller.install`

Generate all deployment artifacts.

Returns a dict mapping config type to output path.

`install() -> dict[str, Path]`

Returns: `dict[str, Path]`

## Alias `GUNICORN_CONFIG_TEMPLATE`

Re-exported from [`parrot.autonomous.deploy.templates.GUNICORN_CONFIG_TEMPLATE`](API-Reference-parrot.autonomous.deploy.templates).

## Alias `SAMPLE_AGENT_TEMPLATE`

Re-exported from [`parrot.autonomous.deploy.templates.SAMPLE_AGENT_TEMPLATE`](API-Reference-parrot.autonomous.deploy.templates).

## Alias `SUPERVISORD_CONFIG_TEMPLATE`

Re-exported from [`parrot.autonomous.deploy.templates.SUPERVISORD_CONFIG_TEMPLATE`](API-Reference-parrot.autonomous.deploy.templates).

## Alias `SYSTEMD_SERVICE_TEMPLATE`

Re-exported from [`parrot.autonomous.deploy.templates.SYSTEMD_SERVICE_TEMPLATE`](API-Reference-parrot.autonomous.deploy.templates).

## Function `create_sample_agent`

Write a sample AutonomousOrchestrator agent script to *output_path*.

`create_sample_agent(output_path: Path) -> Path`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output_path` | `Path` |  |  |

Returns: `Path`

## Attribute `logger`
