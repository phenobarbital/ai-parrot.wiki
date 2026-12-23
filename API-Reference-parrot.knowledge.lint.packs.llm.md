# parrot.knowledge.lint.packs.llm

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/lint/packs/llm.py)

LLM contradiction pack — opt-in, pair-capped (FEAT-625).

## Class `ContradictionLLMRule`

Ask an LLM whether two memories/ADRs about the same page contradict.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Any` |  |  |
| `max_pairs` | `int` | `DEFAULT_MAX_PAIRS` |  |
| `timeout_s` | `float` | `30.0` |  |

### Method `ContradictionLLMRule.check`

Run the contradiction check and return findings.

On ANY exception, return a single llm-skipped info finding.

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  | Lint context. |

Returns: `list[Finding]` — List of findings (contradiction-llm warnings or llm-skipped info).

### Method `ContradictionLLMRule.fix`

No automatic fix for contradiction-llm findings.

`fix(ctx: LintContext, finding: Finding) -> FixResult | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  | Lint context. |
| `finding` | `Finding` |  | The finding to fix. |

Returns: `FixResult | None` — None — this rule does not provide fixes.

## Attribute `DEFAULT_MAX_PAIRS`

## Alias `Finding`

Re-exported from [`parrot.knowledge.lint.models.Finding`](API-Reference-parrot.knowledge.lint.models).

## Alias `FixResult`

Re-exported from [`parrot.knowledge.lint.models.FixResult`](API-Reference-parrot.knowledge.lint.models).

## Alias `LintContext`

Re-exported from [`parrot.knowledge.lint.context.LintContext`](API-Reference-parrot.knowledge.lint.context).

## Alias `LintOptions`

Re-exported from [`parrot.knowledge.lint.models.LintOptions`](API-Reference-parrot.knowledge.lint.models).

## Class `SkippedLLMRule`

Placeholder rule surfacing why the LLM pass could not run (never fails the run).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `reason` | `str` |  |  |

### Method `SkippedLLMRule.check`

Return one llm-skipped info finding.

`check(ctx: LintContext) -> list[Finding]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |

Returns: `list[Finding]`

### Method `SkippedLLMRule.fix`

No fix.

`fix(ctx: LintContext, finding: Finding) -> FixResult | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `LintContext` |  |  |
| `finding` | `Finding` |  |  |

Returns: `FixResult | None`

## Function `build_llm_rule`

Create the rule with a temperature-0 client, or a skip-reporting rule when unavailable.

`build_llm_rule(options: LintOptions) -> ContradictionLLMRule | SkippedLLMRule`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `options` | `LintOptions` |  | Lint options containing llm_model and llm_max_pairs. |

Returns: `ContradictionLLMRule | SkippedLLMRule` — ContradictionLLMRule, or SkippedLLMRule when no model is configured or the client cannot be built.

## Alias `make_fingerprint`

Re-exported from [`parrot.knowledge.lint.rule.make_fingerprint`](API-Reference-parrot.knowledge.lint.rule).

## Function `resolve_lint_llm_spec`

--llm-model > WIKI_LINT_LLM > WIKI_EXTRACT_LLM > coding-agent auto-detect (unless PARROT_NO_AUTO_LLM).

`resolve_lint_llm_spec(explicit: str | None) -> str | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `explicit` | `str \| None` |  | Explicit --llm-model value from LintOptions. |

Returns: `str | None` — LLM spec string or None if no model is configured.
