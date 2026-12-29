---
name: ghl-api
description: Discover and execute documented HighLevel API operations (original, v3 and v4 namespaces), validate inputs, choose token scopes, and troubleshoot API failures through the hub CLI, hub MCP or the official LeadConnector MCP server.
---

# ghl-api

Locate `ghl` using [installation](references/installation.md). Read [API execution](references/guide.md). Operations are namespaced `DOMAIN`, `v3/DOMAIN` and `v4/DOMAIN`; prefer the newest namespace that has the operation and keep the Version header the catalog records. Private Integration Tokens may carry a region prefix (`pit-us-...`); treat the whole string as opaque. Search operations, inspect the schema and security schemes, prepare the exact request, then execute it if the user's task authorizes the action. A PIT or OAuth token cannot create unpublished API functionality. For multi-account OAuth/webhook design, consult the package's docs/INTEGRATIONS.md, located using installation.md.
