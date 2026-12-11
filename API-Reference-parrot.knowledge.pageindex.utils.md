# parrot.knowledge.pageindex.utils

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/knowledge/pageindex/utils.py)

Pure utility functions for PageIndex — no LLM dependency.

## Class `ConfigLoader`

Load PageIndex configuration from YAML with user overrides.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `default_path` | `Optional[str]` | `None` |  |

### Method `ConfigLoader.load`

Merge user options with defaults.

`load(user_opt: dict | config | None = None) -> config`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `user_opt` | `dict \| config \| None` | `None` |  |

Returns: `config`

## Function `add_node_text`

Add page text to tree nodes based on start/end indices.

`add_node_text(node: Any, pdf_pages: list[tuple[str, int]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `Any` |  |  |
| `pdf_pages` | `list[tuple[str, int]]` |  |  |

## Function `add_node_text_with_labels`

Add page text with physical_index tags to tree nodes.

`add_node_text_with_labels(node: Any, pdf_pages: list[tuple[str, int]]) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `node` | `Any` |  |  |
| `pdf_pages` | `list[tuple[str, int]]` |  |  |

## Function `add_page_offset_to_toc_json`

Apply page offset to convert page numbers to physical indices.

`add_page_offset_to_toc_json(data: list[dict], offset: int) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `list[dict]` |  |  |
| `offset` | `int` |  |  |

Returns: `list[dict]`

## Function `add_preface_if_needed`

Add a preface node if the document starts after page 1.

`add_preface_if_needed(data: list[dict]) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `list[dict]` |  |  |

Returns: `list[dict]`

## Function `calculate_page_offset`

Calculate the most common difference between physical and page indices.

`calculate_page_offset(pairs: list[dict]) -> Optional[int]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pairs` | `list[dict]` |  |  |

Returns: `Optional[int]`

## Function `clean_structure_post`

Remove page_number, start_index, end_index from structure.

`clean_structure_post(data: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |

Returns: `Any`

## Function `convert_page_to_int`

Convert page string values to integers.

`convert_page_to_int(data: list[dict]) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `list[dict]` |  |  |

Returns: `list[dict]`

## Function `convert_physical_index_to_int`

Convert '<physical_index_X>' strings to integers.

`convert_physical_index_to_int(data: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |

Returns: `Any`

## Function `count_tokens`

Count tokens using tiktoken (approximation for non-OpenAI models).

`count_tokens(text: str, model: str = 'gpt-4o') -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  | The text to measure. |
| `model` | `str` | `'gpt-4o'` | Model whose encoding to use. |

Returns: `int` — The token count, or a character-based estimate when tiktoken cannot load an encoding.

## Function `create_clean_structure_for_description`

Create a clean structure without text for description generation.

`create_clean_structure_for_description(structure: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `Any` |  |  |

Returns: `Any`

## Function `extract_json`

Extract JSON from an LLM reply.

Valid JSON parses unchanged. Otherwise a ```json fence is taken from
anywhere in the reply, ``None`` and trailing commas are repaired outside
quoted strings only, and raw newlines or tabs inside strings are accepted.

`extract_json(content: str) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `content` | `str` |  | Raw LLM response text. |

Returns: `Any` — The parsed value, or ``{}`` when the text cannot be parsed.

## Function `extract_matching_page_pairs`

Find matching title pairs between TOC pages and physical indices.

`extract_matching_page_pairs(toc_page: list[dict], toc_physical_index: list[dict], start_page_index: int) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toc_page` | `list[dict]` |  |  |
| `toc_physical_index` | `list[dict]` |  |  |
| `start_page_index` | `int` |  |  |

Returns: `list[dict]`

## Function `find_node_by_id`

Find a node by its node_id in the tree.

`find_node_by_id(data: Any, node_id: str) -> Optional[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |
| `node_id` | `str` |  |  |

Returns: `Optional[dict]`

## Function `format_structure`

Recursively format tree nodes with ordered keys.

`format_structure(structure: Any, order: Optional[list[str]] = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `Any` |  |  |
| `order` | `Optional[list[str]]` | `None` |  |

Returns: `Any`

## Function `get_encoder`

Return a tiktoken encoder for *model*, or ``None`` if unavailable.

tiktoken downloads its BPE file on first use, so an offline or
proxy-restricted host raises here. Callers must treat ``None`` as "count
approximately" rather than propagating: a token *estimate* is never worth
failing a document parse over.

`get_encoder(model: str = 'gpt-4o') -> Any | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model` | `str` | `'gpt-4o'` | Model name whose encoding is wanted. |

Returns: `Any | None` — A tiktoken ``Encoding``, or ``None`` when none could be loaded.

## Function `get_first_start_page_from_text`

Extract first start_index page number from tagged text.

`get_first_start_page_from_text(text: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `int`

## Function `get_json_content`

Strip ```json fences from a string.

`get_json_content(response: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `response` | `str` |  |  |

Returns: `str`

## Function `get_last_start_page_from_text`

Extract last start_index page number from tagged text.

`get_last_start_page_from_text(text: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `int`

## Function `get_leaf_nodes`

Get all leaf nodes (nodes without children).

`get_leaf_nodes(structure: Any) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `Any` |  |  |

Returns: `list[dict]`

## Function `get_nodes`

Flatten a tree into a list of nodes (without children).

`get_nodes(structure: Any) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `Any` |  |  |

Returns: `list[dict]`

## Function `get_number_of_pages`

Get the number of pages in a PDF.

`get_number_of_pages(pdf_path: str) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_path` | `str` |  |  |

Returns: `int`

## Function `get_page_tokens`

Extract page text and token counts from a PDF.

`get_page_tokens(pdf_path: str | BytesIO, model: str = 'gpt-4o', pdf_parser: str = 'PyMuPDF') -> list[tuple[str, int]]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_path` | `str \| BytesIO` |  |  |
| `model` | `str` | `'gpt-4o'` |  |
| `pdf_parser` | `str` | `'PyMuPDF'` |  |

Returns: `list[tuple[str, int]]`

## Function `get_pdf_name`

Extract a human-readable name from a PDF path or stream.

`get_pdf_name(pdf_path: str | BytesIO) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_path` | `str \| BytesIO` |  |  |

Returns: `str`

## Function `get_pdf_title`

Get the title from PDF metadata.

`get_pdf_title(pdf_path: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_path` | `str` |  |  |

Returns: `str`

## Function `get_text_of_pages`

Get text from specific pages of a PDF.

`get_text_of_pages(pdf_path: str, start_page: int, end_page: int, tag: bool = True) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_path` | `str` |  |  |
| `start_page` | `int` |  |  |
| `end_page` | `int` |  |  |
| `tag` | `bool` | `True` |  |

Returns: `str`

## Function `get_text_of_pdf_pages`

Get concatenated text from a page list (1-indexed).

`get_text_of_pdf_pages(pdf_pages: list[tuple[str, int]], start_page: int, end_page: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_pages` | `list[tuple[str, int]]` |  |  |
| `start_page` | `int` |  |  |
| `end_page` | `int` |  |  |

Returns: `str`

## Function `get_text_of_pdf_pages_with_labels`

Get concatenated text with physical_index tags.

`get_text_of_pdf_pages_with_labels(pdf_pages: list[tuple[str, int]], start_page: int, end_page: int) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `pdf_pages` | `list[tuple[str, int]]` |  |  |
| `start_page` | `int` |  |  |
| `end_page` | `int` |  |  |

Returns: `str`

## Function `is_leaf_node`

Check if a node with given node_id is a leaf.

`is_leaf_node(data: Any, node_id: str) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |
| `node_id` | `str` |  |  |

Returns: `bool`

## Function `list_to_tree`

Convert a flat TOC list into a hierarchical tree.

`list_to_tree(data: list[dict]) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `list[dict]` |  |  |

Returns: `list[dict]`

## Attribute `logger`

## Function `page_list_to_group_text`

Split page contents into groups respecting token limits.

`page_list_to_group_text(page_contents: list[str], token_lengths: list[int], max_tokens: int = 20000, overlap_page: int = 1) -> list[str]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `page_contents` | `list[str]` |  |  |
| `token_lengths` | `list[int]` |  |  |
| `max_tokens` | `int` | `20000` |  |
| `overlap_page` | `int` | `1` |  |

Returns: `list[str]`

## Function `post_processing`

Convert flat TOC list to tree with start/end indices.

`post_processing(structure: list[dict], end_physical_index: int) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `list[dict]` |  |  |
| `end_physical_index` | `int` |  |  |

Returns: `list[dict]`

## Function `print_toc`

Print a tree structure as indented text.

`print_toc(tree: list[dict], indent: int = 0) -> None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `tree` | `list[dict]` |  |  |
| `indent` | `int` | `0` |  |

## Alias `pymupdf`

Re-exported from [`parrot.knowledge.pageindex._pymupdf.pymupdf`](API-Reference-parrot.knowledge.pageindex._pymupdf).

## Function `remove_fields`

Remove specified fields from a nested structure.

`remove_fields(data: Any, fields: list[str] | None = None) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |
| `fields` | `list[str] \| None` | `None` |  |

Returns: `Any`

## Function `remove_first_physical_index_section`

Remove first physical_index tagged section from text.

`remove_first_physical_index_section(text: str) -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `str` |  |  |

Returns: `str`

## Function `remove_page_number`

Remove page_number field from all nodes.

`remove_page_number(data: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |

Returns: `Any`

## Function `remove_structure_text`

Remove 'text' field from all nodes in the tree.

`remove_structure_text(data: Any) -> Any`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |

Returns: `Any`

## Function `reorder_dict`

Reorder dictionary keys.

`reorder_dict(data: dict, key_order: list[str]) -> dict`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `dict` |  |  |
| `key_order` | `list[str]` |  |  |

Returns: `dict`

## Function `sanitize_filename`

Replace filesystem-unsafe characters.

`sanitize_filename(filename: str, replacement: str = '-') -> str`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `filename` | `str` |  |  |
| `replacement` | `str` | `'-'` |  |

Returns: `str`

## Function `structure_to_list`

Flatten a tree into a list preserving parent nodes.

`structure_to_list(structure: Any) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `structure` | `Any` |  |  |

Returns: `list[dict]`

## Function `validate_and_truncate_physical_indices`

Remove physical indices exceeding actual document length.

`validate_and_truncate_physical_indices(toc_with_page_number: list[dict], page_list_length: int, start_index: int = 1) -> list[dict]`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `toc_with_page_number` | `list[dict]` |  |  |
| `page_list_length` | `int` |  |  |
| `start_index` | `int` | `1` |  |

Returns: `list[dict]`

## Function `write_node_id`

Assign sequential node_id values to a tree structure.

`write_node_id(data: Any, node_id: int = 0) -> int`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `data` | `Any` |  |  |
| `node_id` | `int` | `0` |  |

Returns: `int`
