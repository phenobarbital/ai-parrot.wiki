# parrot.flows.dev_loop.sdd_coder.fidelity

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/flows/dev_loop/sdd_coder/fidelity.py)

File-fidelity gate for coder branches (spec G7/AC-7, design research S5).

## Class `FidelityReport`

Result of comparing a task's declared files against what a coder branch actually changed.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ok` | `bool` |  |  |
| `expected` | `List[str]` |  |  |
| `changed` | `List[str]` |  |  |
| `unexpected` | `List[str]` |  |  |
| `sdd_touched` | `List[str]` |  |  |
| `host_protected` | `List[str]` |  |  |

## Attribute `PROTECTED_SDD_PREFIXES`

Orchestrator-owned SDD state a coder branch may never change, declared or not (FEAT-597 AC5).

Type: `tuple[str, ...]`

## Attribute `RUFF_TIMEOUT_S`

Type: `float`

## Alias `SPAWN_FAILED_RC`

Re-exported from [`parrot.flows.dev_loop.procs.SPAWN_FAILED_RC`](API-Reference-parrot.flows.dev_loop.procs).

## Function `check_banned_imports`

Banned-import findings (ruff TID251, `ruff.toml` banned-api) for the changed `.py` files in `cwd`.

Returns one ``"<path>:<row>: <message>"`` line per finding; ``[]`` when clean or when
``changed`` holds no ``.py`` file (ruff is neither resolved nor spawned then). ``ruff_bin`` is resolved with
``lint.resolve_bin`` (PATH, then the interpreter's bin directory), the lookup the lint gate uses. Fails closed: an
unresolvable ruff yields one ``"ruff: not installed ..."`` line naming the install, a spawn failure or an exit
code >= 2 one ``"ruff: <reason>"`` line (issue:e6118efc7c50). Never raises.

``--ignore-noqa`` is deliberate (spec G5: "a deterministic backstop that does not depend
on any model reading anything"): without it, a bare ``# noqa: TID251`` comment silently
defeats this gate — the same comment a coder might add while blanket-suppressing lint
noise, or use deliberately to sneak a banned import past the merge boundary.

`check_banned_imports(cwd: str, changed: List[str], *, ruff_bin: str = 'ruff') -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `cwd` | `str` |  |  |
| `changed` | `List[str]` |  |  |
| `ruff_bin` | `str` | `'ruff'` |  |

Returns: `List[str]`

## Function `check_fidelity`

ok ⇔ changed ⊆ expected, and no changed `sdd/` path is undeclared or protected, and no agent configuration.

A path under `sdd/` that the task itself declares (e.g. `sdd/WORKFLOW.md`,
`sdd/templates/*.md`) is a normal deliverable (FEAT-597 AC4). Paths under
`PROTECTED_SDD_PREFIXES` are orchestrator-owned state and fail even when
declared (AC5). The same holds for host-applied agent configuration under
`.claude/` (`is_protected_agent_config`): declaring it never lets a coder change it.

`check_fidelity(expected: List[str], changed: List[str]) -> FidelityReport`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `expected` | `List[str]` |  |  |
| `changed` | `List[str]` |  |  |

Returns: `FidelityReport`

## Function `import_gate_diagnostic`

Label `check_banned_imports` findings: ``DeliverySyntaxError:`` when every one is an unparsable file.

Any real ban (or a ruff failure) keeps ``BannedImport:``, so the gate stays fail-closed either way.

`import_gate_diagnostic(violations: List[str]) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `violations` | `List[str]` |  |  |

Returns: `str`

## Alias `is_protected_agent_config`

Re-exported from [`parrot.flows.dev_loop.protected_paths.is_protected_agent_config`](API-Reference-parrot.flows.dev_loop.protected_paths).

## Function `is_protected_sdd_path`

True when `path` lives under a `PROTECTED_SDD_PREFIXES` prefix (task files, per-spec index, id ledger, issue snapshots).

`is_protected_sdd_path(path: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | `str` |  |  |

Returns: `bool`

## Function `parse_task_files`

Paths listed under '## Files to Create / Modify' — first backticked token of each table row or bullet.

`parse_task_files(task_md: str) -> List[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `task_md` | `str` |  |  |

Returns: `List[str]`

## Alias `run_bounded`

Re-exported from [`parrot.flows.dev_loop.procs.run_bounded`](API-Reference-parrot.flows.dev_loop.procs).
