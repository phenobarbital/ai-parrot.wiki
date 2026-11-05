# parrot.knowledge.lint.packs.memory

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/knowledge/lint/packs/memory.py)

Memory rule pack — dangling and stale agent memories (FEAT-625).

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](ref:parrot.knowledge.lint.models).

## Alias `FixResult`

Re-exported from [`parrot.knowledge.lint.models.FixResult`](ref:parrot.knowledge.lint.models).

## Alias `LintContext`

Re-exported from [`parrot.knowledge.lint.context.LintContext`](ref:parrot.knowledge.lint.context).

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

Re-exported from [`parrot.knowledge.lint.models.Severity`](ref:parrot.knowledge.lint.models).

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

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](ref:parrot.knowledge.lint.rule).
