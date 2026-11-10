# parrot_tools.codeinterpreter

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-tools/src/parrot_tools/codeinterpreter/__init__.py)

CodeInterpreterTool - Agent-as-Tool for comprehensive code analysis.

This package provides a Parrot Tool for analyzing, documenting,
testing, debugging, and explaining Python code.

Main components:
- CodeInterpreterTool: Main Parrot tool class (inherits from AbstractTool)
- Response models: Pydantic models for structured outputs
- Isolated execution: Docker-based code execution environment
- Internal tools: Static analysis, execution, and file operations

## Alias `BaseCodeResponse`

Re-exported from [`parrot_tools.codeinterpreter.models.BaseCodeResponse`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `BugIssue`

Re-exported from [`parrot_tools.codeinterpreter.models.BugIssue`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `ClassComponent`

Re-exported from [`parrot_tools.codeinterpreter.models.ClassComponent`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `CodeAnalysisResponse`

Re-exported from [`parrot_tools.codeinterpreter.models.CodeAnalysisResponse`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `CodeFlowStep`

Re-exported from [`parrot_tools.codeinterpreter.models.CodeFlowStep`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `CodeInterpreterArgs`

Re-exported from [`parrot_tools.codeinterpreter.tool.CodeInterpreterArgs`](API-Reference-parrot_tools.codeinterpreter.tool).

## Alias `CodeInterpreterTool`

Re-exported from [`parrot_tools.codeinterpreter.tool.CodeInterpreterTool`](API-Reference-parrot_tools.codeinterpreter.tool).

## Alias `CodeReference`

Re-exported from [`parrot_tools.codeinterpreter.models.CodeReference`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `ComplexityMetrics`

Re-exported from [`parrot_tools.codeinterpreter.models.ComplexityMetrics`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `ConceptExplanation`

Re-exported from [`parrot_tools.codeinterpreter.models.ConceptExplanation`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `CoverageGap`

Re-exported from [`parrot_tools.codeinterpreter.models.CoverageGap`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `DebugResponse`

Re-exported from [`parrot_tools.codeinterpreter.models.DebugResponse`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `Dependency`

Re-exported from [`parrot_tools.codeinterpreter.models.Dependency`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `DocstringFormat`

Re-exported from [`parrot_tools.codeinterpreter.models.DocstringFormat`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `DocumentationResponse`

Re-exported from [`parrot_tools.codeinterpreter.models.DocumentationResponse`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `DocumentedElement`

Re-exported from [`parrot_tools.codeinterpreter.models.DocumentedElement`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `ExecutionResult`

Re-exported from [`parrot_tools.codeinterpreter.executor.ExecutionResult`](API-Reference-parrot_tools.codeinterpreter.executor).

## Alias `ExecutionStatus`

Re-exported from [`parrot_tools.codeinterpreter.models.ExecutionStatus`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `ExplanationResponse`

Re-exported from [`parrot_tools.codeinterpreter.models.ExplanationResponse`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `FileOperationsTool`

Re-exported from [`parrot_tools.codeinterpreter.internals.FileOperationsTool`](API-Reference-parrot_tools.codeinterpreter.internals).

## Alias `FunctionComponent`

Re-exported from [`parrot_tools.codeinterpreter.models.FunctionComponent`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `GeneratedTest`

Re-exported from [`parrot_tools.codeinterpreter.models.GeneratedTest`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `IsolatedExecutor`

Re-exported from [`parrot_tools.codeinterpreter.executor.IsolatedExecutor`](API-Reference-parrot_tools.codeinterpreter.executor).

## Alias `OperationType`

Re-exported from [`parrot_tools.codeinterpreter.models.OperationType`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `PythonExecutionTool`

Re-exported from [`parrot_tools.codeinterpreter.internals.PythonExecutionTool`](API-Reference-parrot_tools.codeinterpreter.internals).

## Alias `QualityObservation`

Re-exported from [`parrot_tools.codeinterpreter.models.QualityObservation`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `Severity`

Re-exported from [`parrot_tools.codeinterpreter.models.Severity`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `StaticAnalysisTool`

Re-exported from [`parrot_tools.codeinterpreter.internals.StaticAnalysisTool`](API-Reference-parrot_tools.codeinterpreter.internals).

## Alias `SubprocessExecutor`

Re-exported from [`parrot_tools.codeinterpreter.executor.SubprocessExecutor`](API-Reference-parrot_tools.codeinterpreter.executor).

## Alias `TestGenerationResponse`

Re-exported from [`parrot_tools.codeinterpreter.models.TestGenerationResponse`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `TestType`

Re-exported from [`parrot_tools.codeinterpreter.models.TestType`](API-Reference-parrot_tools.codeinterpreter.models).

## Alias `calculate_code_hash`

Re-exported from [`parrot_tools.codeinterpreter.internals.calculate_code_hash`](API-Reference-parrot_tools.codeinterpreter.internals).

## Alias `create_executor`

Re-exported from [`parrot_tools.codeinterpreter.executor.create_executor`](API-Reference-parrot_tools.codeinterpreter.executor).
