# parrot_tools.lsp

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/lsp/__init__.py)

Optional Python semantic evidence (LSP) research pilot — FEAT-580.

This package ships the data models, snapshot/session plumbing, and
``LSPToolkit`` for the SDD LSP research pilot. ``LSPToolkit`` itself is
deliberately NOT re-exported here even though ``toolkit.py`` exists: the
packaged MCP template (``_toolkit_templates/lsp.yaml``) resolves it via
the explicit dotted path ``parrot_tools.lsp.toolkit.LSPToolkit``, so
only the wire-safe contracts below are exported at the package level.
Importing this package never starts a process or spawns Pyright.

## Alias `EvidenceMeta`

Re-exported from [`parrot_tools.lsp.models.EvidenceMeta`](ref:parrot_tools.lsp.models).

## Alias `LSPConfig`

Re-exported from [`parrot_tools.lsp.models.LSPConfig`](ref:parrot_tools.lsp.models).

## Alias `LSPDiagnostic`

Re-exported from [`parrot_tools.lsp.models.LSPDiagnostic`](ref:parrot_tools.lsp.models).

## Alias `LSPFailure`

Re-exported from [`parrot_tools.lsp.models.LSPFailure`](ref:parrot_tools.lsp.models).

## Alias `LSPLocation`

Re-exported from [`parrot_tools.lsp.models.LSPLocation`](ref:parrot_tools.lsp.models).

## Alias `LSPResult`

Re-exported from [`parrot_tools.lsp.models.LSPResult`](ref:parrot_tools.lsp.models).

## Alias `LSP_ERROR_CODES`

Re-exported from [`parrot_tools.lsp.models.LSP_ERROR_CODES`](ref:parrot_tools.lsp.models).

## Alias `OPERATOR_UNCONFIGURED_ENVIRONMENT_ID`

Re-exported from [`parrot_tools.lsp.models.OPERATOR_UNCONFIGURED_ENVIRONMENT_ID`](ref:parrot_tools.lsp.models).

## Alias `SourcePosition`

Re-exported from [`parrot_tools.lsp.models.SourcePosition`](ref:parrot_tools.lsp.models).

## Alias `SourceRange`

Re-exported from [`parrot_tools.lsp.models.SourceRange`](ref:parrot_tools.lsp.models).

## Alias `SourceState`

Re-exported from [`parrot_tools.lsp.models.SourceState`](ref:parrot_tools.lsp.models).
