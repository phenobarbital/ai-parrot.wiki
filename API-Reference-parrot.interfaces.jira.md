# parrot.interfaces.jira

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/interfaces/jira/__init__.py)

Shared Jira read interface (FEAT-454).

One connection/auth + parsing core reused by:

* ``parrot_tools.jiratoolkit.JiraToolkit`` — agent-facing tools (TASK-2402
  delegates its read methods here)
* ``parrot.knowledge.wiki.jira_sync`` — the `issues` wiki namespace sweep

This mirrors ``parrot.interfaces.obsidian``, whose docstring states the same
intent: "One vault-access + parsing core reused by ObsidianToolkit, the
loaders, and wiki vault_scan."

The ``jira`` distribution is an optional, lazily-imported dependency —
importing this package must never require it to be installed.

## Alias `JiraAttachmentRef`

Re-exported from [`parrot.interfaces.jira.models.JiraAttachmentRef`](API-Reference-parrot.interfaces.jira.models).

## Alias `JiraAuthError`

Re-exported from [`parrot.interfaces.jira.errors.JiraAuthError`](API-Reference-parrot.interfaces.jira.errors).

## Alias `JiraChangeEvent`

Re-exported from [`parrot.interfaces.jira.models.JiraChangeEvent`](API-Reference-parrot.interfaces.jira.models).

## Alias `JiraDependencyError`

Re-exported from [`parrot.interfaces.jira.errors.JiraDependencyError`](API-Reference-parrot.interfaces.jira.errors).

## Alias `JiraInterface`

Re-exported from [`parrot.interfaces.jira.client.JiraInterface`](API-Reference-parrot.interfaces.jira.client).

## Alias `JiraInterfaceError`

Re-exported from [`parrot.interfaces.jira.errors.JiraInterfaceError`](API-Reference-parrot.interfaces.jira.errors).

## Alias `JiraIssue`

Re-exported from [`parrot.interfaces.jira.models.JiraIssue`](API-Reference-parrot.interfaces.jira.models).

## Alias `JiraIssueLink`

Re-exported from [`parrot.interfaces.jira.models.JiraIssueLink`](API-Reference-parrot.interfaces.jira.models).

## Alias `JiraIssueLinkKind`

Re-exported from [`parrot.interfaces.jira.models.JiraIssueLinkKind`](API-Reference-parrot.interfaces.jira.models).

## Alias `JiraPerson`

Re-exported from [`parrot.interfaces.jira.models.JiraPerson`](API-Reference-parrot.interfaces.jira.models).

## Alias `JiraRemoteLink`

Re-exported from [`parrot.interfaces.jira.models.JiraRemoteLink`](API-Reference-parrot.interfaces.jira.models).

## Alias `SiteUrlResolver`

Re-exported from [`parrot.interfaces.jira.site.SiteUrlResolver`](API-Reference-parrot.interfaces.jira.site).

## Alias `fetch_site_url`

Re-exported from [`parrot.interfaces.jira.site.fetch_site_url`](API-Reference-parrot.interfaces.jira.site).

## Alias `is_gateway_url`

Re-exported from [`parrot.interfaces.jira.site.is_gateway_url`](API-Reference-parrot.interfaces.jira.site).

## Alias `parse_issue`

Re-exported from [`parrot.interfaces.jira.parse.parse_issue`](API-Reference-parrot.interfaces.jira.parse).
