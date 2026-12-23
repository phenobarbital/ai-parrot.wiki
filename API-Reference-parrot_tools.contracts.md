# parrot_tools.contracts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-tools/src/parrot_tools/contracts/__init__.py)

Contracts answering layer — toolkit, agents, flow and jobs (FEAT-539).

The core data plane lives in ``parrot.knowledge.contracts``; this satellite
package owns everything agent-facing: deterministic authorized retrieval,
the citation verifier, the shared answer service, the toolkit, the ReAct
agent, the fixed answer flow, the watcher jobs and the operator CLI.

Retrieval is LLM-free by construction and every protected read passes the
same authorization gate.

## Alias `AuthorizationDenied`

Re-exported from [`parrot_tools.contracts.retrieval.AuthorizationDenied`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `Clarification`

Re-exported from [`parrot_tools.contracts.retrieval.Clarification`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `ContractRetrieval`

Re-exported from [`parrot_tools.contracts.retrieval.ContractRetrieval`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `MAX_TOP_K`

Re-exported from [`parrot_tools.contracts.retrieval.MAX_TOP_K`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `PATTERNS`

Re-exported from [`parrot_tools.contracts.retrieval.PATTERNS`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `PatternPlan`

Re-exported from [`parrot_tools.contracts.retrieval.PatternPlan`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `READ_ROLES`

Re-exported from [`parrot_tools.contracts.retrieval.READ_ROLES`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `RequestContext`

Re-exported from [`parrot_tools.contracts.retrieval.RequestContext`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `RetrievalResult`

Re-exported from [`parrot_tools.contracts.retrieval.RetrievalResult`](API-Reference-parrot_tools.contracts.retrieval).

## Alias `classify`

Re-exported from [`parrot_tools.contracts.retrieval.classify`](API-Reference-parrot_tools.contracts.retrieval).
