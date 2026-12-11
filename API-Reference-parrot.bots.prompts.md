# parrot.bots.prompts

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/bots/prompts/__init__.py)

Collection of useful prompts for Chatbots.

This package provides both the new composable prompt layer system
and legacy prompt templates for backward compatibility.

New API (recommended):
    from parrot.bots.prompts import PromptLayer, PromptBuilder, LayerPriority
    from parrot.bots.prompts import get_preset, register_preset, list_presets

Legacy API (still supported):
    from parrot.bots.prompts import BASIC_SYSTEM_PROMPT, AGENT_PROMPT

## Alias `AGENT_BEHAVIOR_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.AGENT_BEHAVIOR_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `AGENT_CONTEXT_LAYER`

Re-exported from [`parrot.bots.prompts.agent_context.AGENT_CONTEXT_LAYER`](API-Reference-parrot.bots.prompts.agent_context).

## Alias `AGENT_PROMPT`

Re-exported from [`parrot.bots.prompts.agents.AGENT_PROMPT`](API-Reference-parrot.bots.prompts.agents).

## Alias `AGENT_PROMPT_SUFFIX`

Re-exported from [`parrot.bots.prompts.agents.AGENT_PROMPT_SUFFIX`](API-Reference-parrot.bots.prompts.agents).

## Attribute `BASIC_SYSTEM_PROMPT`

## Alias `BEHAVIOR_LAYER`

Re-exported from [`parrot.bots.prompts.layers.BEHAVIOR_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `COMPANY_CONTEXT_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.COMPANY_CONTEXT_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Attribute `COMPANY_SYSTEM_PROMPT`

## Alias `CREW_CONTEXT_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.CREW_CONTEXT_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `CacheableSegment`

Re-exported from [`parrot.bots.prompts.segments.CacheableSegment`](API-Reference-parrot.bots.prompts.segments).

## Alias `DATAFRAME_CONTEXT_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.DATAFRAME_CONTEXT_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Attribute `DEFAULT_BACKHISTORY`

## Attribute `DEFAULT_CAPABILITIES`

## Attribute `DEFAULT_GOAL`

## Attribute `DEFAULT_RATIONALE`

## Attribute `DEFAULT_ROLE`

## Alias `FORMAT_INSTRUCTIONS`

Re-exported from [`parrot.bots.prompts.agents.FORMAT_INSTRUCTIONS`](API-Reference-parrot.bots.prompts.agents).

## Alias `IDENTITY_LAYER`

Re-exported from [`parrot.bots.prompts.layers.IDENTITY_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Attribute `INFOGRAPHIC_ENHANCE_PROMPT`

## Attribute `INFOGRAPHIC_SYSTEM_PROMPT_ADDON`

## Attribute `INTERACTIVE_ENHANCE_PROMPT`

## Attribute `INTERACTIVE_SYSTEM_PROMPT_ADDON`

## Alias `JIRA_GROUNDING_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.JIRA_GROUNDING_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `JIRA_WORKFLOW_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.JIRA_WORKFLOW_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `KNOWLEDGE_LAYER`

Re-exported from [`parrot.bots.prompts.layers.KNOWLEDGE_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `KNOWLEDGE_SCOPE_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.KNOWLEDGE_SCOPE_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `LayerPriority`

Re-exported from [`parrot.bots.prompts.layers.LayerPriority`](API-Reference-parrot.bots.prompts.layers).

## Alias `OUTPUT_LAYER`

Re-exported from [`parrot.bots.prompts.layers.OUTPUT_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `OUTPUT_SYSTEM_PROMPT`

Re-exported from [`parrot.bots.prompts.output_generation.OUTPUT_SYSTEM_PROMPT`](API-Reference-parrot.bots.prompts.output_generation).

## Alias `PRE_INSTRUCTIONS_LAYER`

Re-exported from [`parrot.bots.prompts.layers.PRE_INSTRUCTIONS_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `PromptBuilder`

Re-exported from [`parrot.bots.prompts.builder.PromptBuilder`](API-Reference-parrot.bots.prompts.builder).

## Alias `PromptLayer`

Re-exported from [`parrot.bots.prompts.layers.PromptLayer`](API-Reference-parrot.bots.prompts.layers).

## Alias `RAG_GROUNDING_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.RAG_GROUNDING_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `RenderPhase`

Re-exported from [`parrot.bots.prompts.layers.RenderPhase`](API-Reference-parrot.bots.prompts.layers).

## Alias `SECURITY_LAYER`

Re-exported from [`parrot.bots.prompts.layers.SECURITY_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `SQL_DIALECT_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.SQL_DIALECT_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `STRICT_GROUNDING_LAYER`

Re-exported from [`parrot.bots.prompts.domain_layers.STRICT_GROUNDING_LAYER`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `TOOLS_LAYER`

Re-exported from [`parrot.bots.prompts.layers.TOOLS_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `USER_SESSION_LAYER`

Re-exported from [`parrot.bots.prompts.layers.USER_SESSION_LAYER`](API-Reference-parrot.bots.prompts.layers).

## Alias `get_domain_layer`

Re-exported from [`parrot.bots.prompts.domain_layers.get_domain_layer`](API-Reference-parrot.bots.prompts.domain_layers).

## Alias `get_preset`

Re-exported from [`parrot.bots.prompts.presets.get_preset`](API-Reference-parrot.bots.prompts.presets).

## Alias `list_presets`

Re-exported from [`parrot.bots.prompts.presets.list_presets`](API-Reference-parrot.bots.prompts.presets).

## Alias `register_preset`

Re-exported from [`parrot.bots.prompts.presets.register_preset`](API-Reference-parrot.bots.prompts.presets).
