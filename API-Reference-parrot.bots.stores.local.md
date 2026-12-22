# parrot.bots.stores.local

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/bots/stores/local.py)

LocalKBMixin: Mixin to add local markdown KB support to agents.

This mixin provides automatic loading of markdown knowledge bases from
the agent's local directory structure (AGENTS_DIR/<agent_name>/kb/).

## Alias `AGENTS_DIR`

Re-exported from [`parrot.conf.AGENTS_DIR`](API-Reference-parrot.conf).

## Class `LocalKBMixin`

Mixin to add local markdown KB support to agents.

This mixin provides:
- Automatic KB directory detection
- Loading of markdown files from AGENTS_DIR/<agent_name>/kb/
- Integration with the agent's knowledge_bases list
- Proper error handling and logging

### Method `LocalKBMixin.configure_local_kb`

Configure local markdown KB for this agent.

Called automatically during configure().
Loads markdown files from AGENTS_DIR/<agent_name>/kb/

Process:
1. Locate agent's KB directory
2. Scan for .md files
3. Create LocalMarkdownKB instance
4. Load and vectorize documents
5. Add to agent's knowledge_bases list

This method fails gracefully - if no KB exists or loading fails,
the agent continues without local KB.

`configure_local_kb() -> None`

### Method `LocalKBMixin.has_local_kb`

Check if agent has a local KB loaded.

`has_local_kb() -> bool`

Returns: `bool` — True if local KB is present in knowledge_bases

### Method `LocalKBMixin.get_local_kb_info`

Get information about the loaded local KB.

`get_local_kb_info() -> Optional[dict]`

Returns: `Optional[dict]` — Optional[dict]: KB info including name, directory, files count
