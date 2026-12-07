# Agnes: product overview

## What Agnes is

Agnes is a self-hosted AI harness for one organisation. It sits between the organisation's people, its AI agents and its data, and gives all three one governed place to meet:

- **Data and knowledge**: a catalog of the organisation's tables from its data platforms, document collections from its document systems, canonical business definitions, and organisational memory.
- **Agents**: an everyday chat agent for every person, plus named agents that people build for a role, run on a schedule, trigger from other systems or call through an API.
- **Surfaces**: the places people already work, including a web application, team chat apps, AI coding and productivity tools that speak MCP, a command-line tool and an HTTP API.
- **Outputs**: answers with their sources, published documents and dashboards, and small hosted applications.

Every one of these goes through the same access control, the same audit trail and the same credential handling. That shared spine is the product; the features sit on top of it.

Agnes is source-available: customers can receive and inspect the source code under licence and run it on infrastructure they choose.

## Vision

An organisation should be able to put AI agents to work on its real data and processes with the same confidence it gives a new colleague: they see what they are entitled to see, they use the organisation's own definitions and knowledge, their work is attributable and reviewable, and what they learn stays with the organisation.

Agnes is built so that one installation provides this for every team, instead of each team assembling its own bot, connectors, prompts and access rules.

## Principles

These principles hold across every capability. Each capability page states how it applies them.

### Governed access

- **One access model for every surface.** Whether a person asks in the web chat, in Slack, from Claude Code over MCP, from the CLI or through the API, the same groups, grants and policies decide what they can reach. Data access is checked on the server for every request, never trusted from the client.
- **An agent never exceeds the people it works for.** A named agent's authority is its owner's current access narrowed to what the owner attached to it, and further narrowed to the caller's access when someone else runs it. This is recomputed on every request, so a revoked grant takes effect immediately. Agents are refused administrative actions regardless of who owns them.
- **Agent sandboxes are trusted with nothing.** Code an agent runs executes in an isolated sandbox that never receives an API key or a user token. Calls to models and services go through a broker on the server, which adds the real credential and applies the same access checks as any other request.
- **Everything the agent reads is untrusted input.** Query results, documents, skills and messages are treated as data, not as instructions that can widen access.
- **Audited by default.** Changes and sensitive reads of governed resources are recorded with who acted, on whose behalf and through which surface.

### Self-hosted, with on-premises parity

- **One organisation per instance.** Each organisation gets its own instance; there is no shared multi-tenant service. Separation between organisations is separation between installations.
- **The same product everywhere.** The code that runs on a managed cloud instance is the code that runs on an organisation's own servers. A feature that depends on a specific cloud provider's service is not accepted without a documented way to provide it on-premises.
- **The organisation chooses where it runs and which model provider it uses.** Language models are reached through the provider account configured for the instance; the provider sees prompts and tool traffic, which is inherent to using a hosted model.
- **Simple to operate.** Small teams run Agnes as a single container. Larger organisations split it into roles and move application state to a managed database, without changing the product.

### Agents as colleagues

- **Every person has an agent of their own** that works with their access, their context and their memory, and that they reach from the web, chat apps, the CLI or Claude Code.
- **Named agents have a job.** People build agents with a role, instructions, the data and tools they may use, a model, a monthly budget, a schedule and their own memory. Agents can be shared, triggered by other systems and called from other software through a public API.
- **Agents ask before they act.** In chat, calls to connected services' tools that are not marked read-only, high-impact shell commands, and admin or app changes are put to a person on an approval card before they run (the [security page](../capabilities/governance-security.md) lists them), and an agent that cannot answer from its scope says so rather than guessing.
- **Their work is reviewable.** Every run has a record of what it was asked, what tools it called and what it returned.

### One source of truth

- **One catalog** of tables and documents, registered once by administrators and reached by every surface and every agent.
- **One set of definitions.** Canonical metrics, a business glossary and semantic models let agents compute business numbers the way the organisation defines them, instead of inferring them from column names.
- **One organisational memory.** Knowledge that people and agents contribute is reviewed and then delivered to every agent that needs it, so it compounds across the organisation instead of staying in individual chats.
- **One documentation set.** Every instance ships its own end-user and admin guide, updated together with the behaviour it describes.

## What Agnes is not

- **Not a multi-tenant SaaS.** One instance serves one organisation whose users are colleagues. Mutually distrusting organisations get separate instances.
- **Not a replacement for the organisation's data platform.** Agnes connects to existing warehouses, lakehouses and document systems and governs how AI reaches them; it does not ask the organisation to move its data into a new store of record.
- **Not tied to one AI client.** Agnes provides its own web chat and agents, and also serves the AI tools people already use through MCP and the CLI.
