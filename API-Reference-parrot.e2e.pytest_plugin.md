# parrot.e2e.pytest_plugin

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot-server/src/parrot/e2e/pytest_plugin.py)

Pytest bridge that captures exact node and phase evidence (FEAT-581, M5).

Implements the spec §3 "M5: Pytest bridge and deterministic scenarios"
contract:

    plugin loaded explicitly with ``-p parrot.e2e.pytest_plugin``, run ID
    and control socket supplied in env by the runner. No auto-loading
    dependency that changes every existing pytest run.

This module is registered on the command line only -- there is no
``pytest11`` entry point in ``ai-parrot-server``'s packaging metadata, so an
ordinary ``pytest`` invocation never loads it. The (not-yet-implemented) M3
:mod:`parrot.e2e.runner` is the intended caller: it invokes pytest as a
subprocess with ``-p parrot.e2e.pytest_plugin`` and the environment
variables below, then reads the JSON file this plugin writes to build a
:class:`parrot.e2e.models.E2EVerdict`.

Environment contract (supplied by the runner, never guessed or defaulted):

- ``PARROT_E2E_RUN_ID`` / ``PARROT_E2E_OWNER_ID`` / ``PARROT_E2E_CONTROL_SOCKET``
  -- this run's identifiers and its private control-channel socket path
  (:mod:`parrot.e2e.control`). Only consumed lazily, by :func:`load_run_context`
  and the fixtures built on it (:func:`e2e_run_context`, :func:`e2e_control_client`)
  -- never read eagerly at collection time, so a plain pytest run that merely
  imports this plugin (e.g. this module's own unit tests) never fails just
  because the context is absent. A test that *depends on* one of these
  fixtures without the runner having supplied the context gets one clear,
  typed :class:`parrot.e2e.errors.E2EConfigError` at fixture setup -- never a
  bare ``KeyError``, never a silently constructed, unusable client.
- ``PARROT_E2E_RESULTS_PATH`` -- where :func:`pytest_sessionfinish` atomically
  writes this session's structured bridge report (schema below). Optional:
  if unset, this plugin still runs (useful for exercising it standalone,
  as this module's own tests do) but writes nothing.

Bridge report JSON schema (schema_version 1), written atomically (temp file
in the same directory, ``fsync``ed, then ``os.replace``d onto the final
path, mode 0600 -- mirrors :func:`parrot.e2e.state.write_state`'s convention):

.. code-block:: json

    {
      "schema_version": 1,
      "run_id": "<PARROT_E2E_RUN_ID, or null>",
      "owner_id": "<PARROT_E2E_OWNER_ID, or null>",
      "argv": ["<the exact invocation_params.args pytest was started with>"],
      "selected_node_ids": ["<every '::'-node-id token in argv, duplicates preserved>"],
      "collected_node_ids": ["<node IDs that survived collection/deselection, i.e. actually ran>"],
      "collection_errors": [{"nodeid": "...", "message": "..."}],
      "results": [
        {
          "node_id": "...",
          "outcome": "passed|failed|skipped|xfailed|xpassed",
          "setup_outcome": "passed|failed|skipped|null",
          "call_outcome": "passed|failed|skipped|null",
          "teardown_outcome": "passed|failed|skipped|null",
          "duration_s": 0.0,
          "longrepr": "<truncated failure text, or null>"
        }
      ],
      "counts": {"passed": 1, "failed": 0},
      "exit_status": 0,
      "started_at": "<ISO-8601 UTC>",
      "completed_at": "<ISO-8601 UTC>"
    }

``selected_node_ids`` deliberately means "every explicit node ID token this
pytest invocation was started with" (matching
:class:`parrot.e2e.models.E2EVerdict.selected_node_ids` -- "Node IDs the plan
selected for this run"), while ``collected_node_ids`` means "node IDs that
actually survived collection and deselection" (pytest's own final
``session.items``, i.e. what it is about to run/ran -- matching
``E2EVerdict.collected_node_ids``, which :func:`parrot.e2e.evidence.verify_evidence`
requires to be a subset of ``selected_node_ids``). A duplicated token in the
originating invocation is preserved verbatim in ``selected_node_ids`` (this
plugin never silently collapses what the runner actually asked for), while
``collected_node_ids`` naturally has no duplicates -- pytest itself collects
one item per concrete node ID. This plugin never invents a "blocked" or
"missing" outcome for a node: those are the runner's/verifier's own
judgement (comparing ``selected`` against ``collected`` and against the
plan's required coverage), not something observable from inside one pytest
session.

A required node that is skipped, xfailed, or whose ``teardown`` phase fails
after a passing ``call`` is *never* silently reported as passed -- a
teardown failure overrides an otherwise-passing ``call`` outcome to
``"failed"`` (spec §2 "Required skips, xfails, zero collection or unresolved
teardown never count as PASS.", also enforced by
:func:`parrot.e2e.evidence.verify_evidence`).

## Class `E2ERunContext`

The run/control identifiers the E2E runner supplies via environment.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  |  |
| `owner_id` | `str` |  |  |
| `control_socket` | `Path` |  |  |

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `run_id` | `str` |  | This run's stable ID (:class:`parrot.e2e.models.RunState.run_id`). |
| `owner_id` | `str` |  | This run's owner identity. |
| `control_socket` | `Path` |  | Path to this run's private Unix control socket (:mod:`parrot.e2e.control`). |

## Attribute `ENV_CONTROL_SOCKET`

## Attribute `ENV_OWNER_ID`

## Attribute `ENV_RESULTS_PATH`

## Attribute `ENV_RUN_ID`

## Attribute `RESULTS_FILE_MODE`

## Function `e2e_control_client`

Session-scoped control-channel client bound to this run's context.

Constructing a :class:`~parrot.e2e.control.ControlClient` only stores
identifiers -- it never opens a socket connection until a test calls
:meth:`~parrot.e2e.control.ControlClient.request`. Combined with this
fixture's own lazy (test-setup-time, never collection-time) construction,
no control connection -- let alone a target -- is ever created merely
because this plugin is loaded.

`e2e_control_client(e2e_run_context: E2ERunContext) -> ControlClient`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `e2e_run_context` | `E2ERunContext` |  | This run's context (see :func:`e2e_run_context`). |

Returns: `ControlClient` — class:`~parrot.e2e.control.ControlClient` for this run.

## Function `e2e_run_context`

Session-scoped runner-supplied run/control context.

`e2e_run_context() -> E2ERunContext`

Returns: `E2ERunContext` — class:`E2ERunContext` read from environment.

Raises:

- `E2EConfigError` — See :func:`load_run_context`.

## Function `load_run_context`

Read the run/control context the E2E runner supplies via environment.

Called lazily -- only when a "runner-specific" fixture that depends on
it is actually requested by a test -- never eagerly at collection time,
so this plugin never starts a target or opens a control connection just
because it was loaded.

`load_run_context() -> E2ERunContext`

Returns: `E2ERunContext` — The validated :class:`E2ERunContext`.

Raises:

- `E2EConfigError` — If one or more of ``PARROT_E2E_RUN_ID``,
``PARROT_E2E_OWNER_ID`` or ``PARROT_E2E_CONTROL_SOCKET`` is
absent from the environment -- a clear, typed error naming
exactly what is missing, never a bare ``KeyError`` and never a
fixture that silently proceeds with a guessed value.
