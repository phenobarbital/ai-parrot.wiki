# parrot.setup.cli

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/setup/cli.py)

CLI entry point for the parrot setup wizard.

## Alias `WizardRunner`

Re-exported from [`parrot.setup.wizard.WizardRunner`](API-Reference-parrot.setup.wizard).

## Function `setup`

Interactive first-time setup wizard for AI-Parrot.

Guides you through:


  - Selecting an LLM provider and entering credentials
  - Writing credentials to the correct .env file
  - Optionally creating an Agent in AGENTS_DIR
  - Optionally generating app.py and run.py bootstrap files

Run 'parrot setup --force' to overwrite existing app.py / run.py.

`setup(force: bool) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `force` | `bool` |  |  |
