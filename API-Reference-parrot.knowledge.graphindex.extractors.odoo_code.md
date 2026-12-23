# parrot.knowledge.graphindex.extractors.odoo_code

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/knowledge/graphindex/extractors/odoo_code.py)

Odoo-aware code extractor for GraphIndex (FEAT-240).

Subclasses CodeExtractor to capture Odoo model semantics — ``_name`` /
``_inherit`` / ``_inherits``, ``fields.*`` declarations and ``@api.*``
decorators — emitting ``EXTENDS`` edges to canonical model nodes.

All Odoo specifics live in ``domain_tags``; the only schema-level addition
is ``EdgeKind.EXTENDS`` (added by TASK-1571).  Non-Odoo classes fall back
transparently to the base ``CodeExtractor``.

## Class `OdooCodeExtractor`

Extract Odoo model structure on top of the generic code extractor.

Only ``_extract_class`` is overridden.  Non-Odoo classes delegate to the
base implementation, so mixing Odoo and plain Python in one repository is
transparent.

Emitted node types (in ``domain_tags["symbol_type"]``):
- ``odoo_model_class`` — the concrete Python class in the file
- ``odoo_model`` — canonical model node with synthetic ``source_uri``
- ``odoo_field`` — ``fields.X(...)`` declarations inside the class
- ``function`` — regular methods (unchanged from base); decorated ones
  carry ``domain_tags["decorators"]`` with ``@api.*`` metadata

Emitted edge kinds beyond the base extractor:
- ``EdgeKind.DEFINES`` — class → canonical model (when ``_name`` present)
- ``EdgeKind.EXTENDS`` — class → canonical model (for each ``_inherit`` /
  ``_inherits`` name that differs from ``_name``)
