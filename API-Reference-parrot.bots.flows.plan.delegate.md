# parrot.bots.flows.plan.delegate

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/bots/flows/plan/delegate/__init__.py)

Tool-call delegate for ExecutionPlans (FEAT-590).

Protocol symbols import eagerly; the node and the backends resolve lazily so
importing the plan package never pulls ``needle`` or opens sockets (AC14).

## Alias `DelegateBackendError`

Re-exported from [`parrot.bots.flows.plan.delegate.protocol.DelegateBackendError`](API-Reference-parrot.bots.flows.plan.delegate.protocol).

## Alias `DelegateTrace`

Re-exported from [`parrot.bots.flows.plan.delegate.protocol.DelegateTrace`](API-Reference-parrot.bots.flows.plan.delegate.protocol).

## Alias `DelegateTraceSink`

Re-exported from [`parrot.bots.flows.plan.delegate.protocol.DelegateTraceSink`](API-Reference-parrot.bots.flows.plan.delegate.protocol).

## Alias `JsonlTraceSink`

Re-exported from [`parrot.bots.flows.plan.delegate.protocol.JsonlTraceSink`](API-Reference-parrot.bots.flows.plan.delegate.protocol).

## Alias `ToolCallDelegate`

Re-exported from [`parrot.bots.flows.plan.delegate.protocol.ToolCallDelegate`](API-Reference-parrot.bots.flows.plan.delegate.protocol).

## Alias `ToolCallProposal`

Re-exported from [`parrot.bots.flows.plan.delegate.protocol.ToolCallProposal`](API-Reference-parrot.bots.flows.plan.delegate.protocol).

## Alias `ToolSpec`

Re-exported from [`parrot.bots.flows.plan.delegate.protocol.ToolSpec`](API-Reference-parrot.bots.flows.plan.delegate.protocol).

## Alias `tool_specs`

Re-exported from [`parrot.bots.flows.plan.delegate.protocol.tool_specs`](API-Reference-parrot.bots.flows.plan.delegate.protocol).
