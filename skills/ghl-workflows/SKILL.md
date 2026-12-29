---
name: ghl-workflows
description: Create, validate, publish, monitor and troubleshoot HighLevel workflows through the Workflows API (v3/v4 workflows), the official MCP workflow tools or the visual builder; enroll contacts through documented APIs.
---

# ghl-workflows

Read [workflow procedure](references/guide.md). Locate `ghl` with [installation](references/installation.md). Since Dec 2026 the Workflows API can create a workflow, read and replace its definition, validate a definition, change its status (publish/draft), delete it and read logs (`ghl hub operations --domain v3/workflows`). It is switched on per sub-account in Settings > Labs > "Workflows API & MCP"; without it calls fail with WORKFLOW_API_NOT_ENABLED_FOR_LOCATION. Always validate a definition before saving it, keep new workflows in draft, and publish only within the user's launch scope. Use the dashboard when the API is off or a step type is not in `step-types`. Preserve trigger filters, re-entry behavior, timezones, exit conditions, and branch semantics.
