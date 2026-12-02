# parrot.mcp.chrome

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-server/src/parrot/mcp/chrome.py)

## Class `ChromeManager`

Manages a headless Chrome instance for MCP tools.

All I/O-bearing operations (readiness probing, launching, and
stopping the managed process) are coroutines: the readiness probe
uses `aiohttp`, and the process itself is supervised with
`asyncio.subprocess`, so none of this class blocks the event loop.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `port` | `int` | `9222` | Remote-debugging port Chrome should listen on. |
| `logger` | `logging.Logger \| None` | `None` | Optional logger to use. Defaults to a module logger named ``"ChromeManager"``. |

Attributes:

| Attribute | Type | Description |
| --- | --- | --- |
| `process` | `asyncio.subprocess.Process \| None` |  |

### Method `ChromeManager.is_running`

Check whether Chrome is running and responding on the debugging port.

Performs a GET request to the `/json/version` endpoint with a
short total timeout so the caller never blocks the event loop
for long.

`is_running() -> bool`

Returns: `bool` — `True` iff the endpoint responds with HTTP 200, `False` on any connection error, timeout, or OS-level failure.

### Method `ChromeManager.is_chrome_running`

Deprecated alias for `is_running()`.

.. deprecated::
    Use `is_running()` instead. This alias will be removed in a
    future release.

`is_chrome_running() -> bool`

Returns: `bool` — The result of `is_running()`.

### Method `ChromeManager.start`

Start Chrome if not already running.

`start(headless: bool = True, timeout: float = 10.0) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `headless` | `bool` | `True` | Whether to launch Chrome without a visible window. Defaults to `True` to preserve existing (headless) behavior for callers that do not pass this argument. |
| `timeout` | `float` | `10.0` | Maximum number of seconds to wait for Chrome to become ready after spawning it. |

Returns: `bool` — `True` if Chrome is running (already or newly started), `False` if it failed to start within the timeout.

### Method `ChromeManager.stop`

Stop the managed Chrome process.

Sends `terminate()` and waits up to 5 seconds for the process
to exit; if it does not exit in time, sends `kill()`. Always
resets `self.process` to `None` when done.

`stop() -> None`
