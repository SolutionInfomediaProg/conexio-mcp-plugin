---
name: conexio-api
description: For developers - write or review code that calls the Conexio API (REST gateway to Acomba, Avantage, Sage 50 and other ERP and accounting systems) - authentication, filters, pagination, creating entities, and what each system supports field by field. Use when the code in the project calls Conexio (formerly ERPConnector), when the user asks how to read or create a customer, invoice, product or order through the Conexio API, or asks whether an ERP supports an entity or a field.
---

# Code against the Conexio API

The facts come from the `conexio-kb` MCP server (public documentation, no sign-in). Never write an endpoint, a
property or an ERP field from memory.

1. "How do I do X" (authentication, filters, pagination, creating an entity, troubleshooting): call
   `get_answer_context` first. Articles cite their `source_url`: give it in the answer and in a code comment where it
   helps.
2. "Does system Y support entity or field Z": call `check_field_support`, `get_entity_capabilities` or
   `find_sdks_supporting`. The matrix is the authority and cites the SDK version and date. Start with `list_sdks` if
   the system name is unclear.
3. If the matrix answers `unknown`, or no article covers the question: say so, and mark any assumption as an
   assumption in the code. Do not fill the gap.
4. Secrets: an API key never goes in source code or in the conversation. Read it from the environment or from a secret
   store, and say where the user creates it (the Conexio portal, API access keys).
5. To check an answer against live data, and only if the user has signed in to the `conexio` MCP server: read with
   `conexio_query_records`. Use a test company, not production data, unless the user says otherwise. Any write there
   goes through a preview and the user's explicit yes.

Keep the identifiers apart: licence code, customer code, company code and connection code are different things; use
the name the documentation uses.
