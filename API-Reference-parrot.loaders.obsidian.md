# parrot.loaders.obsidian

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/loaders/obsidian/__init__.py)

Obsidian vault ingestion into PageIndex / GraphIndex (FEAT-392).

The parsing core (models, parser, discovery/VaultIndex) lives in the
shared interface package ``parrot.interfaces.obsidian`` — re-exported
here so the FEAT-392 import surface keeps working:

    from parrot.loaders.obsidian import ObsidianVaultLoader, ObsidianNote

## Alias `ExtractionGranularity`

Re-exported from [`parrot.interfaces.obsidian.ExtractionGranularity`](API-Reference-parrot.interfaces.obsidian).

## Alias `ObsidianCanvas`

Re-exported from [`parrot.interfaces.obsidian.ObsidianCanvas`](API-Reference-parrot.interfaces.obsidian).

## Alias `ObsidianCanvasCard`

Re-exported from [`parrot.interfaces.obsidian.ObsidianCanvasCard`](API-Reference-parrot.interfaces.obsidian).

## Alias `ObsidianGraphBridge`

Re-exported from [`parrot.loaders.obsidian.graph_bridge.ObsidianGraphBridge`](API-Reference-parrot.loaders.obsidian.graph_bridge).

## Alias `ObsidianLink`

Re-exported from [`parrot.interfaces.obsidian.ObsidianLink`](API-Reference-parrot.interfaces.obsidian).

## Alias `ObsidianLoader`

Re-exported from [`parrot.loaders.obsidian.loader.ObsidianLoader`](API-Reference-parrot.loaders.obsidian.loader).

## Alias `ObsidianNote`

Re-exported from [`parrot.interfaces.obsidian.ObsidianNote`](API-Reference-parrot.interfaces.obsidian).

## Alias `ObsidianNoteParser`

Re-exported from [`parrot.interfaces.obsidian.ObsidianNoteParser`](API-Reference-parrot.interfaces.obsidian).

## Alias `ObsidianVaultLoader`

Re-exported from [`parrot.loaders.obsidian.loader.ObsidianVaultLoader`](API-Reference-parrot.loaders.obsidian.loader).

## Alias `VaultIndex`

Re-exported from [`parrot.interfaces.obsidian.VaultIndex`](API-Reference-parrot.interfaces.obsidian).

## Alias `VaultIngestConfig`

Re-exported from [`parrot.interfaces.obsidian.VaultIngestConfig`](API-Reference-parrot.interfaces.obsidian).

## Alias `VaultIngestReport`

Re-exported from [`parrot.interfaces.obsidian.VaultIngestReport`](API-Reference-parrot.interfaces.obsidian).

## Alias `parse_canvas`

Re-exported from [`parrot.interfaces.obsidian.parse_canvas`](API-Reference-parrot.interfaces.obsidian).
