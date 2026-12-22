# parrot.integrations.devloop.briefs

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot-integrations/src/parrot/integrations/devloop/briefs.py)

Command + requester + config → validated dev-loop brief (spec §3 Module 5, §7 defaults).

## Alias `DevLoopCommand`

Re-exported from [`parrot.integrations.devloop.models.DevLoopCommand`](API-Reference-parrot.integrations.devloop.models).

## Alias `DevLoopIntegrationConfig`

Re-exported from [`parrot.integrations.devloop.models.DevLoopIntegrationConfig`](API-Reference-parrot.integrations.devloop.models).

## Alias `DevRequestBrief`

Re-exported from [`parrot.flows.dev_flow.models.DevRequestBrief`](API-Reference-parrot.flows.dev_flow.models).

## Alias `Requester`

Re-exported from [`parrot.integrations.devloop.models.Requester`](API-Reference-parrot.integrations.devloop.models).

## Alias `ShellCriterion`

Re-exported from [`parrot.flows.dev_loop.ShellCriterion`](API-Reference-parrot.flows.dev_loop).

## Alias `WorkBrief`

Re-exported from [`parrot.flows.dev_loop.WorkBrief`](API-Reference-parrot.flows.dev_loop).

## Function `brief_summary_fields`

Display projection for the confirm card (both kinds, spec §7).

`brief_summary_fields(brief: BaseModel) -> Dict[str, str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  | A ``WorkBrief`` or ``DevRequestBrief`` instance. |

Returns: `Dict[str, str]` — A flat ``{field_name: display_value}`` mapping suitable for a Block Kit confirm card.

## Function `brief_to_file`

Write ``<directory>/<run_id>.brief.json`` (mode 0600).

`brief_to_file(brief: BaseModel, directory: str, run_id: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief` | `BaseModel` |  | The validated brief to persist. |
| `directory` | `str` |  | Target directory (created if missing, mode 0700). |
| `run_id` | `str` |  | The run id; used verbatim as the file stem. |

Returns: `str` — The written file's path.

## Function `build_bug_brief`

Build a ``WorkBrief(kind="bug")`` with the spec §7 defaults.

Q2 resolved: the configured ``default_acceptance_criteria`` is used
unless ``--ac`` overrides it for this run.

`build_bug_brief(command: DevLoopCommand, requester: Requester, config: DevLoopIntegrationConfig, *, reporter: str, escalation_assignee: str) -> WorkBrief`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `DevLoopCommand` |  | The parsed ``/devloop`` command. |
| `requester` | `Requester` |  | The channel-neutral identity of the caller (currently unused here — kept for a uniform builder signature and possible future per-requester defaults). |
| `config` | `DevLoopIntegrationConfig` |  | The bot's ``devloop:`` config. |
| `reporter` | `str` |  | Resolved Jira reporter identity. |
| `escalation_assignee` | `str` |  | Resolved Jira escalation identity. |

Returns: `WorkBrief` — The validated :class:`WorkBrief`.

## Function `build_feature_brief`

Build a ``DevRequestBrief(kind="new_feature")``.

`build_feature_brief(command: DevLoopCommand, config: DevLoopIntegrationConfig) -> DevRequestBrief`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `command` | `DevLoopCommand` |  | The parsed ``/devloop`` command. |
| `config` | `DevLoopIntegrationConfig` |  | The bot's ``devloop:`` config (unused today — kept for a uniform builder signature with :func:`build_bug_brief`). |

Returns: `DevRequestBrief` — The validated :class:`DevRequestBrief`.
