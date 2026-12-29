# Changelog

## 2.5.0 (29 Dec 2026)

HighLevel shipped a lot after LevelUp (Oct 2026). This release catches the hub up.

- API catalog re-pinned to GoHighLevel/highlevel-api-docs `be811b2` (29 Dec 2026):
  2,735 operations (was 1,203). New `v4/` namespace; `catalog.version_domain` handles any
  `vN` folder. New domains include v3/workflows (create, validate, publish, delete, logs),
  v3/projects, v3/ticketing, v3/self-healing, v3/performance-ai, v3/clientportal-ai
  (AI Studio builder), v3/events-management, v3/reputation, v3/social-listening,
  v3/wallet, notes, files, chat-widget, countdown-timer, and Managed Agents in
  v4/agent-studio.
- New skills: `ghl-ai-agents` (Ask AI, AI Studio, Managed Agents, Voice/Conversation AI,
  Knowledge Base, Self Healing, prompt optimizers, and what is included vs billed) and
  `ghl-projects` (projects, tasks, notes, Help desk). Eleven skills in total.
- `ghl-workflows` now uses the Workflows API first (Labs switch "Workflows API & MCP",
  403 WORKFLOW_API_NOT_ENABLED_FOR_LOCATION when off) with the builder as fallback.
- `ghl-api` documents v3/v4 Version headers, region-prefixed PITs (`pit-us-...`), the
  new scope families, per-location feature gates, and the official LeadConnector MCP
  server URLs.
- Dashboard deep links: added ask_ai, ai_studio (`/vibe`), ai_agents, ai_plugins,
  voice_ai, conversation_ai, knowledge_base, agent_templates, content_ai, agent_logs,
  ai_usage, client_portal_ai, labs, audit_logs, objects, whatsapp, import_data, scoring,
  external_tracking, billing. Fixed staff (`settings/users`), phone_numbers
  (`settings/phone_system`) and integrations (`settings/lc-integrations`) to the routes a
  live sub-account serves.
- Tests: v4 namespacing, region-prefixed token, AI/Labs pages.
- Live read-only checks on a trial sub-account: whoami OK with a `pit-us-` token; Voice AI
  agents, Managed Agents and reviews list OK; Workflows API returns the Labs gate; Projects
  returns 422 until Tasks Kanban is enabled; wallet is agency-level (404 on a location).

Not done: help-center archive is still 798 of 2,928 articles (Cloudflare challenge).
