# ai_parrot_openlit_bridge.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-openlit-bridge/src/ai_parrot_openlit_bridge/cli.py)

CLI entry point: ``parrot-openlit-check`` — validate an OTLP endpoint.

FEAT-462 — Unified Telemetry Bus.

## Function `main`

Entry point for the ``parrot-openlit-check`` console script.

Exits with code ``0`` when the endpoint is reachable, ``1`` otherwise.

`main() -> None`

## Alias `validate_endpoint`

Re-exported from [`ai_parrot_openlit_bridge.probe.validate_endpoint`](API-Reference-ai_parrot_openlit_bridge.probe).
