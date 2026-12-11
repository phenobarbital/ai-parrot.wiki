# parrot_tools.codeinterpreter.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-tools/src/parrot_tools/codeinterpreter/models.py)

## Class `BaseCodeResponse`

Modelo base para todas las respuestas del CodeInterpreterTool

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `operation_id` | `UUID` |  | Identificador único de la operación |
| `timestamp` | `datetime` |  | Timestamp de ejecución en UTC |
| `operation_type` | `OperationType` |  | Tipo de operación realizada |
| `status` | `ExecutionStatus` |  | Estado de ejecución de la operación |
| `execution_time_ms` | `int` |  | Tiempo de ejecución en milisegundos |
| `code_hash` | `str` |  | SHA-256 hash del código analizado |
| `language` | `str` | `'python'` | Lenguaje del código analizado |
| `error_message` | `Optional[str]` |  | Mensaje de error si status es FAILED |
| `warnings` | `List[str]` |  | Advertencias generadas durante la ejecución |

## Class `BugIssue`

Issue o bug potencial identificado

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `severity` | `Severity` |  | Severidad del issue |
| `category` | `str` |  | Categoría del bug (logic, exception_handling, etc.) |
| `title` | `str` |  | Título conciso del issue |
| `location` | `CodeReference` |  | Ubicación exacta del problema |
| `description` | `str` |  | Explicación detallada del problema |
| `trigger_scenario` | `str` |  | Escenario específico que triggerea el bug |
| `expected_behavior` | `str` |  | Comportamiento esperado correcto |
| `actual_behavior` | `str` |  | Comportamiento observable incorrecto |
| `suggested_fix` | `str` |  | Código o descripción de la solución propuesta |
| `fix_diff` | `Optional[str]` |  | Diff del cambio propuesto si está disponible |
| `alternative_solutions` | `List[str]` |  | Soluciones alternativas con trade-offs |
| `impact_analysis` | `str` |  | Análisis del impacto del bug |
| `likelihood` | `Literal['high', 'medium', 'low']` |  | Probabilidad de que se manifieste en producción |

## Class `ClassComponent`

Información sobre una clase identificada en el código

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Nombre de la clase |
| `purpose` | `str` |  | Propósito de la clase |
| `attributes` | `Dict[str, str]` |  | Mapping de nombre de atributo a descripción con tipo |
| `methods` | `List[str]` |  | Lista de métodos públicos con descripciones concisas |
| `inheritance` | `List[str]` |  | Clases padre de las que hereda |
| `relationships` | `Dict[str, str]` |  | Relaciones con otras clases (composición, agregación) |
| `location` | `CodeReference` |  | Ubicación en el código fuente |

## Class `CodeAnalysisResponse`

Respuesta completa para operación de análisis de código

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `operation_type` | `Literal[OperationType.ANALYZE]` |  |
| `executive_summary` | `str` |  |
| `detailed_purpose` | `str` |  |
| `functions` | `List[FunctionComponent]` |  |
| `classes` | `List[ClassComponent]` |  |
| `dependencies` | `List[Dependency]` |  |
| `complexity_metrics` | `ComplexityMetrics` |  |
| `quality_observations` | `List[QualityObservation]` |  |

## Class `CodeFlowStep`

Paso individual en el flujo de ejecución

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `step_number` | `int` |  | Número del paso en secuencia |
| `location` | `CodeReference` |  | Ubicación del paso en código |
| `description` | `str` |  | Descripción de qué hace este paso |
| `purpose` | `str` |  | Propósito del paso en el algoritmo mayor |
| `data_transformation` | `Optional[str]` |  | Cómo se transforman los datos en este paso |

## Class `CodeReference`

Referencias a ubicaciones específicas en código fuente

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `file_path` | `Optional[str]` |  | Ruta al archivo fuente, si está disponible |
| `start_line` | `int` |  | Línea inicial (1-indexed) |
| `end_line` | `int` |  | Línea final (1-indexed) |
| `code_snippet` | `str` |  | Fragmento de código referenciado |

### Method `CodeReference.validate_line_range`

`validate_line_range(v, info)`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `v` |  |  |  |
| `info` |  |  |  |

## Class `ComplexityMetrics`

Métricas de complejidad del código

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `cyclomatic_complexity` | `int` |  | Complejidad ciclomática calculada |
| `lines_of_code` | `int` |  | Líneas de código (excluyendo comentarios y blanks) |
| `cognitive_complexity` | `Optional[int]` |  | Score de complejidad cognitiva |
| `maintainability_index` | `Optional[float]` |  | Índice de mantenibilidad (0-100) |

## Class `ConceptExplanation`

Explicación de un concepto técnico utilizado

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `concept_name` | `str` |  | Nombre del concepto técnico |
| `simplified_explanation` | `str` |  | Explicación simplificada del concepto |
| `code_example` | `Optional[str]` |  | Ejemplo de código simplificado |
| `usage_in_analyzed_code` | `str` |  | Cómo se usa el concepto en el código analizado |

## Class `CoverageGap`

Brecha en cobertura de tests

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `location` | `CodeReference` |  | Ubicación del código no cubierto |
| `gap_type` | `Literal['branch', 'line', 'condition']` |  | Tipo de brecha en cobertura |
| `description` | `str` |  | Descripción de qué no está cubierto |
| `suggested_test` | `Optional[str]` |  | Sugerencia de test adicional |

## Class `DebugResponse`

Respuesta completa para operación de detección de bugs

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `operation_type` | `Literal[OperationType.DEBUG]` |  |
| `issues_found` | `List[BugIssue]` |  |
| `critical_count` | `int` |  |
| `high_count` | `int` |  |
| `medium_count` | `int` |  |
| `low_count` | `int` |  |
| `static_analysis_results` | `Optional[Dict[str, Any]]` |  |
| `priority_order` | `List[int]` |  |

## Class `Dependency`

Información sobre una dependencia externa

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Nombre del módulo o paquete |
| `version` | `Optional[str]` |  | Versión específica si es detectable |
| `dependency_type` | `Literal['stdlib', 'third_party', 'internal']` |  | Tipo de dependencia |
| `usage_description` | `str` |  | Cómo se utiliza la dependencia |
| `coupling_level` | `Literal['tight', 'moderate', 'loose']` |  | Nivel de acoplamiento |

## Class `DocstringFormat`

Formatos soportados de docstrings

## Class `DocumentationResponse`

Respuesta completa para operación de generación de documentación

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `operation_type` | `Literal[OperationType.DOCUMENT]` |  |
| `docstring_format` | `DocstringFormat` |  |
| `modified_code` | `str` |  |
| `documented_elements` | `List[DocumentedElement]` |  |
| `module_documentation` | `Optional[str]` |  |
| `documentation_coverage` | `float` |  |
| `saved_files` | `List[str]` |  |

## Class `DocumentedElement`

Elemento individual que ha sido documentado

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `element_type` | `Literal['function', 'class', 'method', 'module']` |  | Tipo de elemento documentado |
| `element_name` | `str` |  | Nombre del elemento |
| `location` | `CodeReference` |  | Ubicación en el código fuente |
| `generated_docstring` | `str` |  | Docstring generado |
| `justification` | `Optional[str]` |  | Justificación de decisiones no obvias |
| `cross_references` | `List[str]` |  | Referencias a otros elementos relacionados |

## Class `ExecutionStatus`

Estados posibles de ejecución

## Class `ExplanationResponse`

Respuesta completa para operación de explicación de código

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `operation_type` | `Literal[OperationType.EXPLAIN]` |  |
| `analogy` | `Optional[str]` |  |
| `high_level_summary` | `str` |  |
| `execution_flow` | `List[CodeFlowStep]` |  |
| `key_concepts` | `List[ConceptExplanation]` |  |
| `data_structures_used` | `Dict[str, str]` |  |
| `algorithm_description` | `Optional[str]` |  |
| `complexity_analysis` | `Optional[str]` |  |
| `visualization` | `Optional[str]` |  |
| `user_expertise_level` | `Literal['beginner', 'intermediate', 'advanced']` |  |

## Class `FunctionComponent`

Información sobre una función identificada en el código

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Nombre de la función |
| `signature` | `str` |  | Signatura completa con tipos |
| `purpose` | `str` |  | Propósito de la función |
| `parameters` | `Dict[str, str]` |  | Mapping de nombre de parámetro a descripción |
| `return_type` | `str` |  | Tipo de retorno |
| `return_description` | `str` |  | Descripción del valor de retorno |
| `side_effects` | `List[str]` |  | Side effects observables |
| `location` | `CodeReference` |  | Ubicación en el código fuente |

## Class `GeneratedTest`

Información sobre un test generado

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Nombre descriptivo del test |
| `test_type` | `TestType` |  | Tipo de test |
| `test_code` | `str` |  | Código fuente completo del test |
| `fixtures_required` | `List[str]` |  | Fixtures requeridas para ejecutar el test |
| `dependencies` | `List[str]` |  | Dependencias adicionales para el test |
| `estimated_coverage` | `float` |  | Porcentaje estimado de cobertura |
| `covers_lines` | `List[int]` |  | Líneas del código original cubiertas |
| `is_edge_case` | `bool` | `False` | Si el test cubre un edge case |

## Class `OperationType`

Tipos de operaciones soportadas por el CodeInterpreterTool

## Class `QualityObservation`

Observación sobre calidad del código

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `category` | `Literal['strength', 'improvement']` |  | Si es una fortaleza o área de mejora |
| `title` | `str` |  | Título conciso de la observación |
| `description` | `str` |  | Descripción detallada y específica |
| `impact` | `Literal['high', 'medium', 'low']` |  | Impacto de la observación |
| `actionable_suggestion` | `Optional[str]` |  | Sugerencia accionable si es mejora |

## Class `Severity`

Niveles de severidad para issues detectados

## Class `TestGenerationResponse`

Respuesta completa para operación de generación de tests

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `operation_type` | `Literal[OperationType.TEST]` |  |
| `test_framework` | `str` |  |
| `generated_tests` | `List[GeneratedTest]` |  |
| `test_file_path` | `Optional[str]` |  |
| `overall_coverage` | `float` |  |
| `coverage_gaps` | `List[CoverageGap]` |  |
| `setup_instructions` | `Optional[str]` |  |
| `saved_files` | `List[str]` |  |

## Class `TestType`

Tipos de tests generados
