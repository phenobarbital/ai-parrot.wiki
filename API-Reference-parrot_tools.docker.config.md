# parrot_tools.docker.config

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/docker/config.py)

Docker executor configuration.

Defines configuration options for running Docker CLI operations including
container management, compose operations, and resource limits.

## Alias `BaseExecutorConfig`

Re-exported from [`parrot_tools.security.base_executor.BaseExecutorConfig`](API-Reference-parrot_tools.security.base_executor).

## Class `DockerConfig`

Configuration for Docker executor.

Extends BaseExecutorConfig with Docker-specific settings for
CLI paths, networking, and default resource limits.

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `docker_cli` | `str` |  |
| `compose_cli` | `str` |  |
| `default_network` | `Optional[str]` |  |
| `cpu_limit` | `Optional[str]` |  |
| `memory_limit` | `Optional[str]` |  |
