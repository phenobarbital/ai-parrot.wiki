# parrot.integrations.msteams.hitl_cards

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot-integrations/src/parrot/integrations/msteams/hitl_cards.py)

Adaptive Card renderer for the Teams HITL channel.

Maps every :class:`~parrot.human.models.InteractionType` value to an
Adaptive Card dict that includes ``interaction_id`` in every
``Action.Submit.data`` payload and echoes the interaction snapshot's
``delivery_id``.  The cards are designed for
deterministic correlation: even when multiple pending interactions
exist in the same 1:1 chat, the ``interaction_id`` field uniquely
binds each card submit to its originating interaction.

Card structure (all cards):
- Header ``TextBlock`` with the question.
- Type-specific input controls.
- One or more ``Action.Submit`` buttons where every ``data`` payload
  carries at minimum::

      {
          "hitl": true,
          "interaction_id": "<uuid>",
          "delivery_id": "<delivery-attempt-id>",
          # type-specific fields
      }

Policy-bound interactions can optionally include an "Escalate" action
(``data.value == ESCALATE_OPTION_KEY``) when the channel's
``render_reject_button`` flag is ``True``.

OQ-5 resolution -- ``form_schema`` -> ``Input.*`` mapping:
  - ``"string"`` -> ``Input.Text`` (single-line unless ``multiline: true``)
  - ``"text"`` or ``"textarea"`` -> ``Input.Text`` (multiline)
  - ``"integer"`` or ``"number"`` -> ``Input.Number``
  - ``"boolean"`` -> ``Input.Toggle``
  - ``"choice"`` or ``"select"`` -> ``Input.ChoiceSet`` (compact, single)
  - ``"multi_choice"`` or ``"multi_select"`` -> ``Input.ChoiceSet`` (multi)
  - ``"date"`` -> ``Input.Date``
  - ``"time"`` -> ``Input.Time``
  - unknown / unrecognised -> ``Input.Text`` (fallback)
  Field ``required`` and ``placeholder`` keys are forwarded if present.

## Alias `ACAction`

Re-exported from [`parrot.outputs.cards.actions.ACAction`](API-Reference-parrot.outputs.cards.actions).

## Alias `ActionShowCard`

Re-exported from [`parrot.outputs.cards.ActionShowCard`](API-Reference-parrot.outputs.cards).

## Alias `ActionSubmit`

Re-exported from [`parrot.outputs.cards.ActionSubmit`](API-Reference-parrot.outputs.cards).

## Alias `COMMENT_MAX_LENGTH`

Re-exported from [`parrot.human.models.COMMENT_MAX_LENGTH`](API-Reference-parrot.human.models).

## Alias `CardFormSection`

Re-exported from [`parrot.outputs.cards.sections.FormSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `CardSection`

Re-exported from [`parrot.outputs.cards.sections.CardSection`](API-Reference-parrot.outputs.cards.sections).

## Alias `CardSpec`

Re-exported from [`parrot.outputs.cards.CardSpec`](API-Reference-parrot.outputs.cards).

## Alias `ChoiceOption`

Re-exported from [`parrot.human.models.ChoiceOption`](API-Reference-parrot.human.models).

## Alias `DEFAULT_ADAPTIVE_CARD_VERSION`

Re-exported from [`parrot.outputs.cards.DEFAULT_ADAPTIVE_CARD_VERSION`](API-Reference-parrot.outputs.cards).

## Attribute `DEFAULT_TEXTS`

English defaults for resolved states, metadata, replies, and live-card labels.

``decided_by``, ``decided_at``, and ``disabled`` retain their named format
placeholders for the renderer to interpolate at the point of use.
``comment_required_for`` keeps ``{options}`` and ``resolved_comment`` keeps
``{comment}``; both are interpolated with ``str.replace`` at the point of use.

Type: `Dict[str, str]`

## Alias `ESCALATE_OPTION_KEY`

Re-exported from [`parrot.human.channels.base.ESCALATE_OPTION_KEY`](API-Reference-parrot.human.channels.base).

## Alias `FormFieldSpec`

Re-exported from [`parrot.outputs.cards.FormFieldSpec`](API-Reference-parrot.outputs.cards).

## Alias `HumanInteraction`

Re-exported from [`parrot.human.models.HumanInteraction`](API-Reference-parrot.human.models).

## Alias `InputChoice`

Re-exported from [`parrot.outputs.cards.InputChoice`](API-Reference-parrot.outputs.cards).

## Alias `InputChoiceSet`

Re-exported from [`parrot.outputs.cards.InputChoiceSet`](API-Reference-parrot.outputs.cards).

## Alias `InputText`

Re-exported from [`parrot.outputs.cards.InputText`](API-Reference-parrot.outputs.cards).

## Alias `InteractionType`

Re-exported from [`parrot.human.models.InteractionType`](API-Reference-parrot.human.models).

## Alias `PromptState`

Re-exported from [`parrot.human.models.PromptState`](API-Reference-parrot.human.models).

## Alias `RawElementsSection`

Re-exported from [`parrot.outputs.cards.RawElementsSection`](API-Reference-parrot.outputs.cards).

## Class `TeamsCardRenderer`

Pure renderer: :class:`~parrot.human.models.HumanInteraction` -> Adaptive Card dict.

All methods are synchronous (no I/O).  The returned dict is JSON-
serialisable and can be passed directly to ``CardFactory.adaptive_card``
or used in an ``Attachment`` body.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `render_reject_button` | `bool` | `True` | When ``True``, policy-bound interactions receive an "escalate" submit action.  Matches ``TeamsHumanChannel.render_reject_button``. |
| `texts` | `Optional[Dict[str, str]]` | `None` | Text overrides. Unknown keys are ignored. |

### Method `TeamsCardRenderer.render`

Render an Adaptive Card for the given interaction.

`render(interaction: HumanInteraction, render_reject_button: Optional[bool] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction` | `HumanInteraction` |  | The pending human interaction. |
| `render_reject_button` | `Optional[bool]` | `None` | Override the instance-level flag for this call only.  Defaults to the constructor value. |

Returns: `Dict[str, Any]` — An Adaptive Card dict ready for ``CardFactory.adaptive_card``.

### Method `TeamsCardRenderer.text`

Return configured text for a known key.

`text(key: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `key` | `str` |  | Key from :data:`DEFAULT_TEXTS`. |

Returns: `str` — The configured text.

Raises:

- `KeyError` — If ``key`` is not present in :data:`DEFAULT_TEXTS`.

### Method `TeamsCardRenderer.render_resolved`

Render a closed prompt with no available actions.

Decision metadata (``decided_by`` / ``decided_at``) is rendered only
for actual decision states (APPROVED, REJECTED, COMPLETED); Expired,
Cancelled, Escalated and Recorded cards omit both lines even when a
caller supplies them.

`render_resolved(interaction_id: str, state: PromptState, *, question: Optional[str] = None, respondent: Optional[str] = None, decided_at: Optional[datetime] = None, comment: Optional[str] = None) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | ID of the resolved interaction. |
| `state` | `PromptState` |  | State shown as the resolved-card headline. |
| `question` | `Optional[str]` | `None` | Original interaction question, when available. |
| `respondent` | `Optional[str]` | `None` | Display name or ID of the person who decided. |
| `decided_at` | `Optional[datetime]` | `None` | Time at which the state was reached. |
| `comment` | `Optional[str]` | `None` | Deciding rationale; shown for decision states, cut at 500 characters. |

Returns: `Dict[str, Any]` — An Adaptive Card containing the resolution details.

### Method `TeamsCardRenderer.render_disabled`

Render a disabled/expired card variant for cancel/update.

Used by ``TeamsHumanChannel.cancel_interaction`` to replace the
live card with a tombstone indicating the interaction is no longer
active.

`render_disabled(interaction_id: str, reason: str = 'expired') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `interaction_id` | `str` |  | The ID of the expired interaction. |
| `reason` | `str` | `'expired'` | Short human-readable reason (e.g. ``"expired"``, ``"withdrawn"``, ``"timeout"``). |

Returns: `Dict[str, Any]` — An Adaptive Card dict in a greyed-out disabled style.

## Alias `TextBlock`

Re-exported from [`parrot.outputs.cards.TextBlock`](API-Reference-parrot.outputs.cards).

## Alias `render_card`

Re-exported from [`parrot.outputs.cards.render`](API-Reference-parrot.outputs.cards).
