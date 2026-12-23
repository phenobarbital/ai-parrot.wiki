# parrot_tools.docker.executor

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/docker/executor.py)

Docker executor for running Docker CLI commands.

Extends BaseExecutor to provide Docker-specific CLI argument building,
output parsing, and daemon/compose detection. Supports container lifecycle,
image building, and command execution operations.

## Alias `BaseExecutor`

Re-exported from [`parrot_tools.security.base_executor.BaseExecutor`](API-Reference-parrot_tools.security.base_executor).

## Alias `ContainerInfo`

Re-exported from [`parrot_tools.docker.models.ContainerInfo`](API-Reference-parrot_tools.docker.models).

## Alias `ContainerRunInput`

Re-exported from [`parrot_tools.docker.models.ContainerRunInput`](API-Reference-parrot_tools.docker.models).

## Alias `DockerBuildInput`

Re-exported from [`parrot_tools.docker.models.DockerBuildInput`](API-Reference-parrot_tools.docker.models).

## Alias `DockerConfig`

Re-exported from [`parrot_tools.docker.config.DockerConfig`](API-Reference-parrot_tools.docker.config).

## Alias `DockerExecInput`

Re-exported from [`parrot_tools.docker.models.DockerExecInput`](API-Reference-parrot_tools.docker.models).

## Class `DockerExecutor`

Async executor for Docker CLI commands.

Wraps the Docker CLI and docker compose CLI for structured
container management operations. Parses JSON output into
Pydantic models.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `config` | `Optional[DockerConfig]` | `None` | Docker configuration. Uses defaults if not provided. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `config` | `DockerConfig` |  |

### Method `DockerExecutor.check_daemon`

Check if Docker daemon is running.

`check_daemon() -> bool`

Returns: `bool` — True if Docker daemon is accessible, False otherwise.

### Method `DockerExecutor.check_compose`

Check if docker compose v2 is available.

`check_compose() -> bool`

Returns: `bool` — True if docker compose is available, False otherwise.

### Method `DockerExecutor.run_command`

Execute a Docker CLI command asynchronously.

`run_command(args: list[str], timeout: Optional[int] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `args` | `list[str]` |  | CLI arguments (without the docker binary). |
| `timeout` | `Optional[int]` | `None` | Timeout in seconds. Defaults to config.timeout. |

Returns: `tuple[str, str, int]` — Tuple of (stdout, stderr, exit_code).

### Method `DockerExecutor.run_compose_command`

Execute a docker compose command asynchronously.

`run_compose_command(args: list[str], timeout: Optional[int] = None) -> tuple[str, str, int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `args` | `list[str]` |  | Compose subcommand arguments (without 'docker compose'). |
| `timeout` | `Optional[int]` | `None` | Timeout in seconds. Defaults to config.timeout. |

Returns: `tuple[str, str, int]` — Tuple of (stdout, stderr, exit_code).

### Method `DockerExecutor.parse_ps_output`

Parse docker ps JSON output into ContainerInfo list.

Handles both single-line JSON (one per line) and JSON array format.

`parse_ps_output(raw: str) -> list[ContainerInfo]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `str` |  | Raw stdout from `docker ps --format json`. |

Returns: `list[ContainerInfo]` — List of ContainerInfo objects.

### Method `DockerExecutor.parse_images_output`

Parse docker images JSON output into ImageInfo list.

`parse_images_output(raw: str) -> list[ImageInfo]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `str` |  | Raw stdout from `docker images --format json`. |

Returns: `list[ImageInfo]` — List of ImageInfo objects.

### Method `DockerExecutor.build_run_args`

Build docker run CLI arguments from ContainerRunInput.

`build_run_args(inp: ContainerRunInput) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inp` | `ContainerRunInput` |  | Container run input parameters. |

Returns: `list[str]` — List of CLI argument strings for `docker run`.

### Method `DockerExecutor.build_exec_args`

Build docker exec CLI arguments from DockerExecInput.

`build_exec_args(inp: DockerExecInput) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inp` | `DockerExecInput` |  | Docker exec input parameters. |

Returns: `list[str]` — List of CLI argument strings for `docker exec`.

### Method `DockerExecutor.build_build_args`

Build docker build CLI arguments from DockerBuildInput.

`build_build_args(inp: DockerBuildInput) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `inp` | `DockerBuildInput` |  | Docker build input parameters. |

Returns: `list[str]` — List of CLI argument strings for `docker build`.

### Method `DockerExecutor.make_error_result`

Create a failed DockerOperationResult.

`make_error_result(operation: str, error: str) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `str` |  | Name of the operation that failed. |
| `error` | `str` |  | Human-readable error message. |

Returns: `DockerOperationResult` — DockerOperationResult with success=False.

### Method `DockerExecutor.make_success_result`

Create a successful DockerOperationResult.

`make_success_result(operation: str, output: str = '', containers: Optional[list[ContainerInfo]] = None, images: Optional[list[ImageInfo]] = None) -> DockerOperationResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | `str` |  | Name of the operation. |
| `output` | `str` | `''` | Raw output string. |
| `containers` | `Optional[list[ContainerInfo]]` | `None` | Optional list of containers. |
| `images` | `Optional[list[ImageInfo]]` | `None` | Optional list of images. |

Returns: `DockerOperationResult` — DockerOperationResult with success=True.

## Alias `DockerOperationResult`

Re-exported from [`parrot_tools.docker.models.DockerOperationResult`](API-Reference-parrot_tools.docker.models).

## Alias `ImageInfo`

Re-exported from [`parrot_tools.docker.models.ImageInfo`](API-Reference-parrot_tools.docker.models).
