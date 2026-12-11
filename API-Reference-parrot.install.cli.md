# parrot.install.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/install/cli.py)

CLI commands for installing external tools via Docker.

## Attribute `PARROT_SERVICES_DIR`

## Function `cloudsploit`

Install CloudSploit by cloning its repo, patching, and building a Docker image.

`cloudsploit(verbose)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verbose` |  |  |  |

## Function `install`

Install external tools and services (e.g., CloudSploit, Prowler).

`install(ctx)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` |  |  |  |

## Attribute `logger`

## Function `prowler`

Install Prowler by pulling its latest Docker image.

`prowler(verbose)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verbose` |  |  |  |

## Function `pulumi`

Install Pulumi CLI and optionally the Docker provider.

Installs the Pulumi CLI using the official installer script.
Use --with-docker to also install the pulumi_docker Python package
for programmatic Docker container deployments.

`pulumi(verbose, with_docker)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verbose` |  |  |  |
| `with_docker` |  |  |  |

## Function `scoutsuite`

Install ScoutSuite by running uv pip install.

`scoutsuite(verbose)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `verbose` |  |  |  |
