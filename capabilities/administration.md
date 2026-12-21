# Administration

## Summary

Agnes is administered from an admin console in the web app, with the same operations available from the `agnes admin` command line, admin MCP tools and the REST API. Admins manage people, groups and grants, sign-in, instance settings and feature switches, AI providers and budgets, branding, the custom domain, the app-state database, built-in jobs and the audit log. Most settings are changed live: a save applies on the next request without a restart, and the few that need one say so and offer to restart only what is affected. An optional super admin mode separates the people who run day-to-day content from those who control instance settings, secrets and other people's private data.

## Who uses it

- **Admins** (Content admins when super admin mode is on) who onboard people, run data access and keep the instance healthy.
- **Super admins** who control instance settings, system secrets, admin membership and the three sensitive rights.
- **Operators** (the hosting provider or the customer's IT) who deploy the instance, run backups and switch domains.
- **Identity and DNS teams** who configure SSO and DNS records.

## What you can do

### Admin overview

- A landing page that shows what needs attention now: failing syncs, items waiting for review, company memory queues (proposals, conflicts, open questions, source gaps) and checks that could not run; each count opens its queue.
- A setup checklist that tracks the pipeline connect a source, choose tables, group them into packages, share packages with groups, and ends with a check of what a non-admin person will actually see.
- A server resources card with the data disk (used, free, graded), and a line naming the model the latest chat turn ran on, with a warning when it is not current.

### People, groups and access

- Access is always **people, then groups, then grants on resources**, and abilities are grants too. There is no role hierarchy, no inheritance and no deny rule: a person's access is the union of their groups' grants. Two built-in groups exist on every instance: Admin and Everyone.
- Invite people (with or without an invitation link, choosing groups in the same step); accounts are created automatically on first SSO sign-in. Adding an account outside the instance's allowed sign-in domains requires an admin in the web to confirm; tokens, the CLI and agents cannot do it.
- Group members can come from several sources, each labelled: added by hand, synced from an identity provider (Okta; Microsoft Entra ID group sync, enabled by an admin; Google Workspace in preview), or followed from the organisation directory (unit groups, enabled by an admin).
- **Access by person**: check exactly what one person can reach before telling them it is ready.
- **Abilities**: give a group that is not an admin group one part of the admin work, at View (see it) or Manage (also change it), with Grant access on the Access page; the group's card lists what it holds, and holders find the matching admin pages in their own navigation. Abilities that can be given: feature switches (the switches that only turn a feature on or off), the data catalog (table and package metadata; at Manage, table and column descriptions), lake snapshots (at Manage, restore a table or delete a custom connector's table), data connections (add, test and remove Keboola, Databricks and Snowflake connections with their own stored secrets, which can be replaced but never read back; register and sync Keboola tables; see why a sync failed), the semantic layer, row policies (the policies that hide rows or mask columns of a table, and a preview of their effect as counts), Brain quality (the test-question sets and their runs), Memory administration (the memory domains the holder can read, and in them the knowledge that reaches the holder), Library administration (marketplaces, plugins and Store submissions), integrations (MCP sources and tools, whose secrets a holder can replace but never read back, and chat channels, where a holder sees each channel's status (whether its secrets are set and, for Teams and Google Chat, whether the stored secret can be read), never a secret; replacing those secrets stays with an admin, or a super admin when super admin mode is on), agents administration (see the agents, revoke their tokens, delete them), other people's private content (hand over artifacts, erase a person's memory), apps and artifacts administration (inventory, sharing, usage and storage, never content), workspace content (analyst prompts, templates and news), usage and telemetry, maintenance (background jobs, cache and purges), issue reports, people (inviting, editing names, deactivating, service accounts, revoking tokens) and groups and access (groups, members, grants, access requests). The rest of the admin work, including BigQuery, document sources, SharePoint, Claude Enterprise, tables of Snowflake and Databricks connections, sign-in, server settings, system secrets and code on the server, stays with admins; the console lists those abilities but does not let anyone give them. Sessions rated sensitive stays with a super admin and is never given to a group. Where an ability reaches people or content, a holder can act only on what is within their own reach: never on an admin, a protected account or an account in a group that holds more than they do, and a holder's change to a row policy is refused if, checked against the table's rows at the time of the change, it would show them more rows, other rows or real values of a masked column. The admin work can be given to any group except Everyone and the group that already holds it, a directory-synced group included, and never as a grant to everyone; the Admin group (the Super admin group when super admin mode is on) holds every ability that needs no separate grant, and the Access picker shows those as already held; it is never used through an agent's sandbox, and not while an admin has paused their admin rights; the everyday abilities (default agent, Custom agents, Build apps, Create artifacts, Create workflows and Agent computers) can be given to Everyone, and every instance gives Everyone the last three, so nothing changes until an admin takes one off Everyone and gives it to chosen groups. A holder uses an ability on the web, the CLI and API, the Claude connector and in their own web chat, exactly where an admin is let in. A holder can never give an ability or level they do not hold, give anything to everyone or to a group they are in, change their own memberships, change the Admin group or a group that holds more than they do, add or remove an admin, act on an admin's or a protected account, or set another person's password, sign-in or identity. No ability lets a holder view as a person, and handing over a person's content or erasing their memory comes only with the Other people's private content ability. Admins hold every ability, and when Agnes writes an audit entry for a request an ability let through, the entry names that ability.
- Row and column access policies on tables (see the governance pages for detail).
- Offboarding from one page: a person's groups, effective access and access tokens; deactivate the account; review all personal access tokens instance-wide; hand over the artifacts and agents of a person who left.
- Approve or decline requests to share agents and other resources with groups, with a reason the requester sees.
- **Service accounts** for automations, with a named owner group, a purpose and narrowly limited rights and tokens (the newer model is in preview).
- **Directory and People** (enabled by an admin): import where people sit in the company (unit, reporting line, title) from an HR export, with a guarded plan, apply and revert; it describes the organisation and grants nothing by itself.

### Super admin mode

An option the operator turns on; off by default. With it on:

- **Super admins** alone decide who is an admin or super admin, change instance settings and system secrets (AI provider keys, sign-in secrets, telemetry export, messaging credentials) and manage protected accounts.
- **Content admins** (the Admin group) still run the day-to-day: people who are not protected, groups, grants, data packages, catalog, connectors, marketplaces and usage figures. They cannot read other people's conversations or the audit log, cannot run server-side scripts and cannot share other people's private items.
- Three separately grantable rights: **Transcript access** (read other people's conversations and what is derived from them), **Audit log access** and **Full data access**. Accounts holding them can be reset, deactivated or have tokens revoked only by a super admin.

### Sign-in

- Company sign-on through OpenID Connect (Microsoft Entra ID, Okta or another provider), tested before anyone sees the button; Google and Microsoft sign-in; optional password sign-in; allowed email domains.
- When a person's email address changes (a rename, a move to another identity provider), an admin moves their chats, files, tokens and access to the new address, with a dry run first.
- Password reset links that expire and cancel earlier ones.

### Instance settings and feature switches

- One settings area for feature switches, limits, sign-in providers, AI providers, costs, chat, knowledge, Artifacts and operations, with search across labels and related words.
- **Live by default**: settings are read on every request, so a save applies immediately. A setting that is read at startup says so on save and offers a targeted restart (for example the scheduler only).
- **Feature switch panel**: every switch with its effective value, where that value came from (deployment, saved setting or default) and whether it can be changed here, with the reason when it cannot.
- **Settings history** of every saved change; refused requests change nothing and appear in the audit log.
- Secrets are masked and write-only; changes to sign-in, server or raw HTML and script settings require an explicit danger confirmation.
- Invalid or unknown stored values are surfaced for review and can be removed safely; numeric settings report their allowed range on error.
- Export the effective configuration from the CLI.

### AI providers, models and costs

- Configure the main AI provider and named providers in one list, including whether chat uses its own provider or the main one.
- Route AI calls by task to different models (in preview).
- A **daily AI budget per person** covering chats and the agent runs they start, with per-person extra budget for the rest of the day, recorded with who gave it and why.
- See the operations and cost page for usage reporting and telemetry.

### What a chat may do with an admin's rights

- An admin's own web chat can be allowed to perform admin changes with that admin's rights. Each category of change (data apps, tables, jobs, knowledge, people, groups and grants, secrets and sign-in, instance settings, audit trail, deletes and others) is set to Allow, Ask or Deny.
- "Ask" shows a card that only the admin can answer in their own browser. Every change made without a card is shown in the conversation, notified and listed on a personal "admin changes by your chats" page.
- Some actions never work from a chat: reading others' conversations or the audit log as a super admin, creating tokens, passwords or sign-in links, actions only a person may take (approvals, spending money), and changing this policy itself.
- Optional untrusted-content check: after a chat reads content from a source the organisation does not trust, every change waits for a card, and a value that first appeared in untrusted content is always named on the card.

### Branding and domain

- Logo, square logo mark and browser tab icon uploaded directly (no external hosting), and theme options.
- Serve the instance on the organisation's own domain: the admin picks the name and time, the DNS team adds records, the operator switches the instance. Artifacts and data apps are then served from names under that domain.

### Database backend and backups

- Application state (users, groups, grants, audit log, settings and all product data) lives in Postgres bundled with the instance or in a managed Postgres the customer provides; older instances may still run on the earlier embedded backend.
- Migrate between backends from the admin console: a progress card follows the move and its verification, and the move can be cancelled while data is being copied. Several features require Postgres.
- On managed deployments, nightly backups are verified by a restore check, and a full restore test runs on an admin-set schedule; a failed restore test is reported until a later one passes.

### Built-in jobs and alerts

- A read-only list of the jobs Agnes runs on its own schedule (knowledge, memory, syncs and maintenance), with schedule, last run and last failure; jobs whose feature is off read "Turned off" rather than failed.
- A failing job puts one item in every admin's Inbox, which closes itself on the next successful run.
- Service workflows that run for the whole instance are listed in the same place.

### Oversight of content

- Admin overviews of artifacts (inventory, audience, usage, public links, owners who left, ownership transfer) and of hosted data apps (usage, scaling decisions, transfer, cleanup).
- Marketplace registration, moderation and trust settings for uploaded skills.
- In-product news and a "What's new" strip, when enabled.

## Governance and security

- Admin actions and changes to a person's setup are recorded in the **audit log**, filterable by action and resource; events about removed accounts show "Deleted user". With super admin mode on, reading everyone's audit log requires Audit log access.
- Agents never inherit admin rights; an admin using a shared agent gets only their groups' grants.
- Admin pages and admin API routes require the admin role; sensitive account operations (creating accounts outside allowed domains, activating such accounts) require an interactive web session, never a token or an agent.
- Secrets live in an encrypted vault, are write-only in the UI and are never shown back.
- Dangerous setting changes need explicit confirmation; settings whose change would surface a feature without its backend running are locked with a stated reason.
- Customer integrations (Slack, Teams, Google Chat, SSO) are registered in the customer's own tenant and never shared between instances.

## Available on

| Surface | What is available |
|---|---|
| Web | Admin console: overview, People, Access, Tokens, Instance settings, Database backend, Audit log, Telemetry, Service workflows, artifact and app oversight |
| CLI | `agnes admin …` covering users and groups, access, configuration export, budgets, SSO, marketplace, MCP sources, jobs, directory, service accounts, super admins, usage and activity |
| MCP | Admin tools for admins (jobs, telemetry health, artifact and app oversight, configuration surface), governed by the chat admin policy; a holder of an ability sees that ability's tools where it has them |
| REST API | Admin API behind the admin role |
| Slack, Teams, iPhone, macOS | Not used for administration |

## Deployment notes

- Settings are layered: what the deployment pins, then the admin's saved settings, then defaults. New settings and secrets are designed to be changed live by an admin, not by redeploying.
- Super admin mode, the organisation directory and unit groups, Microsoft group sync and identity-proxy sign-in for cloud agents are enabled per instance by an admin or operator. Google Workspace as a group source and the newer service-account model are in preview.
- Some admin capabilities (for example email-address changes and time-zoned schedules) need the Postgres backend; the admin console guides the move.
- Backups and the custom-domain switch are operator tasks; on managed hosting the hosting operator performs them.
- The same code and the same admin console run on the managed cloud fleet and on customer-operated infrastructure.
