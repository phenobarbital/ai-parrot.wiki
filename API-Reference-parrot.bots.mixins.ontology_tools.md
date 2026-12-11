# parrot.bots.mixins.ontology_tools

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/mixins/ontology_tools.py)

Request-local ontology tools bound to one bot turn (FEAT-1007 M5).

## Alias `OntologyToolBundle`

Re-exported from [`parrot.knowledge.ontology.guarded_tools.OntologyToolBundle`](API-Reference-parrot.knowledge.ontology.guarded_tools).

## Class `OntologyTurnScope`

Async context manager installing a fresh turn state and releasing its bundle on exit.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `scope_var` | `ContextVar[OntologyTurnState \| None]` |  |  |

## Class `OntologyTurnState`

Per-turn holder of the guarded tools and the resolved principal.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bundle` | `OntologyToolBundle \| None` | `None` |  |
| `principal` | `Principal \| None` | `None` |  |
| `use_tools` | `bool` | `True` |  |
| `ask_joins` | `bool` | `False` |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bundle` | `OntologyToolBundle \| None` | `None` |  |
| `principal` | `Principal \| None` | `None` |  |
| `use_tools` | `bool` | `True` |  |
| `ask_joins` | `bool` | `False` |  |

## Class `OntologyTurnToolsMixin`

Place before the bot class in the MRO. One ContextVar per instance.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

### Method `OntologyTurnToolsMixin.ask`

Run one ask turn with request-local ontology tools.

The ``ask()`` that ``BaseBot.invoke`` delegates to joins the scope ``invoke`` opened; any
other ``ask()``, a nested public one included, gets a fresh scope.

Invariant: this mixin comes first in the MRO, and an ``ask()`` override placed ahead of it
must not call ``self.ask()`` before ``super().ask()``, or that nested call joins the turn.

`ask(*args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any`

### Method `OntologyTurnToolsMixin.conversation`

Run one conversation turn with request-local ontology tools.

`conversation(*args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any`

### Method `OntologyTurnToolsMixin.ask_stream`

Keep the scope open until exhaustion or close; close the delegated stream in finally.

`ask_stream(*args: Any, **kwargs: Any) -> AsyncGenerator[Any, None]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `AsyncGenerator[Any, None]`

### Method `OntologyTurnToolsMixin.invoke`

The sole public invoke override: one fresh scope, caller use_tools on the state.

`invoke(*args: Any, **kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `*args` | `Any` | `()` |  |
| `**kwargs` | `Any` | `{}` |  |

Returns: `Any`

### Method `OntologyTurnToolsMixin.execute_llm_call`

Inside a turn, pass exactly the bundle tools and bind the ambient marker on the client.

`execute_llm_call(client: Any, method: str = 'ask', **llm_kwargs: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `client` | `Any` |  |  |
| `method` | `str` | `'ask'` |  |
| `**llm_kwargs` | `Any` | `{}` |  |

Returns: `Any`

## Alias `Principal`

Re-exported from [`parrot.knowledge.ontology.principal.Principal`](API-Reference-parrot.knowledge.ontology.principal).

## Alias `RequestToolPreparation`

Re-exported from [`parrot.bots.base.RequestToolPreparation`](API-Reference-parrot.bots.base).

## Alias `bind_ambient_permission_context`

Re-exported from [`parrot.tools.ambient_context.bind_ambient_permission_context`](API-Reference-parrot.tools.ambient_context).

## Attribute `logger`

## Alias `scoped_permission_context`

Re-exported from [`parrot.tools.ambient_context.scoped_permission_context`](API-Reference-parrot.tools.ambient_context).
