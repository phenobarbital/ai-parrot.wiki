# parrot.bots.document

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/bots/document.py)

DocumentAgent - Specialized agent for document processing without Langchain.

Migrated from NotebookAgent to use native Parrot architecture:
- Extends BasicAgent from parrot.bots.agent
- Uses AbstractTool-based tools (WordToMarkdownTool, GoogleVoiceTool, ExcelTool)
- Native conversation() and invoke() methods
- Async-first architecture
- Integrated with ToolManager

## Alias `AIMessage`

Re-exported from [`parrot.models.responses.AIMessage`](ref:parrot.models.responses).

## Alias `AbstractTool`

Re-exported from [`parrot.tools.abstract.AbstractTool`](ref:parrot.tools.abstract).

## Alias `AgentResponse`

Re-exported from [`parrot.models.responses.AgentResponse`](ref:parrot.models.responses).

## Alias `BASE_STATIC_URL`

Re-exported from [`parrot.conf.BASE_STATIC_URL`](ref:parrot.conf).

## Alias `BasicAgent`

Re-exported from [`parrot.bots.agent.BasicAgent`](ref:parrot.bots.agent).

## Attribute `DOCUMENT_AGENT_SYSTEM_PROMPT`

## Class `DocumentAgent`

A specialized agent for document processing - converting Word docs to Markdown,
analyzing content, processing Excel files, and generating narrated summaries.

This agent extends BasicAgent and integrates document-specific tools without
relying on Langchain dependencies.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `str` | `'Document Assistant'` | Agent name |
| `llm` | `Optional[str]` | `None` | LLM client to use (e.g., 'google', 'openai', 'anthropic') |
| `tools` | `List[AbstractTool]` | `None` | List of tools to use (will add document tools automatically) |
| `system_prompt` | `str` | `None` | Custom system prompt (uses default if None) |
| `document_url` | `Optional[str]` | `None` | Optional URL to a document to process |
| `**kwargs` |  | `{}` | Additional arguments for BasicAgent |

### Method `DocumentAgent.configure`

Configure the DocumentAgent with necessary setup.

`configure(app=None) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `app` |  | `None` | Optional aiohttp application for web integrations |

### Method `DocumentAgent.load_document`

Load a document from a URL using WordToMarkdownTool.

`load_document(url: str) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | `str` |  | URL of the Word document to load |

Returns: `Dict[str, Any]` — Dictionary with document content and metadata

### Method `DocumentAgent.generate_summary`

Generate a summary of the loaded document using the LLM.

`generate_summary(max_length: int = 500) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `max_length` | `int` | `500` | Maximum length hint for summary (not strict) |

Returns: `Dict[str, Any]` — Dictionary with summary text and success status

### Method `DocumentAgent.generate_audio`

Generate audio narration from text using GoogleVoiceTool.

`generate_audio(text: str, voice_gender: str = 'FEMALE', language_code: str = 'en-US') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | Text to convert to audio |
| `voice_gender` | `str` | `'FEMALE'` | Gender of the voice (MALE or FEMALE) |
| `language_code` | `str` | `'en-US'` | BCP-47 language code (e.g., 'en-US', 'es-ES') |

Returns: `Dict[str, Any]` — Dictionary with audio file information

### Method `DocumentAgent.process_document_workflow`

Run a complete document processing workflow:
1. Load and convert document
2. Generate a summary
3. Optionally create an audio narration

`process_document_workflow(document_url: str, generate_audio_summary: bool = True) -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `document_url` | `str` |  | URL to the Word document |
| `generate_audio_summary` | `bool` | `True` | Whether to generate audio narration |

Returns: `Dict[str, Any]` — Dictionary with document content, summary, and optional audio information

### Method `DocumentAgent.extract_filenames`

Extract filenames from agent response.

`extract_filenames(response: Union[AIMessage, AgentResponse]) -> Dict[str, Dict[str, Any]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `Union[AIMessage, AgentResponse]` |  | Agent response object |

Returns: `Dict[str, Dict[str, Any]]` — Dictionary mapping filenames to their metadata

### Method `DocumentAgent.analyze_document`

Analyze a document with specific analysis type.

`analyze_document(document_url: str, analysis_type: str = 'comprehensive') -> Dict[str, Any]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `document_url` | `str` |  | URL to the document |
| `analysis_type` | `str` | `'comprehensive'` | Type of analysis ('comprehensive', 'summary', 'key_points', 'themes') |

Returns: `Dict[str, Any]` — Analysis results

## Alias `ExcelTool`

Re-exported from [`parrot.tools.excel.ExcelTool`](ref:parrot.tools.excel).

## Attribute `FORMAT_INSTRUCTIONS`

## Alias `GoogleVoiceTool`

Re-exported from [`parrot.tools.gvoice.GoogleVoiceTool`](ref:parrot.tools.gvoice).

## Alias `MSWordTool`

Re-exported from [`parrot.tools.msword.MSWordTool`](ref:parrot.tools.msword).

## Alias `WordToMarkdownTool`

Re-exported from [`parrot.tools.msword.WordToMarkdownTool`](ref:parrot.tools.msword).
