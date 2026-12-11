# Architecture overview

This page describes Agnes at two levels of the C4 model: the **system context** (who and what Agnes interacts with) and the **containers** (the separately running or separately stored parts of an instance) with the guarantees each one gives. It deliberately stops at container level.

## Level 1: system context

Agnes is a source-available, self-hosted AI harness. One instance serves one organization and provides governed data access, agents with a public agent API, a skills marketplace, corporate memory, artifacts, hosted data apps and several agent surfaces. It ships as one container image with one entry point.

**People**

| Person | Interaction |
|---|---|
| Data analyst | Pulls governed data to a laptop, works in Claude Code or Codex, queries, publishes findings back as corporate memory and artifacts. |
| Business user | Asks questions in web chat, Slack, Microsoft Teams or other channels; reads artifacts; opens hosted data apps; receives notifications. |
| Administrator | Registers sources and tables, grants access, sets models and budgets, reviews the audit trail. |

**Client systems that call Agnes**

| Client | Interaction |
|---|---|
| Analyst workstation (CLI) | Pulls the access-filtered manifest and data, pushes sessions and telemetry. |
| MCP clients (Claude Code, Cursor, VS Code and others) | Call Agnes's MCP server over HTTP with a personal token or OAuth. |
| Client applications | Call the agent API with a token and fire signed trigger webhooks. |
| Mobile and desktop apps | Sign in through the browser and use agent chat and notifications. |

**External systems Agnes uses**

| Category | Systems | Purpose |
|---|---|---|
| Data warehouses and platforms | Keboola, Google BigQuery, Snowflake, Databricks | Table sync, materialized queries, live queries, semantic definitions |
| SaaS and document systems | Atlassian Jira, Microsoft SharePoint, Google Drive, Confluence Cloud, Claude Enterprise analytics, upstream MCP servers | Issues, documents, usage data, tools |
| Identity providers | Google Workspace, Microsoft Entra ID, Okta, any OpenID Connect provider, Keboola | Sign-in and group sync |
| Model providers | Anthropic API, Google Vertex AI, OpenAI-compatible endpoints (organization's choice) | Agent reasoning, analysis, extraction |
| Messaging and notifications | Slack, Microsoft Teams, Google Chat, Telegram, e-mail relay, Apple push notifications | Agent surfaces and notifications |
| Storage and code | Object storage, git hosts and marketplace repositories, package and extension repositories | Data distribution, artifact files, skills, semantic models |
| Operations | The operator's OTLP / logging backend, webhook receivers, public ACME CA | Telemetry export, signed outbound events, TLS certificates |

Inbound events from external systems are verified before they are processed: Jira webhooks, Slack and Teams events and telephony callbacks by signature, SharePoint change notifications by a secret agreed with each subscription.

```mermaid
flowchart LR
    analyst([Data analyst])
    business([Business user])
    admin([Administrator])
    clients[MCP clients, client apps, CLI, mobile apps]

    agnes[[Agnes instance<br/>governed data, agents, memory,<br/>artifacts, data apps, surfaces]]

    data[(Warehouses and platforms<br/>Keboola, BigQuery, Snowflake, Databricks)]
    docs[(SaaS and documents<br/>Jira, SharePoint, Google Drive,<br/>Confluence, MCP servers)]
    idp[Identity providers<br/>Google, Entra ID, Okta, OIDC]
    llm[Model providers<br/>Anthropic, Vertex AI,<br/>OpenAI-compatible]
    msg[Messaging<br/>Slack, Teams, Google Chat,<br/>Telegram, e-mail, push]
    store[Object storage, git, marketplaces]
    ops[Operator telemetry and logging]

    analyst --> agnes
    business --> agnes
    admin --> agnes
    clients --> agnes
    agnes --> data
    agnes --> docs
    agnes --> idp
    agnes --> llm
    agnes <--> msg
    agnes --> store
    agnes --> ops
```

## Level 2: containers

### Runtime shape

An instance runs as a small set of containers behind a TLS reverse proxy, with application state in a Postgres database (bundled with the instance or managed by the organization). It is **simple to operate**: by default the whole application runs from one image as one service plus a scheduler, with no further infrastructure to run. Larger installations can run the API, live-session and background-work roles separately from the same image, without changing the product.

### Containers and their guarantees

| Container | Responsibility | Guarantees |
|---|---|---|
| Reverse proxy | TLS termination, security headers, routing | The single entry point to the instance |
| Web app (browser) | Single-page application for every page, served by the API | Same-origin requests only, protected against cross-site request forgery |
| API server | REST API, MCP server, artifact hosting, access to hosted apps | Resolves every request to a person, service account or agent and checks authorization on every read and write |
| Live-session runtime | Chat and agent sessions, streamed responses, Slack, Teams and voice surfaces | Each conversation executes in its own sandbox; model calls go only through the server |
| Background worker | Connectors, analytical refreshes, distribution, document indexing, content and analysis jobs | Interrupted jobs are retried rather than lost; a refresh replaces data only when it completes |
| Scheduler | Triggers recurring jobs | Acts only through the API with its own credential |
| Sandbox runtime | Starts, wakes, sleeps and removes chat sandboxes and hosted-app containers | Only approved images run |
| Chat and agent sandbox | One per session, with the caller's skills, data, instructions and memory | Holds no model credential or user token; non-root; no outbound network access by default |
| Outbound network controls | Allowlisted outbound access for sandboxes, hosted apps, workflow steps and page rendering | Fail closed; private, loopback and metadata addresses unreachable |
| Hosted data app | Analyst-authored web app next to the data, with optional scheduled jobs | Reached only through Agnes's access check; outbound access only through the outbound controls |
| Page rendering | Screenshots and checks of published pages | Disposable, read-only, isolated |
| Application-state database | People, groups, grants, the table catalog, chats, knowledge, semantic models, agents, artifacts, audit log | Postgres, bundled or managed; upgrades apply schema changes automatically |
| Analytical engine | Read-only SQL over all registered tables | Readers always see a complete, consistent version of the data |
| Instance data storage | Synced data, live configuration, chat workspaces, uploaded sessions, Collection files | Configuration changes take effect without restarts |
| Agnes CLI | Pull, query, snapshot, push, agents, chat, administration, and a local MCP server | Every call carries a personal token; each query result says whether it ran locally or on the server |
| Local analytics (laptop) | Pulled data, snapshots of live tables, knowledge packages | Contains only what the person may access; removed on the next pull when access ends |
| Claude Code and Codex workspaces | The person's skills, data, memory and instructions | Kept in line with the person's access by the CLI; private sessions are never uploaded |

**Optional containers**: isolated OCR for scanned PDFs, a Telegram bot, a host telemetry collector that masks logs before they leave the host, and database backup and restore-test jobs.

```mermaid
flowchart TB
    subgraph clients[Clients]
        browser[Web app in browser]
        cli[Agnes CLI and<br/>Claude Code / Codex workspace]
        mcp[MCP clients and client apps]
    end

    proxy[Reverse proxy<br/>TLS, routing]

    subgraph app[Agnes application]
        api[API server<br/>REST, MCP, artifacts]
        gw[Live-session runtime<br/>chat, agents, Slack, Teams]
        worker[Background worker<br/>connectors, refreshes, indexing]
    end

    sched[Scheduler]
    runner[Sandbox runtime]
    sandbox[Chat / agent sandbox<br/>no credentials]
    dataapp[Hosted data app]
    egress[Outbound network controls]

    appstate[(Application state<br/>Postgres)]
    analytics[(Analytical engine)]
    disk[(Instance data storage)]

    sources[(External sources)]
    llm[Model providers]

    browser --> proxy
    cli --> proxy
    mcp --> proxy
    proxy --> api
    proxy --> gw
    sched --> api
    api --> appstate
    api --> analytics
    api --> disk
    api --> runner
    gw --> runner
    runner --> sandbox
    runner --> dataapp
    sandbox -- authorized like any request --> api
    dataapp --> api
    api --> llm
    sandbox -.-> egress
    dataapp -.-> egress
    worker --> sources
    worker --> disk
    worker --> analytics
    worker --> appstate
```

## Cross-cutting guarantees

- **On-prem parity**: the same image and the same code run on a managed cloud deployment and on a customer's own infrastructure; an on-premise instance needs no account with any cloud provider, and cloud-specific services are optional integrations.
- **Simple to operate**: one application service, one scheduler and one database by default, with no further infrastructure services to run.
- **Server-side authority**: no container on the client side or inside a sandbox makes an authorization decision.
- **Configuration is live**: admins change settings and secrets from the web app without restarts.
- **Audited**: changes and sensitive reads are recorded in the audit log.
