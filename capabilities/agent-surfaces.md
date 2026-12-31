# Agent surfaces

## Summary

Agnes is one harness reached from many places. The same person, with the same access, memory, agents and audit trail, can work in the web app, in Slack or Microsoft Teams, from the `agnes` command-line tool, from any MCP-capable AI client (Claude Code, Codex, Claude Desktop and Claude.ai, ChatGPT, Gemini Enterprise, Cursor and others), through the REST API, and from native macOS and iPhone apps. Notifications also reach people by email, Telegram and, in preview, Google Chat. Every surface is a client of the same server-side authorization: a surface never widens what a person or agent may reach, and conversations started anywhere appear in one chat history.

## Who uses it

- **Business users** who prefer to ask in Slack or Teams, or on their phone.
- **Analysts and engineers** who work from Claude Code, Codex or another MCP client against governed data.
- **Agent owners** who drive agents from the CLI or scripts.
- **Developers and external systems** integrating through the REST API, the agent API and signed webhooks.
- **Admins** who install the Slack and Teams apps, register cloud connectors and decide which surfaces are on.

## What you can do

### Web app

- Zero-install chat with Agnes and with named agents; every chat runs the full harness (skills, marketplace plugins, sub-agents, the `agnes` CLI) in a per-session sandbox.
- Live answers with tool steps, interactive tables and charts, a single-number answer card with its sources, follow-up suggestions, file attachments and files handed back.
- In a conversation that is the person's alone, the agent reuses a file the person uploaded, or one an agent produced, in an earlier conversation instead of asking for it again; a file from a conversation that holds content the current one does not (data read under the person's own identity, SharePoint documents, knowledge only some groups may read) stays there, and shared conversations, channels and scheduled runs cannot reach other conversations' files. The messages and titles of the person's other conversations follow the same rule, so a second person in a shared conversation cannot have the agent read them.
- Approval and question cards, stop an answer, send messages while an answer is being written, and reconnect after reloads and lost connections. If the server restarts mid-answer, the answer is marked as interrupted, the part saved so far stays, and the person asks again for the rest.
- Automatic model choice per message, or a model the person picks where the admin allows it.
- Copy a full transcript (with secrets in headers masked), share results through the Library or as an artifact.
- Everything else in the product: Library, artifacts, data apps, workflows, Inbox, settings and administration.

### Slack

- Link a Slack account once through a short-lived link; afterwards direct messages are answered with the same access as on the web.
- The app is a Slack agent: Slack lists it under Direct messages beside other AI assistants, shows that Agnes is working while it answers, and its Stop control ends the running answer.
- Optional slash commands: ask a question, start a fresh conversation, show active sessions.
- Mention the app in enabled channels to get an answer in the thread; a channel can be bound to an agent, and each person who mentions it gets their own conversation with it.
- Answers arrive as cards that fill in while written: formatted text, labelled fields, searchable Slack data tables, chart images, a single-number answer with its sources, and follow-up buttons usable only by the asker.
- Questions that wait for a person can be answered in their own Slack direct message: a question from an agent, a workflow step, a memory question and a report waiting for a reply. A reply in the thread is sent as the answer only after the person confirms it, and an agent can never answer.
- Slack conversations appear in the web chat list. Other approvals and other interactive steps continue in the web via a link.
- Works over HTTPS webhooks or, for instances without a public address, over Slack's outbound Socket Mode; an admin switches between them in Instance settings without a restart.
- The Slack app manifest is generated per instance, with the instance's own name and this server's address filled in.

### Microsoft Teams

- A 1:1 conversation with Agnes after a person links their Teams account; answers follow the same access rules as Slack.
- Tables and charts arrive as cards with real tables and chart images; follow-up questions are buttons; `new` starts a fresh conversation.
- The bot answers @mentions in channels or group chats the admin enabled.
- Each instance registers its own bot in its own Microsoft tenant; nothing is shared between instances.
- Approvals and questions are continued on the web through a link.

### Telegram and Google Chat

- **Telegram**: a person links their account with a one-time code; Agnes then sends notifications there (for example an artifact shared with them, an access request and its answer, expiry reminders) and answers a status command.
- **Google Chat** (in preview): one-way direct messages as the organisation's own Chat app with the same notices. A notice goes to the first of Telegram, Slack and Google Chat that reaches the person, and the Inbox keeps a copy of everything.

### Command line (`agnes`)

- One tool for analysts, agent owners and admins: sign in, query and pull data locally, browse the catalog, semantic models and glossary, manage agents, chats and (in preview) team channels, publish and share artifacts, build and deploy data apps, run workflows, manage the marketplace stack, read the Inbox and notifications, and administer the instance (`agnes admin …`).
- Works against several instances through named profiles.
- Sets up AI coding clients: `agnes init` writes a workspace for Claude Code or Codex with data-access instructions, both MCP servers, marketplace plugins and session hooks; session transcripts can be uploaded for telemetry and corporate memory.
- Reads the product documentation from the terminal.

### MCP server for any MCP client

- Two MCP servers: a local one started by the CLI for local data, and a hosted HTTP MCP server on the instance.
- The hosted server exposes the platform's tools (data catalog and queries, semantic layer, collections and documents, memory, artifacts, data apps, agents, notifications and admin tools for admins; workflows, wallet and monitoring where those previews are on), plus connected third-party tools in passthrough mode, all filtered by the caller's grants.
- Cloud assistants connect as a custom connector with browser sign-in and consent: Claude Desktop, Claude.ai, ChatGPT; Gemini Enterprise with a registered client; Microsoft 365 Copilot once the company's Microsoft administrator has added Agnes to their tenant.
- Admins choose which AI tools people get setup steps for, add their own instructions, or remove the setup page.
- Admins can see MCP usage per client (for example Claude Code, Cursor, a Claude connector).
- An identity-aware proxy can assert the signed-in person for cloud agents that cannot do OAuth themselves (admin-enabled).

### REST API

- Everything the web app does is backed by a documented REST API, authenticated with interactive sessions or personal access tokens (with restrictions for sensitive writes).
- The public agent API: one-shot responses, background jobs, and multi-turn sessions streamed over the AG-UI event protocol; tokens bound to one agent.
- Signed inbound triggers for agents and workflows.

### macOS app

- A native window for Home, the Inbox, agents with their conversations and topics, and chat; every other part of Agnes (artifacts, Library, apps, workflows, channels, settings) is the web app itself, shown inside the app.
- Needs no CLI: it signs in through the browser; supports several servers.
- A quick ask box from a global shortcut in any app: ask the default agent or another of your agents, optionally with a picture of the front window of the app the person was in (needs the Mac's Screen Recording permission) or a pasted screenshot.
- Downloaded from the instance itself as one small app for Apple Silicon and Intel Macs, built from the same release the server runs (download in preview). A copy signed and notarized by Apple then updates itself from the instance.

### iPhone app

- Home with what needs you and today's meetings and issues, each with a short brief; watched numbers are in preview.
- Talk to agents in their main conversation or topics, dictate messages, follow answers as they are written, answer approval and question cards with a tap, stop an answer.
- Push notifications when an answer is ready or an approval or question waits (enabled per instance by an admin).
- List, read and comment on artifacts; save artifacts for offline reading where an admin allows it (in preview).
- Decide what an agent's unattended run left waiting: see the exact action with its recipients and content, carry it out, dismiss it, or allow it for later runs of that schedule after Face ID or the passcode.
- Open data apps in Safari; several servers; adaptive layouts on large and foldable iPhones.

### Parity matrix

| Capability | Web | Slack | Teams | CLI | MCP | REST API | macOS | iPhone |
|---|---|---|---|---|---|---|---|---|
| Chat with Agnes (Default agent) | Yes | Yes (DM, threads) | Yes (1:1, mentions) | Yes | Yes (ask tools) | Yes | Yes | Yes |
| Chat with a named agent | Yes | Yes (channel-bound agent) | Yes | Yes | Yes | Yes (agent API) | Yes | Yes |
| Answer approval and question cards | Yes | Link to web | Link to web | Yes (interactive terminal) | No | Yes | Yes | Yes |
| Create and configure agents | Yes | Yes (create from chat) | Yes (create from chat) | Yes | Yes | Yes | No | No |
| Schedules and triggers | Yes | No | No | Yes | Yes | Yes | No | No |
| Query governed data | Yes (via chat) | Yes (via chat) | Yes (via chat) | Yes | Yes | Yes | Via chat | Via chat |
| Publish and share artifacts | Yes | Via chat | Via chat | Yes | Yes | Yes | Yes (web page in the app) | No |
| Read and comment on artifacts | Yes | No | No | Yes | Yes | Yes | Yes (web page in the app) | Yes |
| Hosted data apps (build, deploy) | Yes | No | No | Yes | Yes | Yes | Yes (web page in the app) | Open only |
| Workflows (in preview) | Yes | No | No | Yes | Yes | Yes | Yes (web page in the app) | Approvals via browser |
| Team channels (in preview) | Yes | No | No | Yes | No | Yes | Yes (web page in the app) | No |
| Inbox and notifications | Yes | Notifications | No | Yes | Yes | Yes | Yes | Yes (push) |
| Marketplace and skills | Yes | No | No | Yes | Yes | Yes | Yes (web page in the app) | No |
| Agent Wallet (in preview) | Yes | No | No | Yes | Yes | Yes | Yes (web page in the app) | No |
| Administration | Yes | No | No | Yes | Admin tools | Yes | No | No |

"Via chat" means the capability is reached by asking an agent in that surface, which uses the same tools under the same authorization.

## Governance and security

- **One identity, one authorization.** Every surface authenticates the person (or a service account, or an agent token) and every request is authorized on the server; no surface carries a privileged back channel.
- **Group-shared spaces use the strictest rule.** A Slack or Teams channel answer uses only data the asker can read, the bound agent includes, and everyone on the instance can read. Row-restricted tables, permission-filtered document collections and per-person connections are not used in channels; the agent offers a direct message instead.
- **Account linking** for Slack, Teams and Telegram uses short-lived links or codes tied to a signed-in web session.
- **Interactive approvals stay where the person is verified**: in the web, the iPhone app or the macOS app, never answered by the agent itself.
- **Sandboxed web chat**: each conversation runs in a hardened per-session container; outbound network is governed by instance policy (none, allowlist or open), cloud metadata endpoints are unreachable, and the sandbox never holds the platform's API or model credentials.
- **Per-instance integrations**: Slack apps, Teams bots and Google Chat apps are registered in the customer's own workspace or tenant; nothing is shared between instances.
- **Audit and telemetry**: tool calls on every surface are recorded with the client that made them.

## Available on

| Surface | What is available |
|---|---|
| Web | The complete product |
| CLI | Data, agents, chats, channels, artifacts, apps, workflows, marketplace, Inbox, administration |
| MCP | Hosted and local MCP servers for any MCP client |
| REST API | Full API, agent API, signed triggers |
| Slack | Direct messages, slash commands, channel mentions, channel-bound agents, notifications |
| Microsoft Teams | 1:1 chat and channel or group-chat mentions |
| Telegram | Notifications and status |
| Google Chat | Notifications (in preview) |
| macOS app | Home, Inbox, agents and chat natively; every other page as the web app inside the app |
| iPhone app | Home, agents and topics, approvals, push notifications, artifacts, apps |

## Deployment notes

- Web chat is enabled per instance by an admin; the instance needs a container runtime on the host for the per-session sandboxes and a Claude model provider (direct API, Google Vertex AI, or the organisation's own gateway).
- Slack, Teams, Telegram and Google Chat each require the admin to register an app or bot in the organisation's own workspace or tenant and enter its credentials in Instance settings; Slack works without a public address over Socket Mode.
- Cloud MCP connectors need the instance to be reachable from the vendor's cloud.
- The macOS app is downloaded from the instance (in preview); the iPhone app needs iOS 17 or later, and push notifications are enabled per instance.
- All surfaces run from the same release on managed cloud and customer-operated infrastructure.
