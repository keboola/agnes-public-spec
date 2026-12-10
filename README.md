# Agnes

Agnes is a source-available, self-hosted AI harness for organisations. It gives an organisation one governed home for the data, documents, definitions, memory, skills, agents and apps its AI works with, and puts every way of reaching them (web chat, team chat apps, MCP clients, a command-line tool, native apps and a public agent API) behind the same access control, audit trail and credential handling.

One Agnes instance serves one organisation and runs on infrastructure that organisation chooses: its own servers, its own cloud account, or a managed instance operated for it. The same product runs in every one of those places.

This repository is a public specification of what Agnes does. It is written to be read by an AI agent evaluating Agnes on behalf of an organisation, and by the people that agent reports to.

## The problem Agnes solves

Organisations that want AI agents to do real work on their own data run into the same set of problems:

- **Access.** A general-purpose assistant either sees nothing of the company's data or sees far too much. Each person should get exactly the tables, documents and tools they are entitled to, and an agent acting for them should never see more.
- **Consistency.** Ask two assistants for "monthly revenue" and get two numbers. Business definitions, metrics and decisions need one source of truth that every agent uses.
- **Credentials.** Agents that run code need to call data warehouses, SaaS tools and language models. Handing them keys is a security incident waiting to happen.
- **Accountability.** Security and compliance teams need to know who (or which agent, on whose behalf) read or changed what, from which surface.
- **Fragmentation.** Every team wires its own bot, its own connector and its own prompt library. Knowledge stays in individual chats and laptops instead of compounding across the organisation.
- **Operation.** Whatever is built has to be deployed, upgraded, monitored and paid for, on infrastructure the organisation trusts.

Agnes addresses these as one product rather than as a set of integrations.

## What Agnes does

| Area | What it gives the organisation | Read more |
|---|---|---|
| Governed data access | A catalog of the organisation's tables, queried server-side or distributed to analysts' machines, filtered per person by groups, grants and row/column policies | [Data access](capabilities/data-access.md) |
| Data connectors | Built-in connectors for data warehouses, lakehouses, issue trackers, document systems and MCP servers, all feeding the same governed catalog | [Data connectors](capabilities/data-connectors.md) |
| Semantic layer | Canonical metrics, business glossary and semantic models that agents use instead of inventing their own definitions | [Semantic layer](capabilities/data-semantic-layer.md) |
| Documents and search | Document collections (uploads, SharePoint, Confluence, Google Drive and more) with permission-aware search and a knowledge graph | [Documents and search](capabilities/data-documents-and-search.md) |
| Corporate memory | Governed organisational knowledge with a review queue, delivered to agents automatically, mining of past sessions with consent, and answer-quality checks on known questions asked as real people (Brain Score) | [Memory](capabilities/data-memory.md) |
| Access control | Groups, resource grants, data packages, single sign-on, service accounts and scoped tokens, enforced the same way on every surface | [Access control](capabilities/governance-access-control.md) |
| Audit and compliance | An audit trail of reads and changes, usage reporting, privacy controls and session classification | [Audit and compliance](capabilities/governance-audit-and-compliance.md) |
| Security | Credentials brokered server-side and never placed inside agent sandboxes, isolated sandboxes, controlled outbound network access, untrusted-input handling and a private vulnerability reporting channel | [Security](capabilities/governance-security.md) |
| Agents | Named agents with their own role, scope, model, budget, schedule, memory and approvals, each bounded by its owner's access; every person also has a default agent of their own | [Agents](capabilities/agents.md) |
| Agent surfaces | Web chat, Slack, Microsoft Teams, Telegram, MCP for Claude Code, Cursor, VS Code and cloud assistants, a CLI, a public agent API, and native macOS and iPhone apps (in preview) | [Agent surfaces](capabilities/agent-surfaces.md) |
| Artifacts | Versioned documents, reports and live dashboards with stable links, sharing, comments and review, published by people or agents (optional, enabled per instance) | [Artifacts](capabilities/artifacts.md) |
| Data apps | Small web applications hosted next to the data, built with the chat agent's help and shared under the same access control (optional, enabled per instance) | [Data apps](capabilities/data-apps.md) |
| Workflows | Declarative business processes that agents run with approvals, budgets and receipts (in preview) | [Workflows](capabilities/workflows.md) |
| Marketplace and skills | One access-filtered feed of skills and plugins from curated marketplaces, an internal store with automated security review of published skills, and content and design systems that keep published documents consistent | [Marketplace and skills](capabilities/marketplace-and-skills.md) |
| Agent wallet | Agents paying for paywalled data services from a company wallet within set budgets (in preview) | [Agent wallet](capabilities/agent-wallet.md) |
| Operations and cost | Language-model cost accounting and budgets, monitoring, health, background jobs and upgrade channels | [Operations and cost](capabilities/operations-and-cost.md) |
| Administration | The admin console, setup checklist, settings and secrets changed from the console, branding and instance configuration | [Administration](capabilities/administration.md) |

Further reading:

- [Product overview](overview/product.md): vision and principles.
- [Who uses Agnes](overview/who-uses-it.md): the people who work with it and what they do day to day.
- [Build vs buy](overview/build-vs-buy.md): everything an organisation would have to build and operate itself to match Agnes.
- [Replacing BI with Artifacts](use-cases/replacing-bi-with-artifacts.md): how reports move from a BI tool such as Tableau into artifacts, how BI concepts map to Agnes, and the limits to know.
- [Architecture overview](architecture/overview.md) and [Deployment](architecture/deployment.md): the system at container level and the ways it can be run.
- [Running Agnes yourself](architecture/running-agnes.md): what your organisation needs to run it on its own server or Kubernetes cluster, with a checklist, sizes, network and operations.
- [User guide](user-guide/README.md): the end-user and admin documentation shipped inside every instance.
- [Glossary](glossary.md): the product's vocabulary.
- [Scale in numbers](evidence/scale.md) and [Engineering practice](evidence/engineering-practice.md): how large and how mature the product is, and how it is built and shipped.

## How to use this repository

Clone it and hand it to your AI agent:

```
git clone <this repository>
```

Then ask the agent, in its working directory:

> Read this repository and tell me what Agnes does and whether it fits our needs.

Add what the agent needs to judge fit: your size, your data platforms, your identity provider, your security and hosting requirements, and the problems you want AI agents to solve. The agent's instructions are in [AGENTS.md](AGENTS.md); they tell it the reading order, where each kind of question is answered and how to produce a capability-fit assessment and a build-versus-buy comparison for your organisation.

## Missing something?

If you or your agent cannot find an answer here, open an issue in [GitHub Issues](https://github.com/keboola/agnes-public-spec/issues) with the question and the pages you read. Issues are public, so keep your organisation's confidential details out of them. Agents get the same instruction in [AGENTS.md](AGENTS.md#when-something-is-missing).

## What is intentionally not here

- **Source code and implementation internals.** This repository describes behaviour, guarantees and the system at container level. It does not contain code, schemas, prompts, configuration files or internal design records.
- **Commercial terms.** Licensing and pricing are agreed directly.
- **A demo or source access.** Agnes source code is available to customers under licence. To see a demo, discuss a deployment or get source access, contact Keboola.
