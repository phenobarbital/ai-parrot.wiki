# parrot.bots.flows.flow.cel_evaluator

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/bots/flows/flow/cel_evaluator.py)

CEL Predicate Evaluator for AgentsFlow transition conditions.

Uses cel-python to compile and evaluate Common Expression Language (CEL)
expressions as flow transition predicates. CEL provides safe, sandboxed
evaluation without arbitrary code execution risks.

Example::

    >>> evaluator = CELPredicateEvaluator('result.decision == "pizza"')
    >>> evaluator({"decision": "pizza"})
    True
    >>> evaluator({"decision": "sushi"})
    False

## Class `CELPredicateEvaluator`

Evaluate CEL expression strings as flow transition predicates.

CEL (Common Expression Language) provides safe, sandboxed evaluation
without arbitrary code execution risks. Expressions are compiled once
on construction and can be evaluated many times with different inputs.

Example::

    >>> evaluator = CELPredicateEvaluator('result.confidence > 0.8')
    >>> evaluator({"confidence": 0.95})
    True
    >>> evaluator({"confidence": 0.5})
    False

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expression` | `str` |  | CEL expression string. |
