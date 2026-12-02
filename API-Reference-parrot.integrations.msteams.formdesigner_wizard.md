# parrot.integrations.msteams.formdesigner_wizard

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-integrations/src/parrot/integrations/msteams/formdesigner_wizard.py)

Per-conversation wizard state for sectioned FormDesigner cards (FEAT-734 M5). Process-local.

## Class `WizardState`

One in-flight sectioned form for one conversation.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `form_uid` | `uuid.UUID` |  |  |
| `tenant` | `str` |  |  |
| `section_index` | `int` |  |  |
| `total_sections` | `int` |  |  |
| `wizard_id` | `uuid.UUID` |  |  |
| `owner_user_id` | `str` |  |  |
| `form_version` | `str` |  |  |
| `answers` | `dict[str, Any]` | `dict()` |  |
| `updated_at` | `float` | `0.0` |  |
| `consumed` | `bool` | `False` |  |
| `lock` | `asyncio.Lock` | `asyncio.Lock()` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `form_uid` | `uuid.UUID` |  |  |
| `tenant` | `str` |  |  |
| `section_index` | `int` |  |  |
| `total_sections` | `int` |  |  |
| `wizard_id` | `uuid.UUID` |  |  |
| `owner_user_id` | `str` |  |  |
| `form_version` | `str` |  |  |
| `answers` | `dict[str, Any]` | `field(default_factory=dict)` |  |
| `updated_at` | `float` | `0.0` |  |
| `consumed` | `bool` | `False` |  |
| `lock` | `asyncio.Lock` | `field(default_factory=asyncio.Lock, repr=False, compare=False)` |  |

## Class `WizardStore`

Process-local wizard state, keyed by (conversation_id, form_uid).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ttl_seconds` | `float` | `3600.0` | Idle lifetime of a wizard state. |
| `max_items` | `int` | `512` | Maximum number of retained states (LRU-evicted). |

### Method `WizardStore.start`

Begin (or restart) a wizard; always a fresh wizard_id at section 0.

`start(*, conversation_id: str, form_uid: uuid.UUID, tenant: str, total_sections: int, owner_user_id: str, form_version: str) -> WizardState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |
| `tenant` | `str` |  |  |
| `total_sections` | `int` |  |  |
| `owner_user_id` | `str` |  |  |
| `form_version` | `str` |  |  |

Returns: `WizardState`

### Method `WizardStore.get`

None when absent or expired — the caller then restarts the form.

`get(*, conversation_id: str, form_uid: uuid.UUID) -> WizardState | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |

Returns: `WizardState | None`

### Method `WizardStore.advance`

Merge this step's answers and move to the next section (caller already validated).

`advance(state: WizardState, answers: dict[str, Any]) -> WizardState`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `state` | `WizardState` |  |  |
| `answers` | `dict[str, Any]` |  |  |

Returns: `WizardState`

### Method `WizardStore.finish`

Pop the state and return the accumulated answers ({} when absent).

`finish(*, conversation_id: str, form_uid: uuid.UUID) -> dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |

Returns: `dict[str, Any]`

### Method `WizardStore.discard`

Remove state without posting (Cancel).

`discard(*, conversation_id: str, form_uid: uuid.UUID) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `conversation_id` | `str` |  |  |
| `form_uid` | `uuid.UUID` |  |  |
