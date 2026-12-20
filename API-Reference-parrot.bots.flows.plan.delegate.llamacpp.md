# parrot.bots.flows.plan.delegate.llamacpp

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.0/packages/ai-parrot/src/parrot/bots/flows/plan/delegate/llamacpp.py)

``LlamaCppDelegate`` — grammar-constrained tool proposals from ``llama-server`` (FEAT-590).

## Class `LlamaCppDelegate`

HTTP client for ``llama-server --parallel N``; natively async, no pool.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base_url` | `str` |  |  |
| `model` | `Optional[str]` | `None` |  |
| `max_tools` | `int` | `5` |  |
| `max_input_chars` | `int` | `4000` |  |
| `timeout` | `float` | `30.0` |  |
| `use_logprobs` | `bool` | `False` |  |

### Method `LlamaCppDelegate.propose_call`

Propose one call; ``name=None`` when the model takes the decline branch.

`propose_call(instruction: str, tools: Sequence[ToolSpec], facts: Optional[Mapping[str, str]] = None) -> ToolCallProposal`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `instruction` | `str` |  |  |
| `tools` | `Sequence[ToolSpec]` |  |  |
| `facts` | `Optional[Mapping[str, str]]` | `None` |  |

Returns: `ToolCallProposal`

### Method `LlamaCppDelegate.extract`

Constrained extraction of a short text into ``schema``; ``None`` if nothing fits.

`extract(text: str, schema: Union[Type[BaseModel], Dict[str, Any]]) -> Optional[Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |
| `schema` | `Union[Type[BaseModel], Dict[str, Any]]` |  |  |

Returns: `Optional[Dict[str, Any]]`

### Method `LlamaCppDelegate.aclose`

Close the HTTP session. Idempotent.

`aclose() -> None`
