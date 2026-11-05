# parrot.e2e.targets.browser

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-server/src/parrot/e2e/targets/browser.py)

`browser` owned/adopted Obscura target adapter (FEAT-581, M4).

Implements spec §3 "M4"'s ``parrot.e2e.targets.browser`` factory, per spec §2
"Target and Authentication Design":

    browser | Own Obscura on unique loopback CDP port/private profile; attach
    DevTools to returned endpoint. Explicit adoption is exploratory-only;
    deterministic browser checks require an owned isolated instance.

This adapter never calls :meth:`parrot.mcp.obscura.ObscuraProcessManager.start`
or :meth:`~parrot.mcp.obscura.ObscuraProcessManager.stop` — spawning and
killing the owned Obscura process stays exclusively the M3
:class:`~parrot.e2e.supervisor.E2ESupervisor`'s job, matching every sibling
M4 adapter's own contract (:meth:`prepare` only ever returns a validated
:class:`~parrot.e2e.targets.base.LaunchSpec`; it never spawns anything
itself). It only reuses :class:`~parrot.mcp.obscura.ObscuraProcessManager`'s
two pure, side-effect-free members — the ``endpoint`` property and
:meth:`~parrot.mcp.obscura.ObscuraProcessManager.is_running` (an
``aiohttp`` probe with no spawn/kill effect) — for its own :meth:`ready`
polling, and :class:`~parrot.mcp.obscura.ObscuraProcessConfig`'s dataclass
validation for host/port bounds. This follows spec §3's own instruction for
``ObscuraProcessManager`` ("uses pattern"): preserve the existing API,
never call it to take ownership away from the supervisor.

Two profiles govern how a run's browser is obtained:

- ``minimal`` (the schema default) — deterministic. This adapter always
  spawns a fresh, isolated Obscura instance (unique loopback CDP port,
  private ``--storage-dir`` profile); ``options["adopt"]`` is rejected
  outright (spec §2: "deterministic browser checks require an owned
  isolated instance").
- ``full`` — exploratory-only. ``options["adopt"] = True`` (with an explicit
  ``options["port"]`` naming the already-running, externally-owned CDP
  endpoint) causes :meth:`prepare` to return a :class:`LaunchSpec` for a
  benign, Obscura-independent **sentinel** process instead — a bare
  ``time.sleep`` loop the supervisor spawns and later signals as this run's
  "target process". Because the sentinel has zero relationship to the real,
  externally-owned browser, the supervisor's own SIGTERM/SIGKILL teardown
  can never reach the adopted process (spec §2: "Adopted browser processes
  are never signaled. A retained non-owned endpoint is compatible with
  cleanup success only when explicit adoption was recorded."). :meth:`ready`
  still verifies the adopted endpoint's own CDP liveness via
  ``ObscuraProcessManager.is_running()`` — adoption never means "assume
  ready", only "never own the kill".

Private profile isolation (spec §2 "concurrent worktrees ... distinct ...
browser profiles", AC6) uses ``--storage-dir <run-private-directory>``
(``sdd/state/FEAT-581/research/lifecycle.md`` §2.2/§5 item 5 — the real,
verified Obscura v0.2.2 flag; there is no ``--profile`` flag). Per that same
research note and spec §6 ("No profile parameter exists on
``ObscuraProcessConfig``; profile handling must be verified in the adapter
spike, not passed as an invented constructor argument"), this adapter never
extends ``ObscuraProcessConfig`` with a new field — it builds the launch
``argv`` directly, appending ``--storage-dir`` itself, alongside the same
``serve``/``--host``/``--port``/``--stealth``/``--allow-private-network``
shape :meth:`ObscuraProcessManager._build_command` already uses.

DevTools attachment: once :meth:`ready` reports ``True``, the CDP endpoint a
caller (e.g. Playwright's ``chromium.connect_over_cdp()``, or a human's
DevTools tab) attaches to is exactly ``ObscuraProcessManager.endpoint`` —
the same real ``http://host:port`` this adapter allocated in :meth:`prepare`.

## Function `build_browser_adapter`

Build the `browser` target adapter.

`build_browser_adapter() -> _BrowserAdapter`

Returns: `_BrowserAdapter` — A fresh :class:`_BrowserAdapter` with an empty endpoint table.
