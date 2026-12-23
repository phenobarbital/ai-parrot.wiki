# parrot.interfaces.jira.parse

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/interfaces/jira/parse.py)

Pure raw-Jira-JSON → :class:`JiraIssue` projection (FEAT-454, M1).

``parse_issue`` is a deterministic function of its inputs: no network, no
filesystem, no LLM, no clock. It is the PII boundary for this feature (G9) —
every Jira user object is routed through :func:`_person`, which reads only
``accountId`` and ``displayName`` and never spreads or `model_validate`s the
raw dict, so ``emailAddress`` (present on every raw Jira user object) can
never reach a :class:`JiraPerson` instance.

## Alias `JiraAttachmentRef`

Re-exported from [`parrot.interfaces.jira.models.JiraAttachmentRef`](API-Reference-parrot.interfaces.jira.models).

## Alias `JiraChangeEvent`

Re-exported from [`parrot.interfaces.jira.models.JiraChangeEvent`](API-Reference-parrot.interfaces.jira.models).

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

## Attribute `logger`

## Function `parse_issue`

Project a raw Jira issue payload into a validated :class:`JiraIssue`.

Pure: no network, no filesystem, no LLM, no clock. Called twice with the
same arguments, it returns equal models (G2).

`parse_issue(raw: dict[str, Any], *, base_url: str, ac_field_id: str | None = None, raw_remote_links: list[dict[str, Any]] | None = None) -> JiraIssue`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `raw` | `dict[str, Any]` |  | Raw Jira issue JSON (as returned by ``GET /issue/{key}`` with ``expand=renderedFields,changelog``). |
| `base_url` | `str` |  | Jira instance base URL, used to build the browse ``url``. |
| `ac_field_id` | `str \| None` | `None` | Resolved acceptance-criteria custom field id (see ``JiraInterface.resolve_ac_field_id``, TASK-2400), or ``None`` to omit the acceptance-criteria section entirely. |
| `raw_remote_links` | `list[dict[str, Any]] \| None` | `None` | Raw ``/remotelink`` entries for this issue, fetched separately via ``JiraInterface.get_remote_links`` (remote links live on their own endpoint, never in ``fields``) — or ``None`` to omit them entirely. Optional and additive: every existing caller that omits it keeps getting ``remote_links=[]``, exactly as before. |

Returns: `JiraIssue` — A validated :class:`JiraIssue`.

Raises:

- `ValueError` — If a required field (``key``, ``issue_id``,
``project_key``, ``issue_type``, ``status``, ``summary``) is
missing from the payload — never a bare ``KeyError``.
