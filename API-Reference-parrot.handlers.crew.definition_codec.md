# parrot.handlers.crew.definition_codec

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/handlers/crew/definition_codec.py)

Shared compatibility codec for stored crew definitions.

## Alias `AgentDefinition`

Re-exported from [`parrot.handlers.crew.models.AgentDefinition`](API-Reference-parrot.handlers.crew.models).

## Alias `CrewDefinition`

Re-exported from [`parrot.handlers.crew.models.CrewDefinition`](API-Reference-parrot.handlers.crew.models).

## Alias `FlowRelation`

Re-exported from [`parrot.handlers.crew.models.FlowRelation`](API-Reference-parrot.handlers.crew.models).

## Alias `ToolNodeDefinition`

Re-exported from [`parrot.handlers.crew.models.ToolNodeDefinition`](API-Reference-parrot.handlers.crew.models).

## Function `crew_definition_from_dict`

Parse ISO timestamps, strip unknown keys, and validate the stored document.

`crew_definition_from_dict(crew_dict: dict[str, Any], logger: logging.Logger) -> CrewDefinition`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew_dict` | `dict[str, Any]` |  | Decoded stored crew definition. |
| `logger` | `logging.Logger` |  | Logger used to report schema drift. |

Returns: `CrewDefinition` — The validated crew definition.

Raises:

- `ValueError` — If the stored data is incompatible with ``CrewDefinition``.

## Function `crew_definition_to_document`

Return the JSON-compatible definition without double encoding.

`crew_definition_to_document(crew: CrewDefinition) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew` | `CrewDefinition` |  | Crew definition to encode. |

Returns: `dict[str, Any]` — JSON-compatible crew document.

## Function `strip_unknown_keys`

Copy declared root/nested fields and preserve existing drift warnings.

`strip_unknown_keys(crew_dict: dict[str, Any], crew_id: str, logger: logging.Logger) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `crew_dict` | `dict[str, Any]` |  | The decoded stored document. |
| `crew_id` | `str` |  | Crew identifier, for the log message. |
| `logger` | `logging.Logger` |  | Logger used to report schema drift. |

Returns: `dict[str, Any]` — A copy carrying only fields declared by the crew definition models.
