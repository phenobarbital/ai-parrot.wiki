# parrot_tools.browsing

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot-tools/src/parrot_tools/browsing/__init__.py)

Web Browsing subsystem — catalogued, deterministic site automation.

Builds on the WebScrapingToolkit DSL (``parrot_tools.scraping.models``)
to provide a per-site **action catalog**: named, parameterized scripts
("guiones") stored on disk (one folder per site, one JSON file per
action) that an agent can look up from a natural-language request and
execute deterministically against a persistent browser session.

Public surface:

- :class:`~parrot_tools.browsing.toolkit.WebBrowsingToolkit` — the
  agent-facing toolkit (extends ``WebScrapingToolkit``).
- :class:`~parrot_tools.browsing.catalog.ActionCatalog` — disk-backed
  site/action store.
- :class:`~parrot_tools.browsing.models.SiteAction` /
  :class:`~parrot_tools.browsing.models.SiteInfo` — catalog models.

## Alias `ActionCatalog`

Re-exported from [`parrot_tools.browsing.catalog.ActionCatalog`](API-Reference-parrot_tools.browsing.catalog).

## Alias `ActionParam`

Re-exported from [`parrot_tools.browsing.models.ActionParam`](API-Reference-parrot_tools.browsing.models).

## Alias `ActionRunSummary`

Re-exported from [`parrot_tools.browsing.models.ActionRunSummary`](API-Reference-parrot_tools.browsing.models).

## Alias `ComposedRef`

Re-exported from [`parrot_tools.browsing.models.ComposedRef`](API-Reference-parrot_tools.browsing.models).

## Alias `ResolvedAction`

Re-exported from [`parrot_tools.browsing.composer.ResolvedAction`](API-Reference-parrot_tools.browsing.composer).

## Alias `SequenceRunResult`

Re-exported from [`parrot_tools.browsing.models.SequenceRunResult`](API-Reference-parrot_tools.browsing.models).

## Alias `SiteAction`

Re-exported from [`parrot_tools.browsing.models.SiteAction`](API-Reference-parrot_tools.browsing.models).

## Alias `SiteInfo`

Re-exported from [`parrot_tools.browsing.models.SiteInfo`](API-Reference-parrot_tools.browsing.models).

## Alias `WebBrowsingToolkit`

Re-exported from [`parrot_tools.browsing.toolkit.WebBrowsingToolkit`](API-Reference-parrot_tools.browsing.toolkit).

## Alias `WebTaskEntry`

Re-exported from [`parrot_tools.browsing.models.WebTaskEntry`](API-Reference-parrot_tools.browsing.models).

## Alias `WebTaskRequest`

Re-exported from [`parrot_tools.browsing.models.WebTaskRequest`](API-Reference-parrot_tools.browsing.models).

## Alias `expand_action`

Re-exported from [`parrot_tools.browsing.composer.expand_action`](API-Reference-parrot_tools.browsing.composer).

## Alias `expand_sequence`

Re-exported from [`parrot_tools.browsing.composer.expand_sequence`](API-Reference-parrot_tools.browsing.composer).

## Alias `render_steps`

Re-exported from [`parrot_tools.browsing.templating.render_steps`](API-Reference-parrot_tools.browsing.templating).

## Alias `validate_loop_bounds`

Re-exported from [`parrot_tools.browsing.templating.validate_loop_bounds`](API-Reference-parrot_tools.browsing.templating).
