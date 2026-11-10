# parrot.tools.compression

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/tools/compression/__init__.py)

Tool-result compression pipeline (FEAT-380).

Public surface for the compression contract primitives: :class:`FilterLevel`,
:class:`CompressionOutcome`, the :class:`ResultCompressor` Protocol, and the
codec-class registry.

This package deliberately has NO dependency on ``parrot.tools.manager`` or
``parrot.tools.abstract`` — importing it must never pull in
``parrot.tools.manager`` (avoids an import cycle with ``parrot.tools.__init__``).

## Alias `BudgetRouter`

Re-exported from [`parrot.tools.compression.budget.BudgetRouter`](API-Reference-parrot.tools.compression.budget).

## Alias `CompressionOutcome`

Re-exported from [`parrot.tools.compression.protocol.CompressionOutcome`](API-Reference-parrot.tools.compression.protocol).

## Alias `CompressionReport`

Re-exported from [`parrot.tools.compression.report.CompressionReport`](API-Reference-parrot.tools.compression.report).

## Alias `CompressionStage`

Re-exported from [`parrot.tools.compression.stage.CompressionStage`](API-Reference-parrot.tools.compression.stage).

## Alias `CompressionSummary`

Re-exported from [`parrot.tools.compression.report.CompressionSummary`](API-Reference-parrot.tools.compression.report).

## Alias `CompressorConfig`

Re-exported from [`parrot.tools.compression.config.CompressorConfig`](API-Reference-parrot.tools.compression.config).

## Alias `CompressorEntry`

Re-exported from [`parrot.tools.compression.config.CompressorEntry`](API-Reference-parrot.tools.compression.config).

## Alias `CompressorRegistry`

Re-exported from [`parrot.tools.compression.registry.CompressorRegistry`](API-Reference-parrot.tools.compression.registry).

## Alias `FilterLevel`

Re-exported from [`parrot.tools.compression.levels.FilterLevel`](API-Reference-parrot.tools.compression.levels).

## Alias `ResultCompressor`

Re-exported from [`parrot.tools.compression.protocol.ResultCompressor`](API-Reference-parrot.tools.compression.protocol).

## Alias `Route`

Re-exported from [`parrot.tools.compression.budget.Route`](API-Reference-parrot.tools.compression.budget).

## Alias `SessionSavings`

Re-exported from [`parrot.tools.compression.report.SessionSavings`](API-Reference-parrot.tools.compression.report).

## Alias `ToolSavings`

Re-exported from [`parrot.tools.compression.report.ToolSavings`](API-Reference-parrot.tools.compression.report).

## Alias `cap`

Re-exported from [`parrot.tools.compression.levels.cap`](API-Reference-parrot.tools.compression.levels).

## Alias `get_codec`

Re-exported from [`parrot.tools.compression.protocol.get_codec`](API-Reference-parrot.tools.compression.protocol).

## Alias `known_codecs`

Re-exported from [`parrot.tools.compression.protocol.known_codecs`](API-Reference-parrot.tools.compression.protocol).

## Alias `register_codec`

Re-exported from [`parrot.tools.compression.protocol.register_codec`](API-Reference-parrot.tools.compression.protocol).
