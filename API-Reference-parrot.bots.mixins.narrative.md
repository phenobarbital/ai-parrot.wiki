# parrot.bots.mixins.narrative

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/bots/mixins/narrative.py)

``NarrativeMixin`` — a reusable ``Narrator`` implementation over skills (FEAT-420).

Renders deterministic facts as prose by resolving a named skill (body +
assets), building a prompt, calling the composing agent's configured LLM,
and applying the figure guard so no invented figure ever reaches a rendered
artifact (spec criterion G-H). Carries NO domain vocabulary (criterion G-I):
any facts dict and any skill name work, so a second reporting agent can
compose this mixin unchanged.

Satisfies :class:`~parrot.tools.infographic_recipes.narrator.Narrator`.
Every failure path — missing skill, LLM error, guard rejection — logs a
warning and returns ``None`` rather than raising (spec criterion G-E): the
runner's best-effort narrative step relies on this contract.

## Class `NarrativeMixin`

Implements ``Narrator`` over :class:`SkillRegistryMixin`.

Cooperative mixin — mix in BEFORE the agent class::

    class MyAgent(NarrativeMixin, InfographicAuthoringMixin, PandasAgent): ...

Inherits :class:`~parrot.skills.mixin.SkillRegistryMixin` directly (rather
than requiring every composing agent to add it separately) so the
``narrate()`` capability is self-sufficient wherever this mixin is used —
consistent with criterion G-I (no one-off wiring per agent).

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `narrative_skill` | `Optional[str]` |  |

### Method `NarrativeMixin.configure`

`configure(*args: Any, **kwargs: Any) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `NarrativeMixin.narrate`

Render ``facts`` as prose using the named skill, or ``None`` on failure.

`narrate(facts: dict[str, Any], skill: str, tenant: Optional[str] = None) -> Optional[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `facts` | `dict[str, Any]` |  | The deterministic facts to render. |
| `skill` | `str` |  | Registered skill name; falls back to :attr:`narrative_skill` when falsy. |
| `tenant` | `Optional[str]` | `None` | Per-tenant skill variant (FEAT-707); falls back to the bound tenant, then the instance default. |

Returns: `Optional[str]` — The generated, guard-verified prose, or ``None`` on ANY failure (missing skill, LLM error, empty output, or a non-derivable figure — spec criterion G-H discards the WHOLE narrative, never just the offending sentence).
