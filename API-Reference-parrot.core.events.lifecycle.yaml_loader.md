# parrot.core.events.lifecycle.yaml_loader

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.2.0/packages/ai-parrot/src/parrot/core/events/lifecycle/yaml_loader.py)

YAML declarative events block parser and wiring helper.

FEAT-176 — Lifecycle Events System (TASK-1196).

FEAT-317: the generic wiring engine (``wire_events``, dotted-path
resolution, ``where:`` predicates) was extracted to
``navigator_eventbus.lifecycle.yaml_loader`` (FEAT-313). This module now
retains only ai-parrot's event-name table and registers it with the
package's injectable ``register_event_names()`` registry.

Allows agent YAML definitions to declare lifecycle event subscribers inline::

    events:
      forward_to_global: false
      subscribers:
        - handler: mypackage.callbacks:on_tool_call
          events: [BeforeToolCallEvent, AfterToolCallEvent]
          where:
            tool_name: [jira_create_issue, jira_update_issue]
          forward_to_bus: false
        - provider: mypackage.providers:MyProvider
          config:
            endpoint: "https://hooks.example.com"

## Attribute `EVENT_CLASSES`

Type: `dict[str, type]`

## Alias `wire_events`

Re-exported from `navigator_eventbus.lifecycle.yaml_loader.wire_events`.
