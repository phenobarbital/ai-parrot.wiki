# parrot_formdesigner.services.question_bank

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/parrot-formdesigner/src/parrot_formdesigner/services/question_bank.py)

QuestionBankService — tenant-scoped library of reusable field definitions.

Provides CRUD operations on ``ReusableField`` entries stored in a dedicated
``field_bank`` table (JSONB-backed), mirroring the ``form_schemas`` DDL
pattern from ``services/storage.py``.  Unit tests use the built-in in-memory
store; the ``db=`` constructor kwarg plugs in an asyncdb/asyncpg connection
for production use.

FEAT-300 — Module 3.

## Alias `FieldType`

Re-exported from [`parrot_formdesigner.core.types.FieldType`](API-Reference-parrot_formdesigner.core.types).

## Alias `FormField`

Re-exported from [`parrot_formdesigner.core.schema.FormField`](API-Reference-parrot_formdesigner.core.schema).

## Alias `FormStorage`

Re-exported from [`parrot_formdesigner.services.registry.FormStorage`](API-Reference-parrot_formdesigner.services.registry).

## Class `QuestionBankService`

Tenant-scoped service for managing reusable field definitions.

Backs a ``field_bank`` table (one per tenant schema) that stores
``FormField`` definitions as JSONB, with usage counters.  In tests
the in-memory fallback (internal dict) is used automatically when no
``db=`` connection is provided.

Example::

    svc = QuestionBankService(storage, tenant="navigator")
    created = await svc.create_field(my_field)
    await svc.increment_usage(created.question_id, forms=1)
    ref = ReusableFieldRef(question_id=created.question_id,
                           overrides={"label": "Custom"})
    field = await svc.resolve_ref(ref)

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `storage` | `FormStorage` |  | ``FormStorage`` instance (used for tenant-schema resolution in production).  The service uses ``storage`` for context but manages the ``field_bank`` table itself. |
| `tenant` | `str` |  | Tenant slug scoping all operations. |
| `db` | `Any \| None` | `None` | Optional asyncdb/asyncpg DB connection.  When ``None``, the service operates in-memory (suitable for tests and development). |
| `table` | `str` | `'field_bank'` | Table name inside the tenant schema. Defaults to ``"field_bank"``. |

### Method `QuestionBankService.create_field`

Add a field definition to the bank.

A new ``question_id`` (UUID4) is minted for the bank entry
regardless of the source field's ``field_id``.

`create_field(field: FormField) -> ReusableField`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `field` | `FormField` |  | ``FormField`` definition to store. |

Returns: `ReusableField` — ``ReusableField`` with the minted ``question_id``.

### Method `QuestionBankService.get_field`

Retrieve a ``ReusableField`` by its bank ID.

`get_field(question_id: str) -> ReusableField | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question_id` | `str` |  | Bank entry ID (the UUID minted by :meth:`create_field`). |

Returns: `ReusableField | None` — ``ReusableField`` if found, ``None`` otherwise.

### Method `QuestionBankService.list_fields`

List all bank entries for the current tenant.

`list_fields() -> list[ReusableField]`

Returns: `list[ReusableField]` — List of ``ReusableField`` sorted by ``question_id``.

### Method `QuestionBankService.increment_usage`

Atomically increment usage counters.

Uses a single UPDATE (no read-modify-write) to avoid race conditions.

`increment_usage(question_id: str, *, forms: int = 0, responses: int = 0) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `question_id` | `str` |  | Bank entry ID. |
| `forms` | `int` | `0` | Number of form references to add. |
| `responses` | `int` | `0` | Number of response references to add. |

### Method `QuestionBankService.resolve_ref`

Resolve a ``ReusableFieldRef`` to a ``FormField``.

Returns a deep copy of the bank entry's definition, with any
``overrides`` merged on top. A FRESH ``field_uid`` is minted for
every resolution (FEAT-393) — bank entries are templates, so each
insertion into a form is a distinct field identity by construction
(``default_factory=uuid.uuid4`` on ``FormField.field_uid``).  The
bank entry is never mutated.

`resolve_ref(ref: ReusableFieldRef) -> FormField`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ref` | `ReusableFieldRef` |  | ``ReusableFieldRef`` with ``question_id`` and optional  ``overrides``. |

Returns: `FormField` — ``FormField`` instance with a freshly-minted ``field_uid``.

Raises:

- `KeyError` — If ``ref.question_id`` is not found in the bank.
- `ValueError` — If ``ref.overrides`` attempts to set ``field_uid``.

## Class `ReusableField`

A single entry in the tenant's QuestionBank.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question_id` | `str` |  | Unique identifier for this bank entry (UUID string). Renamed from ``field_id`` (FEAT-393) — the bank id has NO relation to ``FormField.field_id``; it is a minted bank-entry identifier only, and the old name collided confusingly with the unrelated field-level identity. |
| `definition` | `FormField` |  | The canonical ``FormField`` definition. |
| `tenant` | `str` |  | Tenant slug that owns this entry. |
| `usage_forms` | `int` | `0` | Number of forms that reference this entry. |
| `usage_responses` | `int` | `0` | Cumulative response count across all referencing forms. |
| `created_at` | `datetime \| None` | `None` | UTC timestamp of creation. |

## Class `ReusableFieldRef`

A reference to a ``ReusableField`` with optional field-level overrides.

When resolved via :meth:`QuestionBankService.resolve_ref`, the returned
``FormField`` is a deep copy of the bank definition with ``overrides``
applied on top and a FRESH ``field_uid`` minted (FEAT-393 — bank entries
are templates; every insertion into a form is a distinct field
identity).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `question_id` | `str` |  | The ``ReusableField.question_id`` to look up (FEAT-393 — renamed to match the model's own rename). |
| `overrides` | `dict[str, Any] \| None` | `None` | Optional dict of ``FormField`` field-level attribute overrides (e.g. ``{"label": "New Label", "required": True}``). MUST NOT contain ``field_uid`` — see :meth:`resolve_ref`. |

## Alias `qualified_table`

Re-exported from [`parrot_formdesigner.services._identifiers.qualified_table`](API-Reference-parrot_formdesigner.services._identifiers).

## Alias `validate_identifier`

Re-exported from [`parrot_formdesigner.services._identifiers.validate_identifier`](API-Reference-parrot_formdesigner.services._identifiers).
