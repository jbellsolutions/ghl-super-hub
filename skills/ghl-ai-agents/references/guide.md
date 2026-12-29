# Operate HighLevel AI

Status: API operations and dashboard routes checked against a live trial sub-account
(read-only) on 29 Dec 2026; pricing from HighLevel's AI pricing articles the same day.
Sources: [AI product pricing](https://help.gohighlevel.com/support/solutions/articles/155000006652-ai-product-pricing),
[AI access by plan](https://help.gohighlevel.com/support/solutions/articles/155000008991-comparing-ai-access-across-highlevel-plans),
[AI tools overview](https://help.gohighlevel.com/support/solutions/articles/155000002166-ai-tools-in-highlevel),
[changelog](https://ideas.gohighlevel.com/announcements). Prices change: confirm in
the sub-account's AI Agents > AI Usage page before quoting.

## Map of the products

| Product | What it does | Dashboard (`ghl hub open KEY`) | API namespace |
| --- | --- | --- | --- |
| Ask AI | In-app copilot; can build AI Studio projects and Managed Agents from chat | `ask_ai` | none (dashboard only) |
| AI Studio (vibe builder) | Describe a website or app; it builds, previews and publishes. Has Connectors (your own MCP servers, Notion, GitHub ...) and a per-message model picker | `ai_studio` | `v3/clientportal-ai`, `v4/clientportal-ai` (`/ai-builder-api/...` projects, runs, plan/apply changes, publish) |
| Managed Agents | Natural-language autonomous CRM agents with triggers, data and actions; test with real records, then "Make it live" | `ai_agents` | `v4/agent-studio` (`/agent-studio/managed-agents`, builds, publish, execute) |
| Agent Studio | Flow-based agents, tools, routing, versions (being folded into Managed Agents) | `ai_agents` | `agent-studio`, `v3/agent-studio`, `v4/agent-studio` (`/agent-studio/agent`) |
| Voice AI | Inbound/outbound/widget phone agents | `voice_ai` | `v3/voice-ai` (agents, drafts, versions, actions, call logs, voices) |
| Conversation AI | SMS/chat/WhatsApp/social reply agents; Labs adds web search | `conversation_ai` | `conversation-ai`, `v3/conversation-ai` |
| Knowledge Base | Sources the agents answer from | `knowledge_base` | `knowledge-base`, `v3/knowledge-base` |
| Prompt optimizers | Scenario tests and prompt fixes for Conversation/Voice AI | inside each agent | `v3/performance-ai` (`/performance-ai/prompt-optimizer/...`) |
| Self Healing | Monitors Voice/Conversation agents, scores calls/chats, proposes tested fixes | AI Agents | `v3/self-healing` |
| Reviews AI | AI replies to reviews | `reputation` | `v3/reputation` (reviews, replies, review requests) |
| Content AI | Copy and images in builders | `content_ai` | none |
| Usage and logs | Spend per AI product, agent run logs | `ai_usage`, `agent_logs` | `v3/wallet` (agency wallet, usage records) |

## What is included and what is billed (as of 29 Dec 2026)

Two classes: **assistants** (build things for you) and **agents** (work on your
customers' behalf).

- Agency users on every agency plan ($97 Starter, $297 Unlimited, $497 Founder): Ask AI,
  AI Studio, Creator Studio and Content AI are included, subject to fair use. Builder
  helpers (Funnel/Website AI, Email AI, Calendar AI, Layout AI, Workflow AI Builder,
  Knowledge Base) are free for everyone.
- Sub-account users without an AI Employee plan: Ask AI, AI Studio and Content AI bill
  per use.
- Agents are never included in the agency plan: Conversation AI, Voice AI, Reviews AI,
  Managed Agents and the prompt optimizers are pay-per-use unless the sub-account has
  an AI Employee plan. Workflow AI actions are always pay-per-use ($0.01/execution list).
- AI Employee plans are priced per sub-account: Starter $20/mo (assistants only, and only
  sold with the $497 agency plan), Growth $50/mo (1,000 Conversation AI replies,
  100 Voice AI minutes, unlimited Reviews AI, 100 Managed Agent runs), Unlimited $97/mo
  (unlimited Conversation/Voice/Reviews AI under fair use, 2,500 Managed Agent runs).
- Pay-per-use reference points: Conversation AI bills model tokens (for example a small
  model such as GPT 5.4 Nano lists $0.20 in / $1.25 out per 1M tokens); Voice AI bills
  the voice engine ($0.045/min) plus the chosen model and voice, plus phone charges;
  Reviews AI $0.01 per AI reply sent; 100 free Conversation AI prompt-optimizer messages
  per sub-account per day. Google raised Gemini Flash rates from 1 Jan 2027.

Rule of thumb for an agency running its own sub-accounts: building with Ask AI and AI
Studio as an agency user costs nothing extra; running customer-facing agents at volume
is cheapest on AI Employee Unlimited, and light use is cheaper pay-per-use.

## Procedure

1. `ghl hub whoami`, then read state: `ghl hub call v4/agent-studio:list-managed-agents`,
   `v3/voice-ai:get-agents`, Conversation AI agent lists. A new sub-account may already
   hold a starter "AI Virtual Receptionist" Voice AI draft.
2. Write the agent's job, trigger, data it may read, actions it may take, hand-off rule
   and stop condition before building. Point it at a Knowledge Base, not a long prompt.
3. Build in draft (Managed Agent build API, Voice AI draft, or the dashboard / Ask AI).
4. Test: Managed Agents with a real appointment, form or message record; Voice AI with a
   test call; Conversation AI with the test chat or prompt optimizer scenarios.
5. Publish / make live only with the user's yes; then check AI Agents > Agent Logs and
   AI Usage after the first real runs, and set Self Healing monitoring if used.

Never connect a phone number, buy an AI Employee plan or enable Extra Usage without
explicit approval. A published agent talks to real customers.
