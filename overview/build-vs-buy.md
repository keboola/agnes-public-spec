# Build vs buy: what matching Agnes in-house would take

Many organisations start by wiring a chat assistant to a warehouse and a document store. That first demo is quick. What takes the time is everything that makes it safe, consistent and operable for a whole organisation. This page lists, at capability level, what an in-house team would have to build and then keep operating to match Agnes. It describes scope, not design.

Use it as a checklist: keep the areas that matter to your organisation, and for each item decide whether you need it, whether you already have it, and who would own it.

## Effort drivers that are easy to underestimate

These cut across every area below and usually dominate the effort.

| Driver | Why it is expensive |
|---|---|
| Governance on every path | Access rules must be enforced on the server for every read, on every surface, for people and for agents acting for them, including derived outputs such as search results, samples, exports, published documents and hosted apps. One missed path is a data leak. |
| Agent authority | An agent must never exceed the person it works for, must lose access the moment its owner does, and must be refused administrative actions. This has to hold for scheduled, triggered and shared runs, not only interactive chat. |
| Credential isolation | Agents that run code must use warehouses, SaaS tools and models without ever holding a key. That requires a brokered path for every outbound call and sandboxes that are trusted with nothing. |
| Audit | Every change and every read of governed data has to be attributable to a person, an agent and a surface, and be queryable by the people who need it. Retrofitting audit is far harder than designing it in. |
| Multi-surface parity | Web, team chat apps, MCP clients, the CLI and an API each need the same capabilities and the same rules. Every new feature multiplies across surfaces, and drift between them creates both gaps and leaks. |
| Upgrades without disruption | The platform has to evolve weekly while agents, schedules, integrations and published links keep working, data migrations run safely, and self-hosted installations can follow along. |
| Model and provider churn | Models, prices, context limits and provider features change constantly. Cost accounting, budgets, routing and fallbacks need continuous maintenance. |
| Connector maintenance | Every source system changes its APIs, permission models and limits. Each connector is a permanent maintenance commitment, especially where source permissions must be mirrored. |
| Documentation and support | Users and admins need accurate guidance that changes with the product, and someone to answer when an answer looks wrong. |
| Security assurance | A threat model, review of every change for security impact, response to findings, and honesty about known limitations. |

## Checklist by capability area

### Data access

- A catalog of the organisation's tables across sources, with descriptions, freshness and sample data.
- Choice per table between copying on a schedule, materialising a curated query, and querying in place, with cost guardrails for remote queries.
- Distribution of entitled data to analysts' machines, kept current automatically, with access re-checked on every download.
- Server-side SQL querying for people and agents, with limits on what one request can cost.
- Data packages that bundle tables for teams, as required or optional subscriptions.
- Row filtering and column masking by who is asking.
- Reading some sources under each person's own source credential, with clear refusals when they lack access.

### Data connectors

- Connectors for each warehouse, lakehouse, issue tracker and document system the organisation uses, with scheduling, incremental updates, real-time ingestion where needed, and health monitoring.
- A way to bring third-party tool servers (MCP) in under the same governance.
- Ongoing maintenance as each source changes.

### Semantic layer

- Canonical metric definitions and a business glossary that agents consult before computing numbers.
- Semantic models linked to registered tables, validation of queries against them, and coverage reporting.
- Import from where definitions already live, ownership and approval of definitions, and a feedback loop when an answer or definition looks wrong.

### Documents and search

- Collections of documents from uploads and from document systems, with scheduled sync and change tracking.
- Mirroring of source permissions to document level, with documented freshness.
- Search across documents and knowledge that respects those permissions, plus an entity graph extracted from documents where needed.
- Controls to keep sensitive documents out (for example by sensitivity label) and to redact before indexing.

### Memory and knowledge

- Organisational memory with domains, a review queue and delivery of approved knowledge to agents.
- Personal memory per person and per agent, with undo, editing and approval.
- Optional mining of past sessions for knowledge, with consent and the ability to keep a session off the record.

### Access control

- Sign-in through the organisation's identity provider, with group synchronisation.
- Groups, resource grants and a way to answer "what can this person or agent reach, and why".
- Personal access tokens, service accounts with limited rights, and scoped tokens for automation.
- The same decisions enforced identically on every surface.

### Audit and compliance

- An audit trail of changes and governed reads, attributable to person, agent and surface.
- Usage reporting that records metadata, never content, with a documented list of what leaves the instance.
- Privacy controls for users, classification of sessions, and evidence an auditor can reproduce.

### Security

- Isolated sandboxes for agent code with no credentials inside and controlled network egress.
- A server-side broker that adds credentials, enforces scope, model and budget, and refuses administrative actions from agents.
- Treatment of all content agents read as untrusted input.
- Security review of skills and plugins before they reach users.
- A documented security model, a vulnerability reporting channel and fast security releases.

### Agents

- A default agent for every person, with their own context and memory.
- Named agents with role, instructions, attached data and tools, model choice, monthly budget, schedule, memory and approval settings.
- Sharing agents with colleagues, with authority narrowed to the person running them.
- A record of every run: prompt, tool calls, results, cost and purchases.
- Unattended runs from schedules and signed inbound triggers, with approvals that wait for a person.

### Agent surfaces

- A web chat with file attachments, lasting conversations and approvals.
- Bots for the team chat apps the organisation uses.
- A remote MCP connector with standard sign-in for AI coding and productivity tools, and for assistants running in a vendor's cloud.
- A command-line tool that also keeps analysts' workspaces current.
- A public, documented agent API with streaming sessions, webhooks and structured output.
- Mobile and desktop clients if people expect them.

### Artifacts

- Publishing documents, reports and live dashboards to stable links, with versions, roles, sharing with people and groups, public links, and outside guests (in preview).
- Comments, review, change notifications and ownership transfer.
- Live data inside published pages that respects each reader's access.
- Publishing by agents and by automated pipelines.

### Data apps

- Hosting small web applications next to the data, with deployment from code, access control at the entry point, sleep and wake, and app-owned tables.
- Building and deploying such apps with the chat agent's help.

### Workflows (in preview)

- A declarative way to describe business processes that agents carry out, with validation before activation, approvals, budgets, receipts and a run history.

### Marketplace and skills

- One access-filtered feed of skills and plugins from curated marketplaces.
- An internal store where people publish skills, with automated security review.
- Delivery of the right skills to each person's tools automatically.

### Agent wallet (in preview)

- A company wallet from which agents can pay for paywalled data services within mandates and budgets, with a ledger and reconciliation.

### Operations and cost

- Model cost accounting per person, agent and feature, daily and monthly budgets, and per-task model routing (in preview).
- Health, metrics, structured logs and alerts on background jobs.
- Sizing guidance and a path from one container to a role-split deployment.
- Release channels, automatic return to the previous good build when a release fails its tests, and upgrade without breaking running work.

### Administration

- An admin console with a setup checklist, settings and secrets changed without redeploying, branding, and a custom domain.
- Handover of a departing person's work, and tools to see what the server is busy with.

## Summary for decision makers

Building a first assistant over company data is a small project. Matching the areas above is a product: it needs a standing team to build it, a security function to review it, and an operations function to run and upgrade it, indefinitely. The [scale evidence](../evidence/scale.md) shows the size of the interface and test surface involved, and [engineering practice](../evidence/engineering-practice.md) shows how it is kept reliable. Weigh that against the specific gaps an off-the-shelf harness leaves for your organisation, which the capability pages let you identify.
