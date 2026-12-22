# parrot.experts.view

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/experts/view.py)

Name-based overlay of expert bundle sets with SkillView semantics (FEAT-778 M2).

## Alias `ExpertBundle`

Re-exported from [`parrot.experts.models.ExpertBundle`](API-Reference-parrot.experts.models).

## Class `ExpertView`

Overlay expert bundles by name while respecting global-only locks.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `base` | `Sequence[ExpertBundle]` |  | Wider-scope expert bundles. |
| `overlay` | `Sequence[ExpertBundle]` |  | Narrower-scope expert bundles. |
| `label` | `str` |  | Scope label used in diagnostics, such as ``workspace`` or ``tenant:acme``. |
| `logger` | `logging.Logger` | `_LOGGER` | Logger used for global-only conflicts. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `shadowing` | `dict[str, str]` | Return a copy of the name-to-overlay-path shadowing report. |

### Method `ExpertView.resolve`

Return the effective expert bundle named ``name``, if present.

`resolve(name: str) -> ExpertBundle | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` |  |  |

Returns: `ExpertBundle | None`

### Method `ExpertView.bundles`

Return effective expert bundles ordered by name.

`bundles() -> list[ExpertBundle]`

Returns: `list[ExpertBundle]`
