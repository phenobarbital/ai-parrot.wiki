# parrot_tools.browsing

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-tools/src/parrot_tools/browsing/__init__.py)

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

Re-exported from [`parrot_tools.browsing.catalog.ActionCatalog`](ref:parrot_tools.browsing.catalog).

## Alias `ActionParam`

Re-exported from [`parrot_tools.browsing.models.ActionParam`](ref:parrot_tools.browsing.models).

## Alias `ActionRunSummary`

Re-exported from [`parrot_tools.browsing.models.ActionRunSummary`](ref:parrot_tools.browsing.models).

## Alias `ComposedRef`

Re-exported from [`parrot_tools.browsing.models.ComposedRef`](ref:parrot_tools.browsing.models).

## Alias `ResolvedAction`

Re-exported from [`parrot_tools.browsing.composer.ResolvedAction`](ref:parrot_tools.browsing.composer).

## Alias `SequenceRunResult`

Re-exported from [`parrot_tools.browsing.models.SequenceRunResult`](ref:parrot_tools.browsing.models).

## Alias `SiteAction`

Re-exported from [`parrot_tools.browsing.models.SiteAction`](ref:parrot_tools.browsing.models).

## Alias `SiteInfo`

Re-exported from [`parrot_tools.browsing.models.SiteInfo`](ref:parrot_tools.browsing.models).

## Alias `WebBrowsingToolkit`

Re-exported from [`parrot_tools.browsing.toolkit.WebBrowsingToolkit`](ref:parrot_tools.browsing.toolkit).

## Alias `WebTaskEntry`

Re-exported from [`parrot_tools.browsing.models.WebTaskEntry`](ref:parrot_tools.browsing.models).

## Alias `WebTaskRequest`

Re-exported from [`parrot_tools.browsing.models.WebTaskRequest`](ref:parrot_tools.browsing.models).

## Alias `expand_action`

Re-exported from [`parrot_tools.browsing.composer.expand_action`](ref:parrot_tools.browsing.composer).

## Alias `expand_sequence`

Re-exported from [`parrot_tools.browsing.composer.expand_sequence`](ref:parrot_tools.browsing.composer).

## Alias `render_steps`

Re-exported from [`parrot_tools.browsing.templating.render_steps`](ref:parrot_tools.browsing.templating).

## Alias `validate_loop_bounds`

Re-exported from [`parrot_tools.browsing.templating.validate_loop_bounds`](ref:parrot_tools.browsing.templating).
