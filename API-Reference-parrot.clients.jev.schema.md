# parrot.clients.jev.schema

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-client-jev/src/parrot/clients/jev/schema.py)

Translate Pydantic output types into System One questions, and answers back.

This is what makes ``JevClient.invoke(prompt, output_type=MyModel)`` work:
Jev cannot fill an arbitrary JSON schema, but every field of a Pydantic model
can be phrased as one typed question.

+----------------------------------------------+-----------+------------------------------------------+
| Field annotation                             | Primitive | Answer coercion                          |
+==============================================+===========+==========================================+
| ``bool``                                     | noul      | ``noul >= threshold``                    |
| ``Literal["a", "b"]`` / ``str``-valued Enum  | choice    | the selected label                       |
| ``int`` / ``float`` + ``criteria=[levels]``  | score     | rounded level for ``int``, raw ``float`` |
+----------------------------------------------+-----------+------------------------------------------+

Question text comes from ``Field(description=...)``. Extra guidance goes in
``Field(json_schema_extra={...})``:

- ``"criteria"``: label → description mapping for choices, ``{"true": ..,
  "false": ..}`` for nouls, or the ordered level list for scores.
- ``"question"``: an explicit :class:`Noul` / :class:`Choice` / :class:`Score`
  (or its ``dict`` form) that overrides the derivation entirely.

Example::

    class Triage(BaseModel):
        category: Literal["billing", "technical", "other"] = Field(
            description="What is this ticket about?"
        )
        urgent: bool = Field(description="Does the customer need an answer today?")
        severity: int = Field(
            description="How badly is the customer affected?",
            json_schema_extra={"criteria": ["Cosmetic", "Degraded", "Blocked"]},
        )

## Attribute `CRITERIA_EXTRA_KEY`

## Alias `Choice`

Re-exported from [`parrot.clients.jev.models.Choice`](API-Reference-parrot.clients.jev.models).

## Alias `ChoiceAnswer`

Re-exported from [`parrot.clients.jev.models.ChoiceAnswer`](API-Reference-parrot.clients.jev.models).

## Alias `JevSchemaError`

Re-exported from [`parrot.clients.jev.exceptions.JevSchemaError`](API-Reference-parrot.clients.jev.exceptions).

## Alias `Noul`

Re-exported from [`parrot.clients.jev.models.Noul`](API-Reference-parrot.clients.jev.models).

## Alias `NoulAnswer`

Re-exported from [`parrot.clients.jev.models.NoulAnswer`](API-Reference-parrot.clients.jev.models).

## Alias `NoulCriteria`

Re-exported from [`parrot.clients.jev.models.NoulCriteria`](API-Reference-parrot.clients.jev.models).

## Attribute `QUESTION_EXTRA_KEY`

## Alias `Question`

Re-exported from [`parrot.clients.jev.models.Question`](API-Reference-parrot.clients.jev.models).

## Alias `Score`

Re-exported from [`parrot.clients.jev.models.Score`](API-Reference-parrot.clients.jev.models).

## Alias `ScoreAnswer`

Re-exported from [`parrot.clients.jev.models.ScoreAnswer`](API-Reference-parrot.clients.jev.models).

## Alias `SystemOneResponse`

Re-exported from [`parrot.clients.jev.models.SystemOneResponse`](API-Reference-parrot.clients.jev.models).

## Function `answers_to_type`

Validate System One answers back into an instance of ``output_type``.

`answers_to_type(response: SystemOneResponse, output_type: Type[BaseModel], *, noul_threshold: float = 0.5) -> BaseModel`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `SystemOneResponse` |  | The API response whose answers are keyed by field name. |
| `output_type` | `Type[BaseModel]` |  | The Pydantic model the questions were derived from. |
| `noul_threshold` | `float` | `0.5` | Probability at or above which a noul becomes ``True``. |

Returns: `BaseModel` — A validated ``output_type`` instance.

Raises:

- `JevSchemaError` — When a required field got no answer, an answer's kind
does not match the field's primitive, or validation fails.

## Alias `parse_question`

Re-exported from [`parrot.clients.jev.models.parse_question`](API-Reference-parrot.clients.jev.models).

## Function `question_for_field`

Derive the System One question that answers one model field.

`question_for_field(name: str, field: FieldInfo) -> Question`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  | Field name (becomes the question id). |
| `field` | `FieldInfo` |  | The Pydantic :class:`FieldInfo`. |

Returns: `Question` — class:`Noul`, :class:`Choice` or :class:`Score`.

Raises:

- `JevSchemaError` — When the annotation has no System One equivalent.

## Function `questions_from_type`

Turn every field of a Pydantic model into a question keyed by field name.

`questions_from_type(output_type: Type[BaseModel]) -> Dict[str, Question]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `output_type` | `Type[BaseModel]` |  | A Pydantic v2 model class. |

Returns: `Dict[str, Question]` — ``{field_name: question}`` in declaration order.

Raises:

- `JevSchemaError` — When ``output_type`` is not a Pydantic model or a field
cannot be mapped.
