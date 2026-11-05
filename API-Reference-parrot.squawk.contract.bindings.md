# parrot.squawk.contract.bindings

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-squawk/src/parrot/squawk/contract/bindings.py)

Serving-side bindings: which tool (or LLM-backed runner) serves each capability; contract assembly + version rules.

## Alias `CAP_ID_PATTERN`

Re-exported from [`parrot.interagent.CAP_ID_PATTERN`](API-Reference-parrot.interagent).

## Class `CapabilityBinding`

Binds a SquawkCapability to either a local tool name or an LLMBackedSpec.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `capability` | `SquawkCapability` |  |  |
| `tool_name` | `str \| None` | `None` |  |
| `llm_backed` | `LLMBackedSpec \| None` | `None` |  |

## Alias `CapabilityCategory`

Re-exported from [`parrot.interagent.CapabilityCategory`](API-Reference-parrot.interagent).

## Class `LLMBackedSpec`

Typed in, structured out; tools restricted to contract capabilities (D9).

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `system_prompt` | `str` |  |  |
| `output_schema` | `dict[str, Any]` |  |  |
| `tool_allowlist` | `tuple[str, ...]` | `()` |  |

## Alias `SquawkCapability`

Re-exported from [`parrot.interagent.SquawkCapability`](API-Reference-parrot.interagent).

## Alias `SquawkContract`

Re-exported from [`parrot.interagent.SquawkContract`](API-Reference-parrot.interagent).

## Function `build_contract`

Group by category (hashes computed by CapabilityCategory); duplicate cap_id ⇒ ValueError.

`build_contract(bindings: Sequence[CapabilityBinding], *, agent_id: str, major: int = 1) -> SquawkContract`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `bindings` | `Sequence[CapabilityBinding]` |  |  |
| `agent_id` | `str` |  |  |
| `major` | `int` | `1` |  |

Returns: `SquawkContract`

## Function `check_version_rules`

Return violations of D8 versioning between two contracts.

Removals and input/return type changes need a major bump and a
``deprecated_until`` announced in the previous contract; policy changes
need a major bump; additions need neither.

`check_version_rules(previous: SquawkContract, candidate: SquawkContract) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `previous` | `SquawkContract` |  | The currently published contract. |
| `candidate` | `SquawkContract` |  | The contract proposed to replace it. |

Returns: `list[str]` — Human-readable violations; empty when the candidate is compatible.
