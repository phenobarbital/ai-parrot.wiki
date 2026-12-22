# parrot_tools.contracts.__main__

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-tools/src/parrot_tools/contracts/__main__.py)

``python -m parrot_tools.contracts`` entrypoint (FEAT-539 M11).

Deployment configuration (DSN, storage roots, ontology directory, LLM
adapter) lives outside this package, so the module-level entrypoint asks
for a service factory rather than inventing one. Wire it in your
deployment::

    from parrot_tools.contracts.cli import main
    raise SystemExit(main(factory=build_contract_services))

## Alias `main`

Re-exported from [`parrot_tools.contracts.cli.main`](API-Reference-parrot_tools.contracts.cli).
