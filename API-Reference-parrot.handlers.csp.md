# parrot.handlers.csp

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot-server/src/parrot/handlers/csp.py)

Content-Security-Policy header builder for infographic HTML serving (FEAT-197).

This helper constructs the full CSP header set required by the public
artifact-HTML endpoint (TASK-1322).  The policy is:

    default-src 'self';
    script-src 'self' 'unsafe-inline' [<cdn origins from js_bundles>];
    style-src 'self' 'unsafe-inline';
    img-src 'self' data:;
    object-src 'none';
    base-uri 'self';
    form-action 'none';
    frame-ancestors [<INFOGRAPHIC_FRAME_ANCESTORS env var or 'self'>];

The ``frame-ancestors`` value is driven by the ``INFOGRAPHIC_FRAME_ANCESTORS``
environment variable (comma-separated list, default ``'self'``).  The
``script-src`` CDN origins are derived from the template's ``JSBundle``
entries whose ``scope == 'cdn'``.

CSP MUST be set via HTTP *response header*, not via ``<meta http-equiv>`` —
this is the only way to ensure the policy is enforced before the page parses.

Design note on ``'unsafe-inline'`` in ``script-src``:
    ECharts requires inline JavaScript for chart initialisation (the
    ``echarts.init()`` call and dataset binding). ``'unsafe-inline'`` is
    intentionally included in ``script-src`` to allow this. As a consequence,
    hash-based inline script allowlisting cannot be used as an additional
    enforcement mechanism — any inline ``<script>`` block present in the
    rendered HTML will execute without restriction.

## Function `build_csp_headers`

Build the full CSP + security header set.

`build_csp_headers(*, js_bundles: Iterable[object] = (), frame_ancestors: str = "'self'") -> Mapping[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `js_bundles` | `Iterable[object]` | `()` | Iterable of ``JSBundle`` instances (may be empty). Only bundles with ``scope='cdn'`` and a non-empty ``url`` contribute to ``script-src``. |
| `frame_ancestors` | `str` | `"'self'"` | Space-separated ``frame-ancestors`` value. Defaults to ``'self'`` which prevents all embedding. Pass the value of ``INFOGRAPHIC_FRAME_ANCESTORS`` from env. |

Returns: `Mapping[str, str]` — Dict mapping header name → header value.  All keys are ready to be passed to ``web.Response(headers=...)``.

## Function `build_report_csp_headers`

Build the sandbox headers for report HTML served from ``/static/reports/``.

Report HTML is rendered from caller-controlled objects, so it must not run
with the application origin. ``sandbox allow-scripts`` without
``allow-same-origin`` gives the document an opaque origin: chart scripts
run, but cannot reach the application's DOM, storage or cookies.
``connect-src 'none'`` blocks network calls from scripts, which also blocks
charts that fetch their data or tiles at view time (for example plotly geo and
mapbox traces). ``allow-downloads`` keeps the chart toolbar export buttons working.

The hosts below are the ones referenced by the HTML of the supported
renderers (altair, plotly, folium). ``'unsafe-eval'`` is required by Vega's
expression compiler.

aiohttp applies these headers through the hook that ``BotManager``
registers. A reverse proxy that serves these files directly must send the
same headers, or serve them from a separate origin.

`build_report_csp_headers() -> Mapping[str, str]`

Returns: `Mapping[str, str]` — Dict mapping header name to header value. ``Content-Security-Policy`` must be *added* to a response, so that an existing policy stays enforced.

## Function `frame_ancestors_from_env`

Read ``INFOGRAPHIC_FRAME_ANCESTORS`` and normalise to space-separated.

`frame_ancestors_from_env(env_var: str = 'INFOGRAPHIC_FRAME_ANCESTORS', default: str = "'self'") -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `env_var` | `str` | `'INFOGRAPHIC_FRAME_ANCESTORS'` | Environment variable name. |
| `default` | `str` | `"'self'"` | Value to use when the env var is unset or empty. |

Returns: `str` — Space-separated ``frame-ancestors`` value, e.g. ``"https://a.example https://b.example"``.
