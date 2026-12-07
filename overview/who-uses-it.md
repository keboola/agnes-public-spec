# Who uses Agnes

Agnes serves five kinds of people in one organisation. They share one instance, one catalog and one access model, but each works through the surfaces that suit them. A person can hold more than one of these roles.

| Role | Main surfaces | What they get from Agnes |
|---|---|---|
| Business user | Web chat, Slack, Microsoft Teams, Telegram, published documents, hosted apps | Answers from company data in plain language, with sources, without learning SQL or tools |
| Analyst | Claude Code or another AI coding tool, the CLI, web chat | Governed data on their own machine and in the AI tools they already use, with the company's definitions built in |
| Administrator | Web admin console, CLI, REST API | One place to decide who reaches what, connect identity and data, set budgets and see what happens |
| Data engineer | Admin console, CLI, REST API | A way to publish data, definitions and documents to people and agents once, with access rules attached |
| Developer integrating Agnes | REST and agent API, MCP, CLI, webhooks | Agents and data as a governed service their own systems can call |

## Business user

A business user wants an answer, a report or a task done, not a tool to learn.

Day to day they:

- Ask questions in plain language in the web chat or in a team chat app and get figures, tables or charts with an explanation of where each answer came from.
- Get answers that use the organisation's official metric definitions and only the data they are entitled to see; two colleagues with different access can get different answers to the same question.
- Attach files to a conversation, continue earlier conversations, and keep one lasting conversation with each agent they work with.
- Use their own default agent, and the named agents colleagues have built and shared with them (for example a "weekly support digest" or an "onboarding helper").
- Approve or decline actions an agent wants to take on their behalf.
- Read and comment on documents and dashboards colleagues or agents published, and use small hosted apps built for their team, where the instance has these enabled.
- Report a problem with an answer, and see what Agnes records about their work and how to keep a session off the record.

## Analyst

An analyst works with data directly and often from an AI coding tool such as Claude Code.

Day to day they:

- Install the command-line tool once; their workspace then stays current on its own, pulling fresh data they are entitled to at the start of each session.
- Query governed tables on their own laptop, or on the server for tables too large to copy, with the same access rules either way.
- Use Agnes from Claude Code, Cursor, VS Code, Codex and other MCP clients through one connector, with the catalog, metric definitions, document search, skills and memory available as tools.
- Look up the agreed definition of a metric before computing it, and flag a definition or answer that looks wrong.
- Search document collections and organisational knowledge alongside tables.
- Publish findings as versioned documents or live dashboards with a stable link, and share them with people or groups.
- Build named agents for recurring analysis and schedule them.

## Administrator

An administrator runs the instance for the organisation.

Day to day they:

- Follow a setup checklist from the admin overview: connect a data source, choose tables, group them into data packages, share packages with groups, invite people.
- Connect the organisation's sign-in (Google, Microsoft Entra ID, Okta or another OpenID Connect provider) and synchronise groups from the identity provider.
- Decide access with groups and grants, and check what a given person or agent can reach before telling them.
- Curate which skills, plugins and tools are available to whom, from curated marketplaces and the internal store.
- Set model providers, per-person daily AI budgets, and per-agent models and monthly budgets.
- Change instance settings and secrets from the console, follow background jobs and their failures, and review usage, adoption and model spend.
- Review the audit trail, usage reporting and privacy settings, and hand over the work of a person who leaves.

## Data engineer

A data engineer makes the organisation's data and knowledge available to people and agents once, with the rules attached.

Day to day they:

- Register tables from connected sources and choose per table whether it is copied on a schedule, materialised from a query, or queried remotely in place.
- Keep syncs healthy: follow freshness, stop a running sync, and (in preview) retire a table that another one replaces.
- Group tables into data packages that match how teams work, and decide which packages are required or optional for which groups.
- Define per-table policies that filter rows or mask columns by who is asking, where needed.
- Maintain canonical metrics and semantic models, link them to registered tables, and review feedback people and agents raise about them.
- Connect document sources such as SharePoint, Confluence or Google Drive into collections, choose what is indexed and how document permissions apply.

## Developer integrating Agnes

A developer uses Agnes as a governed backend for agents and data inside the organisation's own software.

Day to day they:

- Call named agents through the public agent API, one-shot or as streaming multi-turn sessions, and receive structured output, files and published documents back.
- Trigger agents from other systems with signed inbound webhooks where the operator enables them (for example from an issue tracker or a code host) and receive results through outbound webhooks.
- Authenticate automation with personal access tokens or service accounts whose rights and tokens can be limited.
- Script anything the web application can do through the REST API or the CLI, including headless and CI use.
- Publish a new version of the same document from a nightly job or pipeline, so the link never changes.
- Add Agnes as an MCP connector to an assistant that runs in its vendor's cloud, with the tools an administrator allows.
