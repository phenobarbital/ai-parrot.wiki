# parrot.cli.devloop

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot/src/parrot/cli/devloop/__init__.py)

``parrot devloop`` — Interactive CLI console for dev-loop flows.

Click command surface registered in ``cli._lazy_commands`` as ``"devloop"``.
All heavy imports (``parrot.conf``, ``parrot.flows.dev_loop.*``) are deferred
into command bodies so ``parrot devloop --help`` stays fast.

## Alias `DevAgentSpec`

Re-exported from [`parrot.flows.dev_loop.models.DevAgentSpec`](API-Reference-parrot.flows.dev_loop.models).

## Function `devloop`

Interactive CLI console for dev-loop flows.

Run without a subcommand for the full interactive console,
or use 'run' / 'revise' subcommands for specific modes.

`devloop(ctx: click.Context) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ctx` | `click.Context` |  |  |

## Function `revise_cmd`

Start a revision-mode run.

Collects a RevisionBrief interactively or from a file, then dispatches
run_revision() on the dev-loop runner.

`revise_cmd(brief_file: str | None = None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief_file` | `str \| None` | `None` |  |

## Function `run_cmd`

Start a new dev-loop run.

Without --brief, opens the interactive console: a kind picker
(bug/enhancement/feature) routes bug/enhancement to the WorkBrief
wizard (byte-identical to before) and feature to the free-text
intake path (FEAT-388). With --brief and --yes, dispatches
non-interactively. The brief file's 'kind' field selects the topology:
'kind: feature' dispatches a FeatureBrief through the feature-mode
flow (document-driven planning, judge-panel QA, draft PR handoff);
any other/absent 'kind' dispatches the existing bug/enhancement/
new_feature WorkBrief path, unchanged.

`run_cmd(brief_file: str | None = None, skip_wizard: bool = False, dev_agent_flags: tuple[str, ...] = (), intake_text: str | None = None, headless: bool = False, command_socket: str | None = None, command_port: int | None = None, run_id: str | None = None, cancel_grace: float = 30.0) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `brief_file` | `str \| None` | `None` |  |
| `skip_wizard` | `bool` | `False` |  |
| `dev_agent_flags` | `tuple[str, ...]` | `()` |  |
| `intake_text` | `str \| None` | `None` |  |
| `headless` | `bool` | `False` |  |
| `command_socket` | `str \| None` | `None` |  |
| `command_port` | `int \| None` | `None` |  |
| `run_id` | `str \| None` | `None` |  |
| `cancel_grace` | `float` | `30.0` |  |
