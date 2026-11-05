# parrot_tools.docker

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/docker/__init__.py)

Docker Toolkit — manage containers and compose stacks.

Provides agent tools for Docker operations:
- docker_ps: List containers
- docker_images: List images
- docker_run: Launch containers
- docker_stop / docker_rm: Container lifecycle
- docker_logs / docker_inspect: Container inspection
- docker_build: Build images from Dockerfiles
- docker_exec: Run commands inside containers
- docker_prune: Clean up unused resources
- docker_compose_generate / docker_compose_up / docker_compose_down: Compose workflows
- docker_test: Health-check containers

## Alias `ComposeGenerateInput`

Re-exported from [`parrot_tools.docker.models.ComposeGenerateInput`](ref:parrot_tools.docker.models).

## Alias `ComposeGenerator`

Re-exported from [`parrot_tools.docker.compose.ComposeGenerator`](ref:parrot_tools.docker.compose).

## Alias `ComposeServiceDef`

Re-exported from [`parrot_tools.docker.models.ComposeServiceDef`](ref:parrot_tools.docker.models).

## Alias `ContainerInfo`

Re-exported from [`parrot_tools.docker.models.ContainerInfo`](ref:parrot_tools.docker.models).

## Alias `ContainerRunInput`

Re-exported from [`parrot_tools.docker.models.ContainerRunInput`](ref:parrot_tools.docker.models).

## Alias `DockerBuildInput`

Re-exported from [`parrot_tools.docker.models.DockerBuildInput`](ref:parrot_tools.docker.models).

## Alias `DockerConfig`

Re-exported from [`parrot_tools.docker.config.DockerConfig`](ref:parrot_tools.docker.config).

## Alias `DockerExecInput`

Re-exported from [`parrot_tools.docker.models.DockerExecInput`](ref:parrot_tools.docker.models).

## Alias `DockerExecutor`

Re-exported from [`parrot_tools.docker.executor.DockerExecutor`](ref:parrot_tools.docker.executor).

## Alias `DockerOperationResult`

Re-exported from [`parrot_tools.docker.models.DockerOperationResult`](ref:parrot_tools.docker.models).

## Alias `DockerToolkit`

Re-exported from [`parrot_tools.docker.toolkit.DockerToolkit`](ref:parrot_tools.docker.toolkit).

## Alias `ImageInfo`

Re-exported from [`parrot_tools.docker.models.ImageInfo`](ref:parrot_tools.docker.models).

## Alias `PortMapping`

Re-exported from [`parrot_tools.docker.models.PortMapping`](ref:parrot_tools.docker.models).

## Alias `PruneResult`

Re-exported from [`parrot_tools.docker.models.PruneResult`](ref:parrot_tools.docker.models).

## Alias `VolumeMapping`

Re-exported from [`parrot_tools.docker.models.VolumeMapping`](ref:parrot_tools.docker.models).
