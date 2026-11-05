# parrot.outputs.formats.generators.abstract

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-visualizations/src/parrot/outputs/formats/generators/abstract.py)

## Class `AbstractAppGenerator`

Abstract base class for Application Generators.
Handles payload extraction and defines the interface for generation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Any` |  |  |

### Method `AbstractAppGenerator.generate`

Generate the application output.
Returns source code string (for web apps) or Renderable (for terminal).

`generate() -> Any`

Returns: `Any`
