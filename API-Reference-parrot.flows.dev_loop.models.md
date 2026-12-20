# parrot.flows.dev_loop.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/flows/dev_loop/models/__init__.py)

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

Re-exported from [`parrot.flows.dev_loop.models.base.AcceptanceCriterion`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `AdversarialFinding`

Re-exported from [`parrot.flows.dev_loop.models.base.AdversarialFinding`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `Brief`

Re-exported from [`parrot.flows.dev_loop.models.base.Brief`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `BugBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.BugBrief`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `ChangeSet`

Re-exported from [`parrot.flows.dev_loop.models.base.ChangeSet`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `ChangedFile`

Re-exported from [`parrot.flows.dev_loop.models.base.ChangedFile`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `ClaudeCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.claude.ClaudeCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.claude).

## Alias `ClaudeCodeReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.claude.ClaudeCodeReviewProfile`](API-Reference-parrot.flows.dev_loop.models.claude).

## Alias `CodeReviewFinding`

Re-exported from [`parrot.flows.dev_loop.models.base.CodeReviewFinding`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `CodeReviewVerdict`

Re-exported from [`parrot.flows.dev_loop.models.base.CodeReviewVerdict`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `CodexAdversarialReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.codex.CodexAdversarialReviewProfile`](API-Reference-parrot.flows.dev_loop.models.codex).

## Alias `CodexCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.codex.CodexCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.codex).

## Alias `CodexCodeReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.codex.CodexCodeReviewProfile`](API-Reference-parrot.flows.dev_loop.models.codex).

## Alias `CriterionResult`

Re-exported from [`parrot.flows.dev_loop.models.base.CriterionResult`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `DevAgentBackend`

Re-exported from [`parrot.flows.dev_loop.models.base.DevAgentBackend`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `DevAgentPoolConfig`

Re-exported from [`parrot.flows.dev_loop.models.base.DevAgentPoolConfig`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `DevAgentSpec`

Re-exported from [`parrot.flows.dev_loop.models.base.DevAgentSpec`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `DevelopmentOutput`

Re-exported from [`parrot.flows.dev_loop.models.base.DevelopmentOutput`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `DispatchEvent`

Re-exported from [`parrot.flows.dev_loop.models.base.DispatchEvent`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `DispatchLabels`

Re-exported from [`parrot.flows.dev_loop.models.base.DispatchLabels`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `FeatureBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.FeatureBrief`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `FeedbackDecision`

Re-exported from [`parrot.flows.dev_loop.models.base.FeedbackDecision`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `FlowtaskCriterion`

Re-exported from [`parrot.flows.dev_loop.models.base.FlowtaskCriterion`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `GeminiCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.gemini.GeminiCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.gemini).

## Alias `GoogleAntigravityDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.google_antigravity.GoogleAntigravityDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.google_antigravity).

## Alias `GoogleCodingDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.google_coding.GoogleCodingDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.google_coding).

## Alias `GoogleCompatCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.google_compat.GoogleCompatCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.google_compat).

## Alias `GrokCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.grok.GrokCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.grok).

## Alias `JudgeBackend`

Re-exported from [`parrot.flows.dev_loop.models.base.JudgeBackend`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `JudgePanelConfig`

Re-exported from [`parrot.flows.dev_loop.models.base.JudgePanelConfig`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `JudgeSpec`

Re-exported from [`parrot.flows.dev_loop.models.base.JudgeSpec`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.llm.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.llm).

## Alias `LogSource`

Re-exported from [`parrot.flows.dev_loop.models.base.LogSource`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `ManualCriterion`

Re-exported from [`parrot.flows.dev_loop.models.base.ManualCriterion`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `MoonshotCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.moonshot.MoonshotCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.moonshot).

## Alias `NovaAdversarialReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.nova.NovaAdversarialReviewProfile`](API-Reference-parrot.flows.dev_loop.models.nova).

## Alias `NovaCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.nova.NovaCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.nova).

## Alias `NovaMechanicalProfile`

Re-exported from [`parrot.flows.dev_loop.models.nova.NovaMechanicalProfile`](API-Reference-parrot.flows.dev_loop.models.nova).

## Alias `PerspectiveSynthesis`

Re-exported from [`parrot.flows.dev_loop.models.base.PerspectiveSynthesis`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `PlannerOutput`

Re-exported from [`parrot.flows.dev_loop.models.base.PlannerOutput`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `QAReport`

Re-exported from [`parrot.flows.dev_loop.models.base.QAReport`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `RepoSpec`

Re-exported from [`parrot.flows.dev_loop.models.base.RepoSpec`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `ResearchOutput`

Re-exported from [`parrot.flows.dev_loop.models.base.ResearchOutput`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `RevisionBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.RevisionBrief`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `SeatUsageSummary`

Re-exported from [`parrot.flows.dev_loop.models.base.SeatUsageSummary`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `ShellCriterion`

Re-exported from [`parrot.flows.dev_loop.models.base.ShellCriterion`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `SynthesisReport`

Re-exported from [`parrot.flows.dev_loop.models.base.SynthesisReport`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `TaskScopedBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.TaskScopedBrief`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `TriageBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.TriageBrief`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `TriageReport`

Re-exported from [`parrot.flows.dev_loop.models.base.TriageReport`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `WorkBrief`

Re-exported from [`parrot.flows.dev_loop.models.base.WorkBrief`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `WorkKind`

Re-exported from [`parrot.flows.dev_loop.models.base.WorkKind`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `WorkerSummary`

Re-exported from [`parrot.flows.dev_loop.models.base.WorkerSummary`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `ZaiCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.zai.ZaiCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models.zai).

## Alias `default_judge_panel`

Re-exported from [`parrot.flows.dev_loop.models.base.default_judge_panel`](API-Reference-parrot.flows.dev_loop.models.base).

## Alias `parse_brief`

Re-exported from [`parrot.flows.dev_loop.models.base.parse_brief`](API-Reference-parrot.flows.dev_loop.models.base).
