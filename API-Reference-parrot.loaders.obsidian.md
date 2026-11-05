# parrot.loaders.obsidian

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/loaders/obsidian/__init__.py)

Obsidian vault ingestion into PageIndex / GraphIndex (FEAT-392).

The parsing core (models, parser, discovery/VaultIndex) lives in the
shared interface package ``parrot.interfaces.obsidian`` — re-exported
here so the FEAT-392 import surface keeps working:

    from parrot.loaders.obsidian import ObsidianVaultLoader, ObsidianNote

## Alias `ExtractionGranularity`

Re-exported from [`parrot.interfaces.obsidian.ExtractionGranularity`](ref:parrot.interfaces.obsidian).

## Alias `ObsidianCanvas`

Re-exported from [`parrot.interfaces.obsidian.ObsidianCanvas`](ref:parrot.interfaces.obsidian).

## Alias `ObsidianCanvasCard`

Re-exported from [`parrot.interfaces.obsidian.ObsidianCanvasCard`](ref:parrot.interfaces.obsidian).

## Alias `ObsidianGraphBridge`

Re-exported from [`parrot.loaders.obsidian.graph_bridge.ObsidianGraphBridge`](ref:parrot.loaders.obsidian.graph_bridge).

## Alias `ObsidianLink`

Re-exported from [`parrot.interfaces.obsidian.ObsidianLink`](ref:parrot.interfaces.obsidian).

## Alias `ObsidianLoader`

Re-exported from [`parrot.loaders.obsidian.loader.ObsidianLoader`](ref:parrot.loaders.obsidian.loader).

## Alias `ObsidianNote`

Re-exported from [`parrot.interfaces.obsidian.ObsidianNote`](ref:parrot.interfaces.obsidian).

## Alias `ObsidianNoteParser`

Re-exported from [`parrot.interfaces.obsidian.ObsidianNoteParser`](ref:parrot.interfaces.obsidian).

## Alias `ObsidianVaultLoader`

Re-exported from [`parrot.loaders.obsidian.loader.ObsidianVaultLoader`](ref:parrot.loaders.obsidian.loader).

## Alias `VaultIndex`

Re-exported from [`parrot.interfaces.obsidian.VaultIndex`](ref:parrot.interfaces.obsidian).

## Alias `VaultIngestConfig`

Re-exported from [`parrot.interfaces.obsidian.VaultIngestConfig`](ref:parrot.interfaces.obsidian).

## Alias `VaultIngestReport`

Re-exported from [`parrot.interfaces.obsidian.VaultIngestReport`](ref:parrot.interfaces.obsidian).

## Alias `parse_canvas`

Re-exported from [`parrot.interfaces.obsidian.parse_canvas`](ref:parrot.interfaces.obsidian).
