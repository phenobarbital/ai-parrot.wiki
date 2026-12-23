# parrot.knowledge.lint.packs.memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/lint/packs/memory.py)

Memory rule pack — dangling and stale agent memories (FEAT-625).

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](API-Reference-parrot.knowledge.lint.models).

## Alias `FixResult`

Re-exported from [`parrot.knowledge.lint.models.FixResult`](API-Reference-parrot.knowledge.lint.models).

## Alias `LintContext`

Re-exported from [`parrot.knowledge.lint.context.LintContext`](API-Reference-parrot.knowledge.lint.context).

## Attribute `MEMORY_RULES`

## Class `MemoryDanglingLinkRule`

Report links from memory pages to unknown targets.

### Method `MemoryDanglingLinkRule.check`

Report every outgoing memory edge whose target is absent.

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

## Alias `Severity`

Re-exported from [`parrot.knowledge.lint.models.Severity`](API-Reference-parrot.knowledge.lint.models).

## Class `StaleMemoryRule`

A linked page changed after the memory was written (resolved: warning).

### Method `StaleMemoryRule.check`

Report links whose target was updated after the originating memory.

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](API-Reference-parrot.knowledge.lint.rule).
