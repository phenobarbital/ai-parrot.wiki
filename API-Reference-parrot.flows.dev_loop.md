# parrot.flows.dev_loop

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/__init__.py)

Dev-loop orchestration flow (FEAT-129).

An eight-node ``AgentsFlow`` (IntentClassifier → [BugIntake] → Research →
Development → QA → DeploymentHandoff → Close, with FailureHandler as the
failure/on-error terminal path) that takes a work brief and produces a PR
plus a Jira ticket transitioned to "Ready to
Deploy". See ``sdd/specs/dev-loop-orchestration.spec.md`` for the full
spec. Runs are hosted by :class:`DevLoopRunner`, which enforces the
``FLOW_MAX_CONCURRENT_RUNS`` cap.

The public names below are resolved lazily (PEP 562): importing a submodule such as
``parrot.flows.dev_loop.sdd_coder`` must not load the runner, the dispatchers or navconfig
(FEAT-633 R9 — the shipped SDD helpers run in repositories without navconfig's ``env/`` tree).

## Alias `AcceptanceCriterion`

Re-exported from [`parrot.flows.dev_loop.models.AcceptanceCriterion`](API-Reference-parrot.flows.dev_loop.models).

## Alias `ActionEnvelope`

Re-exported from [`parrot.flows.dev_loop.session_state.ActionEnvelope`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `ActionOrigin`

Re-exported from [`parrot.flows.dev_loop.session_state.ActionOrigin`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `AdversarialFinding`

Re-exported from [`parrot.flows.dev_loop.models.AdversarialFinding`](API-Reference-parrot.flows.dev_loop.models).

## Alias `ApprovalGate`

Re-exported from [`parrot.flows.dev_loop.session_state.ApprovalGate`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `BugBrief`

Re-exported from [`parrot.flows.dev_loop.models.BugBrief`](API-Reference-parrot.flows.dev_loop.models).

## Alias `ClaudeCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.ClaudeCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `ClaudeCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.ClaudeCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `CodexAdversarialReviewProfile`

Re-exported from [`parrot.flows.dev_loop.models.CodexAdversarialReviewProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `CodexCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.CodexCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `CodexCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.CodexCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `CriterionResult`

Re-exported from [`parrot.flows.dev_loop.models.CriterionResult`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DevAgentBackend`

Re-exported from [`parrot.flows.dev_loop.models.DevAgentBackend`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DevAgentPoolConfig`

Re-exported from [`parrot.flows.dev_loop.models.DevAgentPoolConfig`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DevAgentSpec`

Re-exported from [`parrot.flows.dev_loop.models.DevAgentSpec`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DevLoopAction`

Re-exported from [`parrot.flows.dev_loop.session_state.DevLoopAction`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `DevLoopCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.DevLoopCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `DevLoopRunner`

Re-exported from [`parrot.flows.dev_loop.runner.DevLoopRunner`](API-Reference-parrot.flows.dev_loop.runner).

## Alias `DevLoopSessionState`

Re-exported from [`parrot.flows.dev_loop.session_state.DevLoopSessionState`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `DevelopmentOutput`

Re-exported from [`parrot.flows.dev_loop.models.DevelopmentOutput`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchEvent`

Re-exported from [`parrot.flows.dev_loop.models.DispatchEvent`](API-Reference-parrot.flows.dev_loop.models).

## Alias `DispatchExecutionError`

Re-exported from [`parrot.flows.dev_loop.dispatchers.DispatchExecutionError`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `DispatchOutputValidationError`

Re-exported from [`parrot.flows.dev_loop.dispatchers.DispatchOutputValidationError`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `FlowEventPublisher`

Re-exported from [`parrot.flows.dev_loop.flow.FlowEventPublisher`](API-Reference-parrot.flows.dev_loop.flow).

## Alias `FlowStreamMultiplexer`

Re-exported from [`parrot.flows.dev_loop.streaming.FlowStreamMultiplexer`](API-Reference-parrot.flows.dev_loop.streaming).

## Alias `FlowtaskCriterion`

Re-exported from [`parrot.flows.dev_loop.models.FlowtaskCriterion`](API-Reference-parrot.flows.dev_loop.models).

## Alias `GateAlreadyResolvedError`

Re-exported from [`parrot.flows.dev_loop.session_state.GateAlreadyResolvedError`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `GateNotFoundError`

Re-exported from [`parrot.flows.dev_loop.session_state.GateNotFoundError`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `GeminiCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.GeminiCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `GeminiCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.GeminiCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `GoogleCodingDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.GoogleCodingDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `GoogleCodingDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.GoogleCodingDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `GoogleCompatCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.GoogleCompatCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `GoogleCompatCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.GoogleCompatCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `GrokCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.GrokCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `GrokCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.GrokCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `IntentClassifierNode`

Re-exported from [`parrot.flows.dev_loop.nodes.intent_classifier.IntentClassifierNode`](API-Reference-parrot.flows.dev_loop.nodes.intent_classifier).

## Alias `LLMCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.LLMCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `LLMCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.LLMCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `LogSource`

Re-exported from [`parrot.flows.dev_loop.models.LogSource`](API-Reference-parrot.flows.dev_loop.models).

## Alias `ManualCriterion`

Re-exported from [`parrot.flows.dev_loop.models.ManualCriterion`](API-Reference-parrot.flows.dev_loop.models).

## Alias `MoonshotCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.MoonshotCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `MoonshotCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.MoonshotCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `NovaCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.NovaCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `NovaCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.NovaCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `PerspectiveSynthesis`

Re-exported from [`parrot.flows.dev_loop.models.PerspectiveSynthesis`](API-Reference-parrot.flows.dev_loop.models).

## Alias `QAReport`

Re-exported from [`parrot.flows.dev_loop.models.QAReport`](API-Reference-parrot.flows.dev_loop.models).

## Alias `ResearchOutput`

Re-exported from [`parrot.flows.dev_loop.models.ResearchOutput`](API-Reference-parrot.flows.dev_loop.models).

## Alias `RootAction`

Re-exported from [`parrot.flows.dev_loop.session_state.RootAction`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `RunBundle`

Re-exported from [`parrot.flows.dev_loop.run_bundle.RunBundle`](API-Reference-parrot.flows.dev_loop.run_bundle).

## Alias `RunRegistryState`

Re-exported from [`parrot.flows.dev_loop.session_state.RunRegistryState`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `RunSummary`

Re-exported from [`parrot.flows.dev_loop.session_state.RunSummary`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `SessionHost`

Re-exported from [`parrot.flows.dev_loop.session_state.SessionHost`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `ShellCriterion`

Re-exported from [`parrot.flows.dev_loop.models.ShellCriterion`](API-Reference-parrot.flows.dev_loop.models).

## Alias `Snapshot`

Re-exported from [`parrot.flows.dev_loop.session_state.Snapshot`](API-Reference-parrot.flows.dev_loop.session_state).

## Alias `TaskScopedBrief`

Re-exported from [`parrot.flows.dev_loop.models.TaskScopedBrief`](API-Reference-parrot.flows.dev_loop.models).

## Alias `TriageBrief`

Re-exported from [`parrot.flows.dev_loop.models.TriageBrief`](API-Reference-parrot.flows.dev_loop.models).

## Alias `TriageReport`

Re-exported from [`parrot.flows.dev_loop.models.TriageReport`](API-Reference-parrot.flows.dev_loop.models).

## Alias `WorkBrief`

Re-exported from [`parrot.flows.dev_loop.models.WorkBrief`](API-Reference-parrot.flows.dev_loop.models).

## Alias `WorkerSummary`

Re-exported from [`parrot.flows.dev_loop.models.WorkerSummary`](API-Reference-parrot.flows.dev_loop.models).

## Alias `ZaiCodeDispatchProfile`

Re-exported from [`parrot.flows.dev_loop.models.ZaiCodeDispatchProfile`](API-Reference-parrot.flows.dev_loop.models).

## Alias `ZaiCodeDispatcher`

Re-exported from [`parrot.flows.dev_loop.dispatchers.ZaiCodeDispatcher`](API-Reference-parrot.flows.dev_loop.dispatchers).

## Alias `build_dev_loop_flow`

Re-exported from [`parrot.flows.dev_loop.flow.build_dev_loop_flow`](API-Reference-parrot.flows.dev_loop.flow).

## Alias `build_run_bundle`

Re-exported from [`parrot.flows.dev_loop.run_bundle.build_run_bundle`](API-Reference-parrot.flows.dev_loop.run_bundle).

## Alias `cleanup_worktree`

Re-exported from [`parrot.flows.dev_loop.webhook.cleanup_worktree`](API-Reference-parrot.flows.dev_loop.webhook).

## Alias `flow_stream_ws`

Re-exported from [`parrot.flows.dev_loop.streaming.flow_stream_ws`](API-Reference-parrot.flows.dev_loop.streaming).

## Alias `gate_ttl_for`

Re-exported from [`parrot.flows.dev_loop.runner.gate_ttl_for`](API-Reference-parrot.flows.dev_loop.runner).

## Alias `parse_repo_specs`

Re-exported from [`parrot.flows.dev_loop.config.parse_repo_specs`](API-Reference-parrot.flows.dev_loop.config).

## Alias `register_command_routes`

Re-exported from [`parrot.flows.dev_loop.commands.register_command_routes`](API-Reference-parrot.flows.dev_loop.commands).

## Alias `register_pull_request_webhook`

Re-exported from [`parrot.flows.dev_loop.webhook.register_pull_request_webhook`](API-Reference-parrot.flows.dev_loop.webhook).

## Alias `render_markdown`

Re-exported from [`parrot.flows.dev_loop.run_bundle.render_markdown`](API-Reference-parrot.flows.dev_loop.run_bundle).

## Alias `sweep_finished_worktrees`

Re-exported from [`parrot.flows.dev_loop.webhook.sweep_finished_worktrees`](API-Reference-parrot.flows.dev_loop.webhook).
