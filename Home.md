# Technical Reference

Release: `3.1.3`
Commit: `d7c4dcc3c2bc8e04dcfbb8154a69563621643c2c`
[Informative site](https://phenobarbital.github.io/ai-parrot/docs/)


## Architecture

15 page(s)

- [1. MCP Server — exposing tools as a service](Architecture-1.-MCP-Server-%E2%80%94-exposing-tools-as-a-service)
- [2. A2A — exposing agents and orchestrators as services](Architecture-2.-A2A-%E2%80%94-exposing-agents-and-orchestrators-as-services)
- [3. Toolkits for third party services and Cloud Security composition](Architecture-3.-Toolkits-for-third-party-services-and-Cloud-Security-composition)
- [4. Interaction surface — WebSockets, audio, integrations](Architecture-4.-Interaction-surface-%E2%80%94-WebSockets%2C-audio%2C-integrations)
- [5. Hardening — anti prompt injection, PBAC and tool gating](Architecture-5.-Hardening-%E2%80%94-anti-prompt-injection%2C-PBAC-and-tool-gating)
- [6. Cross cutting concerns and reference deployment](Architecture-6.-Cross-cutting-concerns-and-reference-deployment)
- [7. AgentCrew — Sequential, Parallel, Flow and Loop execution](Architecture-7.-AgentCrew-%E2%80%94-Sequential%2C-Parallel%2C-Flow-and-Loop-execution)
- [8. AgentsFlow — DAG first orchestration with per node FSM](Architecture-8.-AgentsFlow-%E2%80%94-DAG-first-orchestration-with-per-node-FSM)
- [9. Ontologic RAG — graph first retrieval, intent routing & multi tenant knowledge](Architecture-9.-Ontologic-RAG-%E2%80%94-graph-first-retrieval%2C-intent-routing-%26-multi-tenant-knowledge)
- [10. Observability — OpenLIT + OpenTelemetry](Architecture-10.-Observability-%E2%80%94-OpenLIT-%2B-OpenTelemetry)
- [Class Catalog by Module](Architecture-Class-Catalog-by-Module)
- [Module level Functions Catalog](Architecture-Module-level-Functions-Catalog)
- [AI Parrot — Exposure, Interoperability & Hardening Architecture](Architecture-AI-Parrot-%E2%80%94-Exposure%2C-Interoperability-%26-Hardening-Architecture)
- [Agent Mesh](Architecture-Agent-Mesh)
- [AgentService — Standalone Runtime for Autonomous Agents](Architecture-AgentService-%E2%80%94-Standalone-Runtime-for-Autonomous-Agents)


## Clients

12 page(s)

- [AbstractClient: The Provider Client Family](Clients-AbstractClient-The-Provider-Client-Family)
- [Anthropic client](Clients-Anthropic-client)
- [Bedrock Converse and Nova text clients](Clients-Bedrock-Converse-and-Nova-text-clients)
- [Bedrock Mantle Client](Clients-Bedrock-Mantle-Client)
- [Gemini 4 native client](Clients-Gemini-4-native-client)
- [Google thinking policy](Clients-Google-thinking-policy)
- [TypeSafe System One Client (`JevClient`)](Clients-TypeSafe-System-One-Client-%28%60JevClient%60%29)
- [Meta Model API Client (Muse Spark)](Clients-Meta-Model-API-Client-%28Muse-Spark%29)
- [OpenAI Compatible Client Base (`OpenAIBaseClient`)](Clients-OpenAI-Compatible-Client-Base-%28%60OpenAIBaseClient%60%29)
- [Per Loop LLM Client Cache](Clients-Per-Loop-LLM-Client-Cache)
- [Question Token Budgets (Bedrock Converse, Nova text, Bedrock Mantle)](Clients-Question-Token-Budgets-%28Bedrock-Converse%2C-Nova-text%2C-Bedrock-Mantle%29)
- [Tool Loop Guards: Duplicate Failure Blocking and Spiral Halts](Clients-Tool-Loop-Guards-Duplicate-Failure-Blocking-and-Spiral-Halts)


## Bots & Agents

37 page(s)

- [Agent Configure Lifecycle](Bots-%26-Agents-Agent-Configure-Lifecycle)
- [AgentTalk HTTP and WebSocket Rate Limiting](Bots-%26-Agents-AgentTalk-HTTP-and-WebSocket-Rate-Limiting)
- [AgentTalk Integration Guide](Bots-%26-Agents-AgentTalk-Integration-Guide)
- [Agent Configuration via `agents.yaml`](Bots-%26-Agents-Agent-Configuration-via-%60agents.yaml%60)
- [AgentFactory HTTP API](Bots-%26-Agents-AgentFactory-HTTP-API)
- [Agent Studio — API Reference](Bots-%26-Agents-Agent-Studio-%E2%80%94-API-Reference)
- [Agent CLI Daemon (agentd)](Bots-%26-Agents-Agent-CLI-Daemon-%28agentd%29)
- [FirefliesInsightsAgent](Bots-%26-Agents-FirefliesInsightsAgent)
- [Follow up Suggestion Chips (FEAT 752)](Bots-%26-Agents-Follow-up-Suggestion-Chips-%28FEAT-752%29)
- [Ontology company agent](Bots-%26-Agents-Ontology-company-agent)
- [Agents and Chatbots: The Bot Class Hierarchy](Bots-%26-Agents-Agents-and-Chatbots-The-Bot-Class-Hierarchy)
- [Agent Studio — database storage (host guide)](Bots-%26-Agents-Agent-Studio-%E2%80%94-database-storage-%28host-guide%29)
- [Ephemeral User Agents — Frontend Integration Handoff](Bots-%26-Agents-Ephemeral-User-Agents-%E2%80%94-Frontend-Integration-Handoff)
- [`parrot agent` — Agent Terminal Workspace](Bots-%26-Agents-%60parrot-agent%60-%E2%80%94-Agent-Terminal-Workspace)
- [Crew Handler](Bots-%26-Agents-Crew-Handler)
- [Database Agent](Bots-%26-Agents-Database-Agent)
- [Running the CVE Experts](Bots-%26-Agents-Running-the-CVE-Experts)
- [Domain Experts (FEAT 778)](Bots-%26-Agents-Domain-Experts-%28FEAT-778%29)
- [FEAT 437](Bots-%26-Agents-FEAT-437)
- [LLM resilience policy (timeout, retry, fallback)](Bots-%26-Agents-LLM-resilience-policy-%28timeout%2C-retry%2C-fallback%29)
- [Technical Voice Guide (AgentTalk Voice) for Frontend](Bots-%26-Agents-Technical-Voice-Guide-%28AgentTalk-Voice%29-for-Frontend)
- [AgentDashboard — A2UI v1.0 Technical Reference for `navigator frontend next`](Bots-%26-Agents-AgentDashboard-%E2%80%94-A2UI-v1.0-Technical-Reference-for-%60navigator-frontend-next%60)
- [Graph Database Toolkit](Bots-%26-Agents-Graph-Database-Toolkit)
- [Semantic UI Model → Adaptive Cards (FEAT 303)](Bots-%26-Agents-Semantic-UI-Model-%E2%86%92-Adaptive-Cards-%28FEAT-303%29)
- [Exposing an AI Parrot Agent as an MCP Server](Bots-%26-Agents-Exposing-an-AI-Parrot-Agent-as-an-MCP-Server)
- [AgentCrew User Guide](Bots-%26-Agents-AgentCrew-User-Guide)
- [AgentsFlow User Guide](Bots-%26-Agents-AgentsFlow-User-Guide)
- [Crew Definition Storage](Bots-%26-Agents-Crew-Definition-Storage)
- [A2UI Agent Functions Runtime — the v1.0 RPC leg (FEAT 469)](Bots-%26-Agents-A2UI-Agent-Functions-Runtime-%E2%80%94-the-v1.0-RPC-leg-%28FEAT-469%29)
- [Capabilities of an AI Parrot Analytical Agent (PandasAgent)](Bots-%26-Agents-Capabilities-of-an-AI-Parrot-Analytical-Agent-%28PandasAgent%29)
- [Agent Security Guardrails (FEAT 761)](Bots-%26-Agents-Agent-Security-Guardrails-%28FEAT-761%29)
- [SpawnSubAgentTool](Bots-%26-Agents-SpawnSubAgentTool)
- [Testagent](Bots-%26-Agents-Testagent)
- [Agentic End to End Testing (FEAT 581)](Bots-%26-Agents-Agentic-End-to-End-Testing-%28FEAT-581%29)
- [Uiagent](Bots-%26-Agents-Uiagent)
- [WebAgent — Browser Interaction via Chrome DevTools](Bots-%26-Agents-WebAgent-%E2%80%94-Browser-Interaction-via-Chrome-DevTools)
- [WebNavigatorAgent — Catalogued Web Navigation on Your Chrome Profile](Bots-%26-Agents-WebNavigatorAgent-%E2%80%94-Catalogued-Web-Navigation-on-Your-Chrome-Profile)


## Memory

14 page(s)

- [ExecutionMemory Integration Guide](Memory-ExecutionMemory-Integration-Guide)
- [Agent Brain](Memory-Agent-Brain)
- [Agent Memory](Memory-Agent-Memory)
- [Consolidation Gate](Memory-Consolidation-Gate)
- [Conversation History Ownership](Memory-Conversation-History-Ownership)
- [Conversation Memory Subsystem Overview](Memory-Conversation-Memory-Subsystem-Overview)
- [Dream Cycle — episodic → wiki brain consolidation](Memory-Dream-Cycle-%E2%80%94-episodic-%E2%86%92-wiki-brain-consolidation)
- [Durable Conversation Memory](Memory-Durable-Conversation-Memory)
- [Memory Dynamics](Memory-Memory-Dynamics)
- [Per Turn Conversation Compaction](Memory-Per-Turn-Conversation-Compaction)
- [Prospective Intentions](Memory-Prospective-Intentions)
- [Recoverable Task Memory (FEAT 538)](Memory-Recoverable-Task-Memory-%28FEAT-538%29)
- [Task Memory — Phase 0 Integration Map (FEAT 538 / TASK 2970)](Memory-Task-Memory-%E2%80%94-Phase-0-Integration-Map-%28FEAT-538-TASK-2970%29)
- [User Memory](Memory-User-Memory)


## Knowledge

27 page(s)

- [Bookstore Agentic Retrieval](Knowledge-Bookstore-Agentic-Retrieval)
- [Bookstore in Codex](Knowledge-Bookstore-in-Codex)
- [Bookstore Conceptual Relations — the book graph (FEAT 533)](Knowledge-Bookstore-Conceptual-Relations-%E2%80%94-the-book-graph-%28FEAT-533%29)
- [Bookstore notebooks](Knowledge-Bookstore-notebooks)
- [Contracts catalog performance (FEAT 539, AC14)](Knowledge-Contracts-catalog-performance-%28FEAT-539%2C-AC14%29)
- [Contracts pilot acceptance — Bob's twelve cases (FEAT 539, AC15)](Knowledge-Contracts-pilot-acceptance-%E2%80%94-Bob%27s-twelve-cases-%28FEAT-539%2C-AC15%29)
- [Contracts Card & Ontology (FEAT 539)](Knowledge-Contracts-Card-%26-Ontology-%28FEAT-539%29)
- [Luau parser resource policy (FEAT 532 TASK 2896)](Knowledge-Luau-parser-resource-policy-%28FEAT-532-TASK-2896%29)
- [Glossary of Terms (FEAT 917)](Knowledge-Glossary-of-Terms-%28FEAT-917%29)
- [GraphIndex core seams (FEAT 540)](Knowledge-GraphIndex-core-seams-%28FEAT-540%29)
- [Email graph](Knowledge-Email-graph)
- [GraphIndex — Structured Knowledge Graph Indexing](Knowledge-GraphIndex-%E2%80%94-Structured-Knowledge-Graph-Indexing)
- [Local Knowledge Base](Knowledge-Local-Knowledge-Base)
- [Procedure Graph — Assembly Manuals (FEAT 601)](Knowledge-Procedure-Graph-%E2%80%94-Assembly-Manuals-%28FEAT-601%29)
- [Ontology backend programme](Knowledge-Ontology-backend-programme)
- [Ontology governed operations](Knowledge-Ontology-governed-operations)
- [Ontology knowledge planes](Knowledge-Ontology-knowledge-planes)
- [SQLite ontology instance store](Knowledge-SQLite-ontology-instance-store)
- [Ontology vocabulary store](Knowledge-Ontology-vocabulary-store)
- [PageIndex Agentic Retrieval and Citations](Knowledge-PageIndex-Agentic-Retrieval-and-Citations)
- [PageIndex Generation Publication](Knowledge-PageIndex-Generation-Publication)
- [PageIndex Layout Structure Builder](Knowledge-PageIndex-Layout-Structure-Builder)
- [PageIndex Local MCP Toolkit](Knowledge-PageIndex-Local-MCP-Toolkit)
- [PageIndex Partial Search](Knowledge-PageIndex-Partial-Search)
- [PageIndex Segment Store](Knowledge-PageIndex-Segment-Store)
- [PageIndex Tree Optimizer](Knowledge-PageIndex-Tree-Optimizer)
- [PageIndex — Tree Based RAG for Document Retrieval](Knowledge-PageIndex-%E2%80%94-Tree-Based-RAG-for-Document-Retrieval)


## Tools & Toolkits

38 page(s)

- [ArxivTool for AI Parrot](Tools-%26-Toolkits-ArxivTool-for-AI-Parrot)
- [Accounting metrics layer](Tools-%26-Toolkits-Accounting-metrics-layer)
- [Agent datasets.yaml](Tools-%26-Toolkits-Agent-datasets.yaml)
- [Tool Result Compression Pipeline (FEAT 380)](Tools-%26-Toolkits-Tool-Result-Compression-Pipeline-%28FEAT-380%29)
- [Data Catalog](Tools-%26-Toolkits-Data-Catalog)
- [Dataset background refresh](Tools-%26-Toolkits-Dataset-background-refresh)
- [Dataset Context Profiles](Tools-%26-Toolkits-Dataset-Context-Profiles)
- [DatasetManager Implementation Walkthrough](Tools-%26-Toolkits-DatasetManager-Implementation-Walkthrough)
- [FredAPITool Documentation](Tools-%26-Toolkits-FredAPITool-Documentation)
- [EmployeeToolkit and Postgres hierarchy](Tools-%26-Toolkits-EmployeeToolkit-and-Postgres-hierarchy)
- [HoobaToolkit](Tools-%26-Toolkits-HoobaToolkit)
- [Jira text templates (JiraToolkit)](Tools-%26-Toolkits-Jira-text-templates-%28JiraToolkit%29)
- [Expose Toolkits as Local MCP (`parrot mcp local`)](Tools-%26-Toolkits-Expose-Toolkits-as-Local-MCP-%28%60parrot-mcp-local%60%29)
- [MultiStoreSearch Toolkit — Multi Origin Retrieval for Agents](Tools-%26-Toolkits-MultiStoreSearch-Toolkit-%E2%80%94-Multi-Origin-Retrieval-for-Agents)
- [Supervised Obscura Browser Integration](Tools-%26-Toolkits-Supervised-Obscura-Browser-Integration)
- [OdooFieldServiceToolkit](Tools-%26-Toolkits-OdooFieldServiceToolkit)
- [OdooHelpdeskToolkit — Softhealer helpdesk on Odoo 19](Tools-%26-Toolkits-OdooHelpdeskToolkit-%E2%80%94-Softhealer-helpdesk-on-Odoo-19)
- [OdooToolkit Capabilities](Tools-%26-Toolkits-OdooToolkit-Capabilities)
- [QuerysourceToolkit](Tools-%26-Toolkits-QuerysourceToolkit)
- [ReadOnlyRepoToolkit (FEAT 484)](Tools-%26-Toolkits-ReadOnlyRepoToolkit-%28FEAT-484%29)
- [PythonREPLTool Sandbox: Worker Process Execution Model](Tools-%26-Toolkits-PythonREPLTool-Sandbox-Worker-Process-Execution-Model)
- [Research Tools for Agents](Tools-%26-Toolkits-Research-Tools-for-Agents)
- [gVisor Installation Guide for AI Parrot Secure Sandbox](Tools-%26-Toolkits-gVisor-Installation-Guide-for-AI-Parrot-Secure-Sandbox)
- [SDD Sandbox — OS Setup](Tools-%26-Toolkits-SDD-Sandbox-%E2%80%94-OS-Setup)
- [Governed semantic layer](Tools-%26-Toolkits-Governed-semantic-layer)
- [Tool optimizations for Claude Code and Codex (FEAT 543)](Tools-%26-Toolkits-Tool-optimizations-for-Claude-Code-and-Codex-%28FEAT-543%29)
- [AbstractTool Clone Method](Tools-%26-Toolkits-AbstractTool-Clone-Method)
- [Toolbar API Documentation](Tools-%26-Toolkits-Toolbar-API-Documentation)
- [AudioNoteCaptureToolkit](Tools-%26-Toolkits-AudioNoteCaptureToolkit)
- [ExecutionPlanToolkit — Reference](Tools-%26-Toolkits-ExecutionPlanToolkit-%E2%80%94-Reference)
- [Host toolkits for Agent Studio](Tools-%26-Toolkits-Host-toolkits-for-Agent-Studio)
- [Infographic Authoring for Data Agents (FEAT 326)](Tools-%26-Toolkits-Infographic-Authoring-for-Data-Agents-%28FEAT-326%29)
- [InfographicToolkit — Reference](Tools-%26-Toolkits-InfographicToolkit-%E2%80%94-Reference)
- [Tool System Internals: Tools, Toolkits and ToolManager](Tools-%26-Toolkits-Tool-System-Internals-Tools%2C-Toolkits-and-ToolManager)
- [AI Parrot Tools Documentation](Tools-%26-Toolkits-AI-Parrot-Tools-Documentation)
- [User and employee toolkits](Tools-%26-Toolkits-User-and-employee-toolkits)
- [What If Scenario Analysis](Tools-%26-Toolkits-What-If-Scenario-Analysis)
- [Workday worker history](Tools-%26-Toolkits-Workday-worker-history)


## Flows

13 page(s)

- [DecisionFlowNode Usage Guide](Flows-DecisionFlowNode-Usage-Guide)
- [Multi Agent Orchestration: AgentCrew and AgentsFlow](Flows-Multi-Agent-Orchestration-AgentCrew-and-AgentsFlow)
- [Docker Tool Executor & Execution Policy](Flows-Docker-Tool-Executor-%26-Execution-Policy)
- [Generic Gate Host](Flows-Generic-Gate-Host)
- [HeartbeatManager — Per Agent Autonomous Heartbeat Loop](Flows-HeartbeatManager-%E2%80%94-Per-Agent-Autonomous-Heartbeat-Loop)
- [JobManager](Flows-JobManager)
- [Node Types Reference](Flows-Node-Types-Reference)
- [OrchestratorAgent — Multi Party Conferencing (`confer`)](Flows-OrchestratorAgent-%E2%80%94-Multi-Party-Conferencing-%28%60confer%60%29)
- [Planogram compliance cycle (perceive → identify → compare)](Flows-Planogram-compliance-cycle-%28perceive-%E2%86%92-identify-%E2%86%92-compare%29)
- [Planogram compliance — migrating configurations to the new cycle (FEAT 574, FEAT 612)](Flows-Planogram-compliance-%E2%80%94-migrating-configurations-to-the-new-cycle-%28FEAT-574%2C-FEAT-612%29)
- [Planogram perception spike — FEAT 574](Flows-Planogram-perception-spike-%E2%80%94-FEAT-574)
- [Scheduler backends in multi worker deployments](Flows-Scheduler-backends-in-multi-worker-deployments)
- [Thales User Guide](Flows-Thales-User-Guide)


## Experts

1 page(s)

- [Expert Stages and the Scope Grid](Experts-Expert-Stages-and-the-Scope-Grid)


## Skills

3 page(s)

- [Per tenant skills (FEAT 707)](Skills-Per-tenant-skills-%28FEAT-707%29)
- [Skill routing and trigger caching](Skills-Skill-routing-and-trigger-caching)
- [Skills system: discovery, toolkits and mixin](Skills-Skills-system-discovery%2C-toolkits-and-mixin)


## Stores & Loaders

14 page(s)

- [Contextual Embedding Headers](Stores-%26-Loaders-Contextual-Embedding-Headers)
- [DocumentDB Usage Patterns](Stores-%26-Loaders-DocumentDB-Usage-Patterns)
- [DocumentDB Interface Guide](Stores-%26-Loaders-DocumentDB-Interface-Guide)
- [DynamoDB Local (docker compose)](Stores-%26-Loaders-DynamoDB-Local-%28docker-compose%29)
- [Fully offline local agent with LanceDB (FEAT 542)](Stores-%26-Loaders-Fully-offline-local-agent-with-LanceDB-%28FEAT-542%29)
- [LanceDB vector, full text and hybrid store (FEAT 542)](Stores-%26-Loaders-LanceDB-vector%2C-full-text-and-hybrid-store-%28FEAT-542%29)
- [Loader Metadata Standard](Stores-%26-Loaders-Loader-Metadata-Standard)
- [Document Loaders for RAG](Stores-%26-Loaders-Document-Loaders-for-RAG)
- [Matryoshka Embedding Truncation](Stores-%26-Loaders-Matryoshka-Embedding-Truncation)
- [Parent Child Retrieval (Small to Big)](Stores-%26-Loaders-Parent-Child-Retrieval-%28Small-to-Big%29)
- [Storage Backends Guide](Stores-%26-Loaders-Storage-Backends-Guide)
- [User stores (Redis by default)](Stores-%26-Loaders-User-stores-%28Redis-by-default%29)
- [Vector Stores and Embeddings Reference](Stores-%26-Loaders-Vector-Stores-and-Embeddings-Reference)
- [Vector Store Handler — API Reference](Stores-%26-Loaders-Vector-Store-Handler-%E2%80%94-API-Reference)


## MCP & A2A

12 page(s)

- [A2A Secure Communication Demo](MCP-%26-A2A-A2A-Secure-Communication-Demo)
- [Agent as a Local MCP Server (parrot toolkits install agent)](MCP-%26-A2A-Agent-as-a-Local-MCP-Server-%28parrot-toolkits-install-agent%29)
- [add repository:](MCP-%26-A2A-add-repository)
- [GitHub MCP Installation and Usage](MCP-%26-A2A-GitHub-MCP-Installation-and-Usage)
- [MCP integration: client, server and agent tools](MCP-%26-A2A-MCP-integration-client%2C-server-and-agent-tools)
- [Create and configure agent](MCP-%26-A2A-Create-and-configure-agent)
- [Roost — local inter agent sub protocol](MCP-%26-A2A-Roost-%E2%80%94-local-inter-agent-sub-protocol)
- [Roost carriers](MCP-%26-A2A-Roost-carriers)
- [Governed peer consultation over Roost](MCP-%26-A2A-Governed-peer-consultation-over-Roost)
- [Roost performatives, protocols and obligations](MCP-%26-A2A-Roost-performatives%2C-protocols-and-obligations)
- [Simple Mcp Server](MCP-%26-A2A-Simple-Mcp-Server)
- [SimpleMCPServer Configuration](MCP-%26-A2A-SimpleMCPServer-Configuration)


## Server & APIs

27 page(s)

- [API Endpoints Reference](Server-%26-APIs-API-Endpoints-Reference)
- [Admin UI (FEAT 468)](Server-%26-APIs-Admin-UI-%28FEAT-468%29)
- [AgentTalk scoped agent instances](Server-%26-APIs-AgentTalk-scoped-agent-instances)
- [Standalone AgentTalk infographic panel](Server-%26-APIs-Standalone-AgentTalk-infographic-panel)
- [Standalone AgentTalk JavaScript SDK](Server-%26-APIs-Standalone-AgentTalk-JavaScript-SDK)
- [AgentTalk Streaming](Server-%26-APIs-AgentTalk-Streaming)
- [Infographic Render Endpoint — Reference](Server-%26-APIs-Infographic-Render-Endpoint-%E2%80%94-Reference)
- [EventBus v2 Configuration Reference (`[bus]` / `[bus.alerts]`)](Server-%26-APIs-EventBus-v2-Configuration-Reference-%28%60%5Bbus%5D%60-%60%5Bbus.alerts%5D%60%29)
- [EventBus v2 Migration Notes (FEAT 310)](Server-%26-APIs-EventBus-v2-Migration-Notes-%28FEAT-310%29)
- [EventBus v2 — Unified Event Fabric (FEAT 310)](Server-%26-APIs-EventBus-v2-%E2%80%94-Unified-Event-Fabric-%28FEAT-310%29)
- [Session file store](Server-%26-APIs-Session-file-store)
- [A2UI Dashboard + Widget Renderer — Frontend Build Guide](Server-%26-APIs-A2UI-Dashboard-%2B-Widget-Renderer-%E2%80%94-Frontend-Build-Guide)
- [Avatar Technical Guide (LiveAvatar Phase A) for Frontend](Server-%26-APIs-Avatar-Technical-Guide-%28LiveAvatar-Phase-A%29-for-Frontend)
- [Frontend Guide for SvelteKit: LiveAvatar FULL Mode and VoiceBot (FEAT 248)](Server-%26-APIs-Frontend-Guide-for-SvelteKit-LiveAvatar-FULL-Mode-and-VoiceBot-%28FEAT-248%29)
- [DEPRECATED: Native Voice Avatar (LiveAvatar Phase C) Technical Guide for Frontend](Server-%26-APIs-DEPRECATED-Native-Voice-Avatar-%28LiveAvatar-Phase-C%29-Technical-Guide-for-Frontend)
- [Technical Guide to Structured Artifacts for Frontend](Server-%26-APIs-Technical-Guide-to-Structured-Artifacts-for-Frontend)
- [Voice STT and TTS Endpoints for Agents (FEAT 941)](Server-%26-APIs-Voice-STT-and-TTS-Endpoints-for-Agents-%28FEAT-941%29)
- [VoiceBot · VoiceChatHandler · FEAT 245 — Frontend Guide for Realtime Conversation with Agents](Server-%26-APIs-VoiceBot-%C2%B7-VoiceChatHandler-%C2%B7-FEAT-245-%E2%80%94-Frontend-Guide-for-Realtime-Conversation-with-Agents)
- [Server Layer: BotManager and HTTP Handlers](Server-%26-APIs-Server-Layer-BotManager-and-HTTP-Handlers)
- [Infographic Handler — Frontend API Contract](Server-%26-APIs-Infographic-Handler-%E2%80%94-Frontend-API-Contract)
- [Interactive Artifacts — Frontend API Contract](Server-%26-APIs-Interactive-Artifacts-%E2%80%94-Frontend-API-Contract)
- [Google Drive file manager](Server-%26-APIs-Google-Drive-file-manager)
- [SharePoint & OneDrive file managers](Server-%26-APIs-SharePoint-%26-OneDrive-file-managers)
- [WhatsApp Integration Implementation Summary](Server-%26-APIs-WhatsApp-Integration-Implementation-Summary)
- [WhatsApp Integration for AI Parrot](Server-%26-APIs-WhatsApp-Integration-for-AI-Parrot)
- [P3 — parrot admin ui inventory (canvases / A2UI / infographic / builders)](Server-%26-APIs-P3-%E2%80%94-parrot-admin-ui-inventory-%28canvases-A2UI-infographic-builders%29)
- [Standalone HTML authentication SDK](Server-%26-APIs-Standalone-HTML-authentication-SDK)


## Integrations

41 page(s)

- [WhatsApp + AutonomousOrchestrator Integration](Integrations-WhatsApp-%2B-AutonomousOrchestrator-Integration)
- [Audio Form Voice Modes — Developer Guide](Integrations-Audio-Form-Voice-Modes-%E2%80%94-Developer-Guide)
- [Who owns an OAuth2 (3LO) credential](Integrations-Who-owns-an-OAuth2-%283LO%29-credential)
- [CommCenter — Bulk Notification Sender (FEAT 417)](Integrations-CommCenter-%E2%80%94-Bulk-Notification-Sender-%28FEAT-417%29)
- [FormDesigner → MS Teams: Adaptive Card renderer and bot submit path (FEAT 551)](Integrations-FormDesigner-%E2%86%92-MS-Teams-Adaptive-Card-renderer-and-bot-submit-path-%28FEAT-551%29)
- [GitHub reviewer](Integrations-GitHub-reviewer)
- [Google OAuth 2.0 — AI Parrot Integration](Integrations-Google-OAuth-2.0-%E2%80%94-AI-Parrot-Integration)
- [Fireflies Agent Examples](Integrations-Fireflies-Agent-Examples)
- [HITL Audit and Lifecycle Events](Integrations-HITL-Audit-and-Lifecycle-Events)
- [HITL Tool Call Confirmation (FEAT 235)](Integrations-HITL-Tool-Call-Confirmation-%28FEAT-235%29)
- [HITL decision comments (FEAT 996)](Integrations-HITL-decision-comments-%28FEAT-996%29)
- [Teams HITL Channel Setup Guide (FEAT 205)](Integrations-Teams-HITL-Channel-Setup-Guide-%28FEAT-205%29)
- [HITL Tier Callbacks and Requester Confirmation (FEAT 940)](Integrations-HITL-Tier-Callbacks-and-Requester-Confirmation-%28FEAT-940%29)
- [JiraSpecialist Prompt Layer Stack](Integrations-JiraSpecialist-Prompt-Layer-Stack)
- [JiraSpecialist — Daily Standup Lanes](Integrations-JiraSpecialist-%E2%80%94-Daily-Standup-Lanes)
- [Jira Transition Actions — Activating `TRIGGER_AGENT` Dispatch](Integrations-Jira-Transition-Actions-%E2%80%94-Activating-%60TRIGGER_AGENT%60-Dispatch)
- [Jupyter Output Mode Documentation](Integrations-Jupyter-Output-Mode-Documentation)
- [Knowledge upload from chat (FEAT 647)](Integrations-Knowledge-upload-from-chat-%28FEAT-647%29)
- [LiveAvatar over your own LiveKit (Cloud or self hosted)](Integrations-LiveAvatar-over-your-own-LiveKit-%28Cloud-or-self-hosted%29)
- [Matrix Bridges for the AI Parrot Swarm (FEAT 463)](Integrations-Matrix-Bridges-for-the-AI-Parrot-Swarm-%28FEAT-463%29)
- [Matrix Clients for the AI Parrot Swarm (FEAT 463)](Integrations-Matrix-Clients-for-the-AI-Parrot-Swarm-%28FEAT-463%29)
- [Migration Guide: FEAT 202 — ai parrot integrations](Integrations-Migration-Guide-FEAT-202-%E2%80%94-ai-parrot-integrations)
- [Connections on Microsoft Teams](Integrations-Connections-on-Microsoft-Teams)
- [MS Teams Toolkit for AI Parrot](Integrations-MS-Teams-Toolkit-for-AI-Parrot)
- [Configure a Git agent for several repositories](Integrations-Configure-a-Git-agent-for-several-repositories)
- [Nova Sonic Voice Protocol Reference](Integrations-Nova-Sonic-Voice-Protocol-Reference)
- [Office 365 OAuth 2.0 (Delegated) — AI Parrot Integration](Integrations-Office-365-OAuth-2.0-%28Delegated%29-%E2%80%94-AI-Parrot-Integration)
- [PR Review Command — Setup Guide](Integrations-PR-Review-Command-%E2%80%94-Setup-Guide)
- [Queued chat commands](Integrations-Queued-chat-commands)
- [Runbook — the `issues` namespace (Jira ticket corpus)](Integrations-Runbook-%E2%80%94-the-%60issues%60-namespace-%28Jira-ticket-corpus%29)
- [Dev loop kick off from Slack (FEAT 555)](Integrations-Dev-loop-kick-off-from-Slack-%28FEAT-555%29)
- [Telegram Auth Open Mode (webview | browser)](Integrations-Telegram-Auth-Open-Mode-%28webview-browser%29)
- [Telegram connections](Integrations-Telegram-connections)
- [Telegram Bot Integration Guide](Integrations-Telegram-Bot-Integration-Guide)
- [FEAT 536 — VoiceBot Nova Dual Output + LiveAvatar: Real Live Operational Acceptance](Integrations-FEAT-536-%E2%80%94-VoiceBot-Nova-Dual-Output-%2B-LiveAvatar-Real-Live-Operational-Acceptance)
- [FEAT 537 — Nova VoiceBot avatar broadcast: operational acceptance](Integrations-FEAT-537-%E2%80%94-Nova-VoiceBot-avatar-broadcast-operational-acceptance)
- [FEAT 537 — Nova PCM → LiveAvatar LITE → LiveKit multi subscriber live gate](Integrations-FEAT-537-%E2%80%94-Nova-PCM-%E2%86%92-LiveAvatar-LITE-%E2%86%92-LiveKit-multi-subscriber-live-gate)
- [speech_report TTS backends](Integrations-speech_report-TTS-backends)
- [Nova VoiceBot avatar broadcast for multiple browsers (FEAT 537)](Integrations-Nova-VoiceBot-avatar-broadcast-for-multiple-browsers-%28FEAT-537%29)
- [🦜 AI Parrot Voice Chat](Integrations-%F0%9F%A6%9C-AI-Parrot-Voice-Chat)
- [WhisperX Setup Guide for AI Parrot](Integrations-WhisperX-Setup-Guide-for-AI-Parrot)


## Outputs & A2UI

31 page(s)

- [Catalog driven A2UI Authoring Skill](Outputs-%26-A2UI-Catalog-driven-A2UI-Authoring-Skill)
- [A2UI Linked Surfaces (FEAT 598)](Outputs-%26-A2UI-A2UI-Linked-Surfaces-%28FEAT-598%29)
- [A2UI catalog — System A variants and the interaction vocabulary (FEAT 950)](Outputs-%26-A2UI-A2UI-catalog-%E2%80%94-System-A-variants-and-the-interaction-vocabulary-%28FEAT-950%29)
- [A2UI v1.0 Wire (FEAT 470)](Outputs-%26-A2UI-A2UI-v1.0-Wire-%28FEAT-470%29)
- [=== D3.js ===](Outputs-%26-A2UI-%3D%3D%3D-D3.js-%3D%3D%3D)
- [Backend HTML Design System (FEAT 493)](Outputs-%26-A2UI-Backend-HTML-Design-System-%28FEAT-493%29)
- [FEAT 488](Outputs-%26-A2UI-FEAT-488)
- [FormDesigner Audio Renderer](Outputs-%26-A2UI-FormDesigner-Audio-Renderer)
- [Form Designer — Autonomous FormSchema Persistence (Standalone Forms)](Outputs-%26-A2UI-Form-Designer-%E2%80%94-Autonomous-FormSchema-Persistence-%28Standalone-Forms%29)
- [Form Designer — Conditional Sections: Pre/Post Dependencies](Outputs-%26-A2UI-Form-Designer-%E2%80%94-Conditional-Sections-Pre-Post-Dependencies)
- [FileEnvelope photo_uuid](Outputs-%26-A2UI-FileEnvelope-photo_uuid)
- [FormBuilder — LLM answer plausibility enforcement](Outputs-%26-A2UI-FormBuilder-%E2%80%94-LLM-answer-plausibility-enforcement)
- [FormDesigner — orphan upload cleanup (FEAT 731)](Outputs-%26-A2UI-FormDesigner-%E2%80%94-orphan-upload-cleanup-%28FEAT-731%29)
- [FormDesigner — public response controls](Outputs-%26-A2UI-FormDesigner-%E2%80%94-public-response-controls)
- [Form Designer — Relational Fields](Outputs-%26-A2UI-Form-Designer-%E2%80%94-Relational-Fields)
- [Serving FormDesigner forms from a Teams agent](Outputs-%26-A2UI-Serving-FormDesigner-forms-from-a-Teams-agent)
- [Form Designer — Unknown Field Capture Policy for Form Submissions](Outputs-%26-A2UI-Form-Designer-%E2%80%94-Unknown-Field-Capture-Policy-for-Form-Submissions)
- [FormDesigner — validation audit trail](Outputs-%26-A2UI-FormDesigner-%E2%80%94-validation-audit-trail)
- [Infographic Recipes (FEAT 324)](Outputs-%26-A2UI-Infographic-Recipes-%28FEAT-324%29)
- [Inline A2UI Component Routing (FEAT 755)](Outputs-%26-A2UI-Inline-A2UI-Component-Routing-%28FEAT-755%29)
- [Metric Definition Registry (FEAT 756)](Outputs-%26-A2UI-Metric-Definition-Registry-%28FEAT-756%29)
- [Smart OutputFormatter Documentation](Outputs-%26-A2UI-Smart-OutputFormatter-Documentation)
- [N4 — navigator api backend inventory (dashboards / widgets / templates / modules / programs)](Outputs-%26-A2UI-N4-%E2%80%94-navigator-api-backend-inventory-%28dashboards-widgets-templates-modules-programs%29)
- [P1 — ai parrot HTTP/WS endpoint inventory (report builder lens)](Outputs-%26-A2UI-P1-%E2%80%94-ai-parrot-HTTP-WS-endpoint-inventory-%28report-builder-lens%29)
- [P2 — ai parrot (Python) UI components, models, renderers, persistence — inventory for a REPORT BUILDER](Outputs-%26-A2UI-P2-%E2%80%94-ai-parrot-%28Python%29-UI-components%2C-models%2C-renderers%2C-persistence-%E2%80%94-inventory-for-a-REPORT-BUILDER)
- [P4 — ai parrot prior art for a Report Builder (SDD inventory)](Outputs-%26-A2UI-P4-%E2%80%94-ai-parrot-prior-art-for-a-Report-Builder-%28SDD-inventory%29)
- [ai parrot server — Admin / Bots / Studio / misc endpoint inventory](Outputs-%26-A2UI-ai-parrot-server-%E2%80%94-Admin-Bots-Studio-misc-endpoint-inventory)
- [P1 — ai parrot HTTP/WS endpoint inventory (report builder lens) ( core)](Outputs-%26-A2UI-P1-%E2%80%94-ai-parrot-HTTP-WS-endpoint-inventory-%28report-builder-lens%29-%28-core%29)
- [parrot formdesigner — HTTP/WS endpoint inventory](Outputs-%26-A2UI-parrot-formdesigner-%E2%80%94-HTTP-WS-endpoint-inventory)
- [Report Builder — ai parrot inventory and analysis](Outputs-%26-A2UI-Report-Builder-%E2%80%94-ai-parrot-inventory-and-analysis)
- [WeasyPrint 69.0 CSS Support — Empirical Findings](Outputs-%26-A2UI-WeasyPrint-69.0-CSS-Support-%E2%80%94-Empirical-Findings)


## Prompts

5 page(s)

- [Identity Capability User Guide](Prompts-Identity-Capability-User-Guide)
- [Layers Reference](Prompts-Layers-Reference)
- [Output Language (FEAT 638)](Prompts-Output-Language-%28FEAT-638%29)
- [PromptBuilder — User Modifiable Variables](Prompts-PromptBuilder-%E2%80%94-User-Modifiable-Variables)
- [PromptBuilder User Guide](Prompts-PromptBuilder-User-Guide)


## Security

8 page(s)

- [Delegated OAuth2 connections](Security-Delegated-OAuth2-connections)
- [Delegated OAuth2 connections on the web channel — deployment recipe and live harness](Security-Delegated-OAuth2-connections-on-the-web-channel-%E2%80%94-deployment-recipe-and-live-harness)
- [Deterministic Groundedness Scoring](Security-Deterministic-Groundedness-Scoring)
- [ONNX Backend for the Prompt Injection Guardrail (FEAT 439)](Security-ONNX-Backend-for-the-Prompt-Injection-Guardrail-%28FEAT-439%29)
- [PBAC Guardrails — Policy Driven Tool Call Denial (FEAT 406)](Security-PBAC-Guardrails-%E2%80%94-Policy-Driven-Tool-Call-Denial-%28FEAT-406%29)
- [SecurityAdvisor — SOC2 Oriented Read Only Advisory Agent](Security-SecurityAdvisor-%E2%80%94-SOC2-Oriented-Read-Only-Advisory-Agent)
- [Session userdata](Security-Session-userdata)
- [User Profile Management](Security-User-Profile-Management)


## Operations

11 page(s)

- [AI Parrot MCP Server AWS Deployment Guide](Operations-AI-Parrot-MCP-Server-AWS-Deployment-Guide)
- [Bot Cleanup Lifecycle](Operations-Bot-Cleanup-Lifecycle)
- [Business Automation — Operator Runbook](Operations-Business-Automation-%E2%80%94-Operator-Runbook)
- [`parrot login` and connections](Operations-%60parrot-login%60-and-connections)
- [CompanyInfoToolkit](Operations-CompanyInfoToolkit)
- [Per component and per agent LLM defaults (FEAT 796, FEAT 882)](Operations-Per-component-and-per-agent-LLM-defaults-%28FEAT-796%2C-FEAT-882%29)
- [Answer Accuracy Metrics for the Evaluation Harness (FEAT 652)](Operations-Answer-Accuracy-Metrics-for-the-Evaluation-Harness-%28FEAT-652%29)
- [Infographic CSP and Signed URLs — Operations Guide](Operations-Infographic-CSP-and-Signed-URLs-%E2%80%94-Operations-Guide)
- [Global install: the parrot managed runtime (reference)](Operations-Global-install-the-parrot-managed-runtime-%28reference%29)
- [Runbook — the Fireflies Meeting Registry](Operations-Runbook-%E2%80%94-the-Fireflies-Meeting-Registry)
- [Wiki standup briefs — runbook](Operations-Wiki-standup-briefs-%E2%80%94-runbook)


## Migration

13 page(s)

- [`parrot.finance` — the finance satellite](Migration-%60parrot.finance%60-%E2%80%94-the-finance-satellite)
- [Migration — FEAT 201: ai parrot embeddings](Migration-Migration-%E2%80%94-FEAT-201-ai-parrot-embeddings)
- [Migration — FEAT 203: ai parrot server](Migration-Migration-%E2%80%94-FEAT-203-ai-parrot-server)
- [FEAT 223 — Structured Artifact Contract: Migration Guide](Migration-FEAT-223-%E2%80%94-Structured-Artifact-Contract-Migration-Guide)
- [FEAT 273 — Legacy output mode deprecations → A2UI](Migration-FEAT-273-%E2%80%94-Legacy-output-mode-deprecations-%E2%86%92-A2UI)
- [Migration — FEAT 315: Unified NovaClient for all Amazon Nova models](Migration-Migration-%E2%80%94-FEAT-315-Unified-NovaClient-for-all-Amazon-Nova-models)
- [Migration — FEAT 421: Client declared tenant in the forms URL](Migration-Migration-%E2%80%94-FEAT-421-Client-declared-tenant-in-the-forms-URL)
- [Migration — FEAT 446: SaaS Auth Hardening (S0 of Parrot Research Cloud)](Migration-Migration-%E2%80%94-FEAT-446-SaaS-Auth-Hardening-%28S0-of-Parrot-Research-Cloud%29)
- [Migration — FEAT 473: A2UI v1.0 for STRUCTURED_CHART / STRUCTURED_TABLE / STRUCTURED_MAP](Migration-Migration-%E2%80%94-FEAT-473-A2UI-v1.0-for-STRUCTURED_CHART-STRUCTURED_TABLE-STRUCTURED_MAP)
- [Migration — FEAT 523: PEP 420 LLM Client Extraction](Migration-Migration-%E2%80%94-FEAT-523-PEP-420-LLM-Client-Extraction)
- [FEAT 999 session userdata migration](Migration-FEAT-999-session-userdata-migration)
- [Gemini 2.5 retirement (FEAT 798)](Migration-Gemini-2.5-retirement-%28FEAT-798%29)
- [Migration — FEAT 564: Reliable video reels with Gemini Omni and Veo 3.1](Migration-Migration-%E2%80%94-FEAT-564-Reliable-video-reels-with-Gemini-Omni-and-Veo-3.1)


## SDD Tooling

28 page(s)

- [Antigravity coder seats](SDD-Tooling-Antigravity-coder-seats)
- [Native Claude sandbox for SDD sessions (FEAT 768)](SDD-Tooling-Native-Claude-sandbox-for-SDD-sessions-%28FEAT-768%29)
- [Complementary (collaborative) research partner (FEAT 482)](SDD-Tooling-Complementary-%28collaborative%29-research-partner-%28FEAT-482%29)
- [Dev flow per seat LLM configuration (`DevFlowModelPlan`)](SDD-Tooling-Dev-flow-per-seat-LLM-configuration-%28%60DevFlowModelPlan%60%29)
- [Dev loop `nova` backend (AWS Bedrock)](SDD-Tooling-Dev-loop-%60nova%60-backend-%28AWS-Bedrock%29)
- [sdd worker as orchestrator of parallel sdd coder seats (FEAT 549)](SDD-Tooling-sdd-worker-as-orchestrator-of-parallel-sdd-coder-seats-%28FEAT-549%29)
- [SDD compaction capability record](SDD-Tooling-SDD-compaction-capability-record)
- [SDD execution optimization — operation and rollout](SDD-Tooling-SDD-execution-optimization-%E2%80%94-operation-and-rollout)
- [Proposals to Reduce SDD Execution Time](SDD-Tooling-Proposals-to-Reduce-SDD-Execution-Time)
- [Dev flow / dev loop telemetry accounting](SDD-Tooling-Dev-flow-dev-loop-telemetry-accounting)
- [Language Agnostic Validation Runners (FEAT 709)](SDD-Tooling-Language-Agnostic-Validation-Runners-%28FEAT-709%29)
- [Spec Driven Development in Google Gemini / Antigravity CLI](SDD-Tooling-Spec-Driven-Development-in-Google-Gemini-Antigravity-CLI)
- [Guide to using the SDD slash commands](SDD-Tooling-Guide-to-using-the-SDD-slash-commands)
- [AI Parrot Spec Driven Development (SDD) Platform](SDD-Tooling-AI-Parrot-Spec-Driven-Development-%28SDD%29-Platform)
- [SDD on Google Antigravity (agy)](SDD-Tooling-SDD-on-Google-Antigravity-%28agy%29)
- [`/sdd done` closeout hooks](SDD-Tooling-%60-sdd-done%60-closeout-hooks)
- [Decision Audit (FEAT 784)](SDD-Tooling-Decision-Audit-%28FEAT-784%29)
- [Delegated fix lane](SDD-Tooling-Delegated-fix-lane)
- [SDD experience memory](SDD-Tooling-SDD-experience-memory)
- [SDD Expert Consult](SDD-Tooling-SDD-Expert-Consult)
- [Ledger issue and fix group identifiers](SDD-Tooling-Ledger-issue-and-fix-group-identifiers)
- [Ledger Jira sync (FEAT 986)](SDD-Tooling-Ledger-Jira-sync-%28FEAT-986%29)
- [Ledger outbox (FEAT 758)](SDD-Tooling-Ledger-outbox-%28FEAT-758%29)
- [FEAT 580 LSP Pilot — Live Evaluation Results](SDD-Tooling-FEAT-580-LSP-Pilot-%E2%80%94-Live-Evaluation-Results)
- [SDD LSP research pilot (FEAT 580)](SDD-Tooling-SDD-LSP-research-pilot-%28FEAT-580%29)
- [Necessity Ladder (FEAT 908)](SDD-Tooling-Necessity-Ladder-%28FEAT-908%29)
- [Procedure Graph](SDD-Tooling-Procedure-Graph)
- [Test selection in the SDD flow — the Validation Contract (FEAT 699)](SDD-Tooling-Test-selection-in-the-SDD-flow-%E2%80%94-the-Validation-Contract-%28FEAT-699%29)


## LLM Wiki

8 page(s)

- [wikitoolkit Cheatsheet](LLM-Wiki-wikitoolkit-Cheatsheet)
- [wikitoolkit inbox](LLM-Wiki-wikitoolkit-inbox)
- [wikitoolkit lint](LLM-Wiki-wikitoolkit-lint)
- [LLM Wiki — an agent maintained knowledge repository](LLM-Wiki-LLM-Wiki-%E2%80%94-an-agent-maintained-knowledge-repository)
- [Schema Plane — Operator Guide (FEAT 600)](LLM-Wiki-Schema-Plane-%E2%80%94-Operator-Guide-%28FEAT-600%29)
- [SQLite concurrency for wiki and ledger](LLM-Wiki-SQLite-concurrency-for-wiki-and-ledger)
- [wikitoolkit standup](LLM-Wiki-wikitoolkit-standup)
- [WikiToolkit as Claude Code infrastructure](LLM-Wiki-WikiToolkit-as-Claude-Code-infrastructure)


## Deployment

1 page(s)

- [PostgreSQL database migrations](Deployment-PostgreSQL-database-migrations)


## Decisions

10 page(s)

- [Authentication uses Navigator Auth](Decisions-Authentication-uses-Navigator-Auth)
- [AbstractClient base changes require a decision](Decisions-AbstractClient-base-changes-require-a-decision)
- [Clients are memory less](Decisions-Clients-are-memory-less)
- [Configuration uses NavConfig](Decisions-Configuration-uses-NavConfig)
- [Graph backends — retire ArangoDB for PostgreSQL + SurrealDB](Decisions-Graph-backends-%E2%80%94-retire-ArangoDB-for-PostgreSQL-%2B-SurrealDB)
- [Conversation history has one writer](Decisions-Conversation-history-has-one-writer)
- [HTTP stack uses aiohttp](Decisions-HTTP-stack-uses-aiohttp)
- [LangChain is not part of the stack](Decisions-LangChain-is-not-part-of-the-stack)
- [Async code remains non blocking](Decisions-Async-code-remains-non-blocking)
- [Concrete tools live in ai parrot tools](Decisions-Concrete-tools-live-in-ai-parrot-tools)


## API Reference

3499 page(s)

- [API Reference](API-Reference)

