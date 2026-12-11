# parrot.skills

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/skills/__init__.py)

AI-Parrot Skills Module (top-level namespace).

Git-like versioned skill/knowledge registry that enables agents to:
- Document learned skills and patterns
- Version control with unified diffs
- Search and discover relevant skills
- Auto-extract skills from conversations

Every export resolves lazily on first access (PEP 562): importing a submodule such as
``parrot.skills.models`` runs this package first, and the eager imports pulled ``parrot.bots`` and the
navconfig bootstrap into import-light consumers such as the ``parrot sdd`` helpers (issue:f82571ff889e).

## Alias `ContentType`

Re-exported from [`parrot.skills.models.ContentType`](API-Reference-parrot.skills.models).

## Alias `ExtractedSkill`

Re-exported from [`parrot.skills.models.ExtractedSkill`](API-Reference-parrot.skills.models).

## Alias `ReadSkillArgs`

Re-exported from [`parrot.skills.models.ReadSkillArgs`](API-Reference-parrot.skills.models).

## Alias `RoutedSkill`

Re-exported from [`parrot.skills.routing.RoutedSkill`](API-Reference-parrot.skills.routing).

## Alias `SearchSkillArgs`

Re-exported from [`parrot.skills.models.SearchSkillArgs`](API-Reference-parrot.skills.models).

## Alias `Skill`

Re-exported from [`parrot.skills.models.Skill`](API-Reference-parrot.skills.models).

## Alias `SkillCategory`

Re-exported from [`parrot.skills.models.SkillCategory`](API-Reference-parrot.skills.models).

## Alias `SkillDefinition`

Re-exported from [`parrot.skills.models.SkillDefinition`](API-Reference-parrot.skills.models).

## Alias `SkillFileRegistry`

Re-exported from [`parrot.skills.file_registry.SkillFileRegistry`](API-Reference-parrot.skills.file_registry).

## Alias `SkillFileToolkit`

Re-exported from [`parrot.skills.tools.SkillFileToolkit`](API-Reference-parrot.skills.tools).

## Alias `SkillLoadReject`

Re-exported from [`parrot.skills.models.SkillLoadReject`](API-Reference-parrot.skills.models).

## Alias `SkillLoadReport`

Re-exported from [`parrot.skills.models.SkillLoadReport`](API-Reference-parrot.skills.models).

## Alias `SkillMetadata`

Re-exported from [`parrot.skills.models.SkillMetadata`](API-Reference-parrot.skills.models).

## Alias `SkillRegistry`

Re-exported from [`parrot.skills.store.SkillRegistry`](API-Reference-parrot.skills.store).

## Alias `SkillRegistryHooks`

Re-exported from [`parrot.skills.mixin.SkillRegistryHooks`](API-Reference-parrot.skills.mixin).

## Alias `SkillRegistryMixin`

Re-exported from [`parrot.skills.mixin.SkillRegistryMixin`](API-Reference-parrot.skills.mixin).

## Alias `SkillRegistryToolkit`

Re-exported from [`parrot.skills.tools.SkillRegistryToolkit`](API-Reference-parrot.skills.tools).

## Alias `SkillRouter`

Re-exported from [`parrot.skills.routing.SkillRouter`](API-Reference-parrot.skills.routing).

## Alias `SkillRoutingIndex`

Re-exported from [`parrot.skills.routing.SkillRoutingIndex`](API-Reference-parrot.skills.routing).

## Alias `SkillSearchResult`

Re-exported from [`parrot.skills.models.SkillSearchResult`](API-Reference-parrot.skills.models).

## Alias `SkillSource`

Re-exported from [`parrot.skills.models.SkillSource`](API-Reference-parrot.skills.models).

## Alias `SkillStatus`

Re-exported from [`parrot.skills.models.SkillStatus`](API-Reference-parrot.skills.models).

## Alias `SkillTokenLimitError`

Re-exported from [`parrot.skills.models.SkillTokenLimitError`](API-Reference-parrot.skills.models).

## Alias `SkillTurn`

Re-exported from [`parrot.skills.resolver.SkillTurn`](API-Reference-parrot.skills.resolver).

## Alias `SkillTurnResolver`

Re-exported from [`parrot.skills.resolver.SkillTurnResolver`](API-Reference-parrot.skills.resolver).

## Alias `SkillVersion`

Re-exported from [`parrot.skills.models.SkillVersion`](API-Reference-parrot.skills.models).

## Alias `SkillView`

Re-exported from [`parrot.skills.tenancy.SkillView`](API-Reference-parrot.skills.tenancy).

## Alias `SkillsDirectoryLoader`

Re-exported from [`parrot.skills.loader.SkillsDirectoryLoader`](API-Reference-parrot.skills.loader).

## Alias `TenantTreeReport`

Re-exported from [`parrot.skills.tenancy.TenantTreeReport`](API-Reference-parrot.skills.tenancy).

## Alias `UploadSkillArgs`

Re-exported from [`parrot.skills.models.UploadSkillArgs`](API-Reference-parrot.skills.models).

## Alias `apply_unified_diff`

Re-exported from [`parrot.skills.store.apply_unified_diff`](API-Reference-parrot.skills.store).

## Alias `compute_unified_diff`

Re-exported from [`parrot.skills.store.compute_unified_diff`](API-Reference-parrot.skills.store).

## Alias `create_skill_registry`

Re-exported from [`parrot.skills.store.create_skill_registry`](API-Reference-parrot.skills.store).

## Alias `create_skill_tools`

Re-exported from [`parrot.skills.tools.create_skill_tools`](API-Reference-parrot.skills.tools).

## Alias `create_skill_trigger_middleware`

Re-exported from [`parrot.skills.middleware.create_skill_trigger_middleware`](API-Reference-parrot.skills.middleware).

## Alias `current_active_skill`

Re-exported from [`parrot.skills.tenancy.current_active_skill`](API-Reference-parrot.skills.tenancy).

## Alias `current_skill_tenant`

Re-exported from [`parrot.skills.tenancy.current_skill_tenant`](API-Reference-parrot.skills.tenancy).

## Alias `detect_trigger`

Re-exported from [`parrot.skills.resolver.detect_trigger`](API-Reference-parrot.skills.resolver).

## Alias `parse_skill_directory`

Re-exported from [`parrot.skills.parsers.parse_skill_directory`](API-Reference-parrot.skills.parsers).

## Alias `parse_skill_file`

Re-exported from [`parrot.skills.parsers.parse_skill_file`](API-Reference-parrot.skills.parsers).

## Alias `render_skills_prompt_layer`

Re-exported from [`parrot.skills.prompt.render_skills_prompt_layer`](API-Reference-parrot.skills.prompt).

## Alias `set_active_skill`

Re-exported from [`parrot.skills.tenancy.set_active_skill`](API-Reference-parrot.skills.tenancy).

## Alias `validate_tenant_id`

Re-exported from [`parrot.skills.tenancy.validate_tenant_id`](API-Reference-parrot.skills.tenancy).
