# parrot.integrations.msagentsdk.semantic

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-integrations/src/parrot/integrations/msagentsdk/semantic.py)

Semantic UI Model for custom engine Copilot agents (FEAT-303).

This module defines the channel-neutral, card-oriented contract that domain
agents return as explicit structured output so that the ``msagentsdk`` bridge
can render rich Adaptive Cards for Microsoft 365 Copilot and Teams instead of
flat text.

The models here are pure Pydantic — this module MUST be importable without
``microsoft_agents.*`` installed, and it imports nothing from the rest of
``parrot`` so that import isolation always holds.

## Class `DetailPayload`

An entity-detail result payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `result_type` | `Literal['detail']` |  | Discriminator, always ``"detail"``. |
| `fields` | `list[UIField]` |  | The labeled fields describing the entity. |

## Class `MetricsPayload`

A metrics/KPI result payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `result_type` | `Literal['metrics']` |  | Discriminator, always ``"metrics"``. |
| `metrics` | `list[UIMetric]` |  | The list of metrics to render. |

## Class `SemanticUIResult`

Card-oriented semantic description of an agent result.

Domain agents/tools construct this model and return it as explicit
structured output (via ``ask(structured_output=SemanticUIResult)`` or by
setting it on the response) to opt in to rich Adaptive Card rendering in
the ``msagentsdk`` bridge. The adapter never infers this model from free
text.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | The card's title. |
| `summary` | `Optional[str]` | `None` | Optional short summary text shown below the title. |
| `payload` | `Union[TablePayload, MetricsPayload, DetailPayload, StatusPayload]` |  | The result payload, discriminated by ``result_type`` into one of :class:`TablePayload`, :class:`MetricsPayload`, :class:`DetailPayload`, :class:`StatusPayload`. |
| `actions` | `list[UIAction]` |  | Card action buttons rendered below the payload. |

## Class `StatusPayload`

A status/error result payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `result_type` | `Literal['status']` |  | Discriminator, always ``"status"``. |
| `level` | `Literal['success', 'warning', 'error', 'info']` |  | The severity level of the status. |
| `message` | `str` |  | The primary status message. |
| `details` | `Optional[str]` | `None` | Optional additional details/context. |

## Class `TablePayload`

A tabular result payload.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `result_type` | `Literal['table']` |  | Discriminator, always ``"table"``. |
| `columns` | `list[str]` |  | Column headers, in display order. |
| `rows` | `list[list[str]]` |  | Row data; each row is a list of string cells aligned to ``columns``. |
| `total_rows` | `Optional[int]` | `None` | The total number of rows available upstream, used to render a "showing N of M" truncation note when ``rows`` has been capped by the renderer. |

## Class `UIAction`

A card action button.

Exactly one of ``prompt_template`` or ``url`` must be set. Actions with
``prompt_template`` render as ``Action.Submit`` (messageBack) and re-enter
the agent's ``ask()`` pipeline as natural language. Actions with ``url``
render as ``Action.OpenUrl``.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `str` |  | The button label shown on the card. |
| `prompt_template` | `Optional[str]` | `None` | Natural-language prompt template re-entering ``ask()``, e.g. ``"Show details for order {id}"``. Mutually exclusive with ``url``. |
| `params` | `dict[str, Any]` |  | Values used to fill ``prompt_template`` placeholders. |
| `url` | `Optional[str]` | `None` | A URL to open instead of re-entering the agent. Mutually exclusive with ``prompt_template``. |

## Class `UIField`

A single labeled field, used by :class:`DetailPayload`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  | The field's display label. |
| `value` | `str` |  | The field's display value. |

## Class `UIMetric`

A single KPI/metric entry, used by :class:`MetricsPayload`.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `str` |  | The metric's display label. |
| `value` | `str` |  | The metric's display value. |
| `delta` | `Optional[str]` | `None` | Optional trend/delta text (e.g. ``"+5% vs last week"``). |
