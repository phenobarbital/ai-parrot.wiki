# parrot.flows.dev_loop.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/__init__.py)

Pydantic v2 contracts for the dev-loop orchestration flow (FEAT-129).

This package is the foundation for ``parrot.flows.dev_loop``. Every other
sub-module (dispatchers, nodes, flow factory, streaming multiplexer)
imports its data structures from here.

Originally a single ``models.py`` module; split into a sub-package so each
LLM client's dispatch/review profile lives in its own file
(``claude.py``, ``codex.py``, ``gemini.py``, ``google_coding.py``,
``llm.py``, ``grok.py``, ``zai.py``, ``moonshot.py``), while the
provider-agnostic contracts stay in ``base.py``. This ``__init__`` re-exports
every public name so ``from parrot.flows.dev_loop.models import X`` keeps
working unchanged for existing callers.

See ``sdd/specs/dev-loop-orchestration.spec.md`` §2 "Data Models" for the
authoritative contracts.

## Alias `AcceptanceCriterion`

Re-exported from [`parrot.flows.dev_loop.models.base.AcceptanceCriterion`](ref:parrot.flows.dev_loop.models.base).

## Alias `AdversarialFinding`

Re-exported from [`parrot.flows.dev_loop.models.base.AdversarialFinding`](ref:parrot.flows.dev_loop.models.base).

## Alias `Brief`

Re-exported from [`parrot.flows.dev_loop.models.base.Brief`](ref:parrot.flows.dev_loop.models.base).

## Alias `BugBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.BugBrief`](ref:parrot.flows.dev_loop.models.base).

## Alias `ChangeSet`

Re-exported from [`parrot.flows.dev_loop.models.base.ChangeSet`](ref:parrot.flows.dev_loop.models.base).

## Alias `ChangedFile`

Re-exported from [`parrot.flows.dev_loop.models.base.ChangedFile`](ref:parrot.flows.dev_loop.models.base).

## Alias `ClaudeCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.claude.ClaudeCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.claude).

## Alias `ClaudeCodeReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.claude.ClaudeCodeReviewProfile`](ref:parrot.flows.dev_loop.models.claude).

## Alias `CodeReviewFinding`

Re-exported from [`parrot.flows.dev_loop.models.base.CodeReviewFinding`](ref:parrot.flows.dev_loop.models.base).

## Alias `CodeReviewVerdict`

Re-exported from [`parrot.flows.dev_loop.models.base.CodeReviewVerdict`](ref:parrot.flows.dev_loop.models.base).

## Alias `CodexAdversarialReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.codex.CodexAdversarialReviewProfile`](ref:parrot.flows.dev_loop.models.codex).

## Alias `CodexCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.codex.CodexCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.codex).

## Alias `CodexCodeReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.codex.CodexCodeReviewProfile`](ref:parrot.flows.dev_loop.models.codex).

## Alias `CriterionResult`

Re-exported from [`parrot.flows.dev_loop.models.base.CriterionResult`](ref:parrot.flows.dev_loop.models.base).

## Alias `DevAgentBackend`

Re-exported from [`parrot.flows.dev_loop.models.base.DevAgentBackend`](ref:parrot.flows.dev_loop.models.base).

## Alias `DevAgentPoolConfig`

Re-exported from [`parrot.flows.dev_loop.models.base.DevAgentPoolConfig`](ref:parrot.flows.dev_loop.models.base).

## Alias `DevAgentSpec`

Re-exported from [`parrot.flows.dev_loop.models.base.DevAgentSpec`](ref:parrot.flows.dev_loop.models.base).

## Alias `DevelopmentOutput`

Re-exported from [`parrot.flows.dev_loop.models.base.DevelopmentOutput`](ref:parrot.flows.dev_loop.models.base).

## Alias `DispatchEvent`

Re-exported from [`parrot.flows.dev_loop.models.base.DispatchEvent`](ref:parrot.flows.dev_loop.models.base).

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.base.DispatchLabels`](ref:parrot.flows.dev_loop.models.base).

## Alias `FeatureBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.FeatureBrief`](ref:parrot.flows.dev_loop.models.base).

## Alias `FeedbackDecision`

Re-exported from [`parrot.flows.dev_loop.models.base.FeedbackDecision`](ref:parrot.flows.dev_loop.models.base).

## Alias `FlowtaskCriterion`

Re-exported from [`parrot.flows.dev_loop.models.base.FlowtaskCriterion`](ref:parrot.flows.dev_loop.models.base).

## Alias `GeminiCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.gemini.GeminiCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.gemini).

## Alias `GoogleCodingDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.google_coding.GoogleCodingDispatchProfile`](ref:parrot.flows.dev_loop.models.google_coding).

## Alias `GoogleCompatCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.google_compat.GoogleCompatCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.google_compat).

## Alias `GrokCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.grok.GrokCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.grok).

## Alias `JudgeBackend`

Re-exported from [`parrot.flows.dev_loop.models.base.JudgeBackend`](ref:parrot.flows.dev_loop.models.base).

## Alias `JudgePanelConfig`

Re-exported from [`parrot.flows.dev_loop.models.base.JudgePanelConfig`](ref:parrot.flows.dev_loop.models.base).

## Alias `JudgeSpec`

Re-exported from [`parrot.flows.dev_loop.models.base.JudgeSpec`](ref:parrot.flows.dev_loop.models.base).

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.llm).

## Alias `LogSource`

Re-exported from [`parrot.flows.dev_loop.models.base.LogSource`](ref:parrot.flows.dev_loop.models.base).

## Alias `ManualCriterion`

Re-exported from [`parrot.flows.dev_loop.models.base.ManualCriterion`](ref:parrot.flows.dev_loop.models.base).

## Alias `MoonshotCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.moonshot.MoonshotCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.moonshot).

## Alias `NovaAdversarialReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.nova.NovaAdversarialReviewProfile`](ref:parrot.flows.dev_loop.models.nova).

## Alias `NovaCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.nova.NovaCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.nova).

## Alias `NovaMechanicalProfile`

Re-exported from [`parrot.flows.dev_loop.models.nova.NovaMechanicalProfile`](ref:parrot.flows.dev_loop.models.nova).

## Alias `PerspectiveSynthesis`

Re-exported from [`parrot.flows.dev_loop.models.base.PerspectiveSynthesis`](ref:parrot.flows.dev_loop.models.base).

## Alias `PlannerOutput`

Re-exported from [`parrot.flows.dev_loop.models.base.PlannerOutput`](ref:parrot.flows.dev_loop.models.base).

## Alias `QAReport`

Re-exported from [`parrot.flows.dev_loop.models.base.QAReport`](ref:parrot.flows.dev_loop.models.base).

## Alias `RepoSpec`

Re-exported from [`parrot.flows.dev_loop.models.base.RepoSpec`](ref:parrot.flows.dev_loop.models.base).

## Alias `ResearchOutput`

Re-exported from [`parrot.flows.dev_loop.models.base.ResearchOutput`](ref:parrot.flows.dev_loop.models.base).

## Alias `RevisionBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.RevisionBrief`](ref:parrot.flows.dev_loop.models.base).

## Alias `SeatUsageSummary`

Re-exported from [`parrot.flows.dev_loop.models.base.SeatUsageSummary`](ref:parrot.flows.dev_loop.models.base).

## Alias `ShellCriterion`

Re-exported from [`parrot.flows.dev_loop.models.base.ShellCriterion`](ref:parrot.flows.dev_loop.models.base).

## Alias `SynthesisReport`

Re-exported from [`parrot.flows.dev_loop.models.base.SynthesisReport`](ref:parrot.flows.dev_loop.models.base).

## Alias `TaskScopedBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.TaskScopedBrief`](ref:parrot.flows.dev_loop.models.base).

## Alias `TriageBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.TriageBrief`](ref:parrot.flows.dev_loop.models.base).

## Alias `TriageReport`

Re-exported from [`parrot.flows.dev_loop.models.base.TriageReport`](ref:parrot.flows.dev_loop.models.base).

## Alias `WorkBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.WorkBrief`](ref:parrot.flows.dev_loop.models.base).

## Alias `WorkKind`

Re-exported from [`parrot.flows.dev_loop.models.base.WorkKind`](ref:parrot.flows.dev_loop.models.base).

## Alias `WorkerSummary`

Re-exported from [`parrot.flows.dev_loop.models.base.WorkerSummary`](ref:parrot.flows.dev_loop.models.base).

## Alias `ZaiCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.zai.ZaiCodeDispatchProfile`](ref:parrot.flows.dev_loop.models.zai).

## Alias `default_judge_panel`

Re-exported from [`parrot.flows.dev_loop.models.base.default_judge_panel`](ref:parrot.flows.dev_loop.models.base).

## Alias `parse_brief`

Re-exported from [`parrot.flows.dev_loop.models.base.parse_brief`](ref:parrot.flows.dev_loop.models.base).
