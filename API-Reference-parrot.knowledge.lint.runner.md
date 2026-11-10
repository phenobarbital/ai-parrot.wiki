# parrot.knowledge.lint.runner

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/knowledge/lint/runner.py)

LintRunner — orchestrates one lint run (FEAT-625).

## Alias `BaseWikiStore`

Re-exported from [`parrot.knowledge.wiki.store.BaseWikiStore`](API-Reference-parrot.knowledge.wiki.store).

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](API-Reference-parrot.knowledge.lint.models).

## Alias `LintContext`

Re-exported from [`parrot.knowledge.lint.context.LintContext`](API-Reference-parrot.knowledge.lint.context).

## Alias `LintOptions`

Re-exported from [`parrot.knowledge.lint.models.LintOptions`](API-Reference-parrot.knowledge.lint.models).

## Alias `LintReport`

Re-exported from [`parrot.knowledge.lint.models.LintReport`](API-Reference-parrot.knowledge.lint.models).

## Alias `LintRule`

Re-exported from [`parrot.knowledge.lint.rule.LintRule`](API-Reference-parrot.knowledge.lint.rule).

## Class `LintRunner`

Run lint rules over a wiki store and optionally apply safe fixes.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `store` | `BaseWikiStore` |  |  |
| `root` | `Path \| None` | `None` |  |
| `config` | `Any \| None` | `None` |  |
| `rules` | `Sequence[LintRule] \| None` | `None` |  |
| `router` | `Router \| None` | `None` |  |
| `extras` | `dict[str, Any] \| None` | `None` |  |

### Method `LintRunner.run`

Check → (fix → invalidate → re-check) → route → log LINT.

`run(options: LintOptions) -> LintReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `options` | `LintOptions` |  |  |

Returns: `LintReport`

### Method `LintRunner.exit_code`

0 when no finding is at or above ``fail_on``, else 1.

`exit_code(report: LintReport, fail_on: Severity | None) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `report` | `LintReport` |  |  |
| `fail_on` | `Severity \| None` |  |  |

Returns: `int`

## Attribute `Router`

## Alias `SCHEMA_VERSION`

Re-exported from [`parrot.knowledge.wiki.store.SCHEMA_VERSION`](API-Reference-parrot.knowledge.wiki.store).

## Alias `SEVERITY_RANK`

Re-exported from [`parrot.knowledge.lint.models.SEVERITY_RANK`](API-Reference-parrot.knowledge.lint.models).

## Alias `Severity`

Re-exported from [`parrot.knowledge.lint.models.Severity`](API-Reference-parrot.knowledge.lint.models).

## Alias `WikiBookkeeper`

Re-exported from [`parrot.knowledge.wiki.bookkeeper.WikiBookkeeper`](API-Reference-parrot.knowledge.wiki.bookkeeper).

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](API-Reference-parrot.knowledge.lint.rule).
