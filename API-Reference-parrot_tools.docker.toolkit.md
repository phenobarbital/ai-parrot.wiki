# parrot_tools.docker.toolkit

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/docker/toolkit.py)

Docker Toolkit for managing containers and compose stacks.

Exposes all Docker operations as agent tools via AbstractToolkit.
Implements spec Section 3 — Module 5 (FEAT-033).

## Alias `ComposeGenerator`

Re-exported from [`parrot_tools.docker.compose.ComposeGenerator`](API-Reference-parrot_tools.docker.compose).

## Alias `ComposeServiceDef`

Re-exported from [`parrot_tools.docker.models.ComposeServiceDef`](API-Reference-parrot_tools.docker.models).

## Alias `ContainerRunInput`

Re-exported from [`parrot_tools.docker.models.ContainerRunInput`](API-Reference-parrot_tools.docker.models).

## Alias `DockerBuildInput`

Re-exported from [`parrot_tools.docker.models.DockerBuildInput`](API-Reference-parrot_tools.docker.models).

## Alias `DockerConfig`

Re-exported from [`parrot_tools.docker.config.DockerConfig`](API-Reference-parrot_tools.docker.config).

## Alias `DockerExecInput`

Re-exported from [`parrot_tools.docker.models.DockerExecInput`](API-Reference-parrot_tools.docker.models).

## Alias `DockerExecutor`

Re-exported from [`parrot_tools.docker.executor.DockerExecutor`](API-Reference-parrot_tools.docker.executor).

## Alias `DockerOperationResult`

Re-exported from [`parrot_tools.docker.models.DockerOperationResult`](API-Reference-parrot_tools.docker.models).

## Class `DockerToolkit`

Toolkit for managing Docker containers and compose stacks.

Each public async method is exposed as a separate tool with the `docker_` prefix.

Available Operations:
- docker_ps: List running containers
- docker_images: List available images
- docker_run: Launch a new container
- docker_stop: Stop a running container
- docker_start: Start a stopped container
- docker_restart: Restart an existing container
- docker_rm: Remove a container
- docker_logs: View container logs
- docker_inspect: Get detailed container info
- docker_prune: Clean up unused resources
- docker_build: Build a Docker image
- docker_exec: Execute a command in a container
- docker_compose_generate: Generate a docker-compose.yml
- docker_compose_up: Deploy a compose stack
- docker_compose_down: Tear down a compose stack
- docker_test: Health-check a running container

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[DockerConfig]` | `None` | Docker configuration. Uses defaults if not provided. |
| `**kwargs` |  | `{}` | Additional arguments passed to AbstractToolkit. |

### Method `DockerToolkit.docker_ps`

List Docker containers.

`docker_ps(all: bool = False, filters: Optional[Dict[str, str]] = None) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `all` | `bool` | `False` | Show all containers (default shows only running). |
| `filters` | `Optional[Dict[str, str]]` | `None` | Filter output (e.g., {"status": "running", "name": "redis"}). |

Returns: `DockerOperationResult` — List of containers with status info.

### Method `DockerToolkit.docker_images`

List Docker images.

`docker_images(filters: Optional[Dict[str, str]] = None) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filters` | `Optional[Dict[str, str]]` | `None` | Filter output (e.g., {"reference": "python*"}). |

Returns: `DockerOperationResult` — List of images with size and tag info.

### Method `DockerToolkit.docker_inspect`

Get detailed container information.

`docker_inspect(container: str) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `str` |  | Container name or ID. |

Returns: `DockerOperationResult` — Detailed container configuration and state.

### Method `DockerToolkit.docker_logs`

View container logs.

`docker_logs(container: str, tail: int = 100, since: Optional[str] = None) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `str` |  | Container name or ID. |
| `tail` | `int` | `100` | Number of lines from the end (default 100). |
| `since` | `Optional[str]` | `None` | Show logs since timestamp (e.g., '2h', '2026-01-01'). |

Returns: `DockerOperationResult` — Log output.

### Method `DockerToolkit.docker_run`

Launch a new Docker container.

`docker_run(image: str, name: Optional[str] = None, ports: Optional[List[Dict[str, Any]]] = None, volumes: Optional[List[Dict[str, Any]]] = None, env_vars: Optional[Dict[str, str]] = None, command: Optional[str] = None, detach: bool = True, restart_policy: Optional[str] = None, cpu_limit: Optional[str] = None, memory_limit: Optional[str] = None) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `str` |  | Docker image to run. |
| `name` | `Optional[str]` | `None` | Optional container name. |
| `ports` | `Optional[List[Dict[str, Any]]]` | `None` | Port mappings as list of dicts with host_port, container_port, protocol. |
| `volumes` | `Optional[List[Dict[str, Any]]]` | `None` | Volume mappings as list of dicts with host_path, container_path, read_only. |
| `env_vars` | `Optional[Dict[str, str]]` | `None` | Environment variables. |
| `command` | `Optional[str]` | `None` | Override default command. |
| `detach` | `bool` | `True` | Run in background (default True). |
| `restart_policy` | `Optional[str]` | `None` | Restart policy (no, always, on-failure, unless-stopped). |
| `cpu_limit` | `Optional[str]` | `None` | CPU limit (e.g., '2' for 2 CPUs). |
| `memory_limit` | `Optional[str]` | `None` | Memory limit (e.g., '4g', '512m'). |

Returns: `DockerOperationResult` — Result with container info.

### Method `DockerToolkit.docker_stop`

Stop a running container.

`docker_stop(container: str, timeout: int = 10) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `str` |  | Container name or ID. |
| `timeout` | `int` | `10` | Seconds to wait before killing. |

Returns: `DockerOperationResult` — Operation result.

### Method `DockerToolkit.docker_start`

Start a stopped Docker container.

Use this to start a container that was previously stopped.
Unlike docker_run, this does not create a new container.

`docker_start(container: str) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `str` |  | Container name or ID. |

Returns: `DockerOperationResult` — Operation result.

### Method `DockerToolkit.docker_restart`

Restart an existing Docker container.

Stops and then starts the container. Use this instead of docker_run
when the container already exists and you want to restart it.

`docker_restart(container: str, timeout: int = 10) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `str` |  | Container name or ID. |
| `timeout` | `int` | `10` | Seconds to wait for stop before killing. |

Returns: `DockerOperationResult` — Operation result.

### Method `DockerToolkit.docker_rm`

Remove a Docker container.

`docker_rm(container: str, force: bool = False, volumes: bool = False) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `str` |  | Container name or ID. |
| `force` | `bool` | `False` | Force removal of running container. |
| `volumes` | `bool` | `False` | Remove associated volumes. |

Returns: `DockerOperationResult` — Operation result.

### Method `DockerToolkit.docker_build`

Build a Docker image from a Dockerfile.

`docker_build(tag: str, dockerfile_path: str = '.', build_args: Optional[Dict[str, str]] = None, no_cache: bool = False) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `str` |  | Image tag (e.g., 'myapp:latest'). |
| `dockerfile_path` | `str` | `'.'` | Path to directory containing Dockerfile. |
| `build_args` | `Optional[Dict[str, str]]` | `None` | Build arguments as key-value pairs. |
| `no_cache` | `bool` | `False` | Build without cache. |

Returns: `DockerOperationResult` — Operation result with build output.

### Method `DockerToolkit.docker_exec`

Execute a command inside a running container.

`docker_exec(container: str, command: str, workdir: Optional[str] = None, env_vars: Optional[Dict[str, str]] = None, user: Optional[str] = None) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `str` |  | Container name or ID. |
| `command` | `str` |  | Command to execute. |
| `workdir` | `Optional[str]` | `None` | Working directory inside container. |
| `env_vars` | `Optional[Dict[str, str]]` | `None` | Additional environment variables. |
| `user` | `Optional[str]` | `None` | User to run command as. |

Returns: `DockerOperationResult` — Operation result with command output.

### Method `DockerToolkit.docker_compose_generate`

Generate a docker-compose.yml file from service definitions.

`docker_compose_generate(project_name: str, services: Dict[str, Dict[str, Any]], output_path: str = './docker-compose.yml') -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `project_name` | `str` |  | Project name for the compose stack. |
| `services` | `Dict[str, Dict[str, Any]]` |  | Service definitions as dicts (converted to ComposeServiceDef). |
| `output_path` | `str` | `'./docker-compose.yml'` | Where to write the file. |

Returns: `DockerOperationResult` — Result with path to generated file.

### Method `DockerToolkit.docker_compose_up`

Deploy a docker-compose stack.

`docker_compose_up(compose_file: str = './docker-compose.yml', detach: bool = True, build: bool = False) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `compose_file` | `str` | `'./docker-compose.yml'` | Path to docker-compose.yml. |
| `detach` | `bool` | `True` | Run in background. |
| `build` | `bool` | `False` | Build images before starting. |

Returns: `DockerOperationResult` — Result with deployed services info.

### Method `DockerToolkit.docker_compose_down`

Tear down a docker-compose stack.

`docker_compose_down(compose_file: str = './docker-compose.yml', volumes: bool = False, remove_orphans: bool = True) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `compose_file` | `str` | `'./docker-compose.yml'` | Path to docker-compose.yml. |
| `volumes` | `bool` | `False` | Remove named volumes. |
| `remove_orphans` | `bool` | `True` | Remove containers not defined in compose file. |

Returns: `DockerOperationResult` — Operation result.

### Method `DockerToolkit.docker_prune`

Clean up unused Docker resources.

`docker_prune(containers: bool = True, images: bool = False, volumes: bool = False) -> PruneResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `containers` | `bool` | `True` | Prune stopped containers. |
| `images` | `bool` | `False` | Prune dangling images. |
| `volumes` | `bool` | `False` | Prune unused volumes (CAUTION: data loss). |

Returns: `PruneResult` — Summary of removed resources and reclaimed space.

### Method `DockerToolkit.docker_test`

Health-check a running container.

Checks if the container is running and optionally tests
TCP connectivity to a port or HTTP endpoint.

`docker_test(container: str, port: Optional[int] = None, endpoint: Optional[str] = None) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `container` | `str` |  | Container name or ID. |
| `port` | `Optional[int]` | `None` | Port to check TCP connectivity. |
| `endpoint` | `Optional[str]` | `None` | HTTP URL to test (e.g., 'http://localhost:8080/health'). |

Returns: `DockerOperationResult` — Health status result.

## Alias `PortMapping`

Re-exported from [`parrot_tools.docker.models.PortMapping`](API-Reference-parrot_tools.docker.models).

## Alias `PruneResult`

Re-exported from [`parrot_tools.docker.models.PruneResult`](API-Reference-parrot_tools.docker.models).

## Alias `VolumeMapping`

Re-exported from [`parrot_tools.docker.models.VolumeMapping`](API-Reference-parrot_tools.docker.models).
