# Audit and compliance

## Summary

Agnes records who did what, through which surface and when, in a single classified audit log, and keeps separate, independently retained trails for data syncs, model usage, agent scopes and session transcripts. Admins (or, in super admin mode, only the people granted Audit log access) read the instance-wide trail; every person can read their own entries. Retention is configurable per trail. Privacy controls let people keep sessions off the record, and an anonymisation pipeline can pseudonymise documents from selected file sources before Agnes stores them.

## Who uses it

| Role | What they do |
|---|---|
| Compliance / security officer | Reads the audit trail (with Audit log access in super admin mode), reviews transcript access, verifies retention settings. |
| Administrator | Investigates incidents in the activity timeline, configures retention, purges accounts, enables anonymisation for sensitive sources. |
| Any signed-in person | Reviews their own activity, sessions, data reads and syncs; marks sessions private; restricts sessions. |
| Operator | Runs backups and, optionally, an operations export that carries no message content. |

## What you can do

### What is audited

- **Changes** made through the web app, CLI, MCP, REST API, chat, Slack or a bot are recorded in the classified audit log: grants, uploads, settings, sharing, deletions, approvals, agent and app changes, sign-in configuration, policy edits.
- **Sensitive reads** are audited too: reads that return data content (query results, samples, downloads, exports), secrets or tokens, another person's data (admin cross-user reads), and the audit trail itself.
- Audit coverage is part of how each feature is built and is checked automatically; reads left out are limited to things like health checks, a person reading their own records and static assets.
- Rows record the channel: a request an agent's sandbox made on a person's behalf is marked as such with its session; a chat's admin changes are marked with the chat as channel.
- Read-only **view as** sessions record each record the admin opened while viewing as the person.
- When Agnes writes an audit entry for a change or read that a person who is not an admin made through an **ability**, the entry names that ability.
- Reads that bypassed a row policy are marked with the tables involved.
- Row and column policies are versioned through the audit log.
- Queries on Agnes's internal usage tables record the session, agent, owner and caller, or the data-app viewer.

### Where to read it

- The admin **Activity** timeline combines the audit log, sync history, model usage and agent-scope snapshots into one chronological, filterable view with KPI cards and facets; each row names its trail.
- The CLI and an MCP tool give the same timeline.
- Admins browse session transcripts (web chat and uploaded Claude Code or Codex sessions) in a sessions view; with super admin mode on, this requires Transcript access, and transcript reads are audited.
- People see their own sessions, tokens, cost, data reads and syncs in the Activity center.

### Retention

| Trail | Default |
|---|---|
| Audit log | Kept one year, configurable (including keep forever) |
| Sync history, model usage, per-call model ledger, agent-scope snapshots, usage events | Kept until an admin sets a window |
| Session transcripts (uploaded sessions and exported chats) and data derived from them | Kept until an admin sets a window; each removed with its derived records |
| Raw incoming telemetry batches | Seven days, fixed |
| Browser journey samples | 90 days, configurable |
| Artifact visit records | One year, configurable |
| Daily state backups (managed deployments) | A configurable number of dated backups |

Retention windows are applied daily. Pruning a trail never touches the live state beside it.

### Deletion and purge

- **Permanent chat delete** removes the conversation, its participants, feedback and exported transcript and blanks agent run text; token counts and cost stay without the person or conversation, so budgets remain correct.
- **Account purge** removes the account's conversations, uploaded transcripts, telemetry, session analysis and private-session marks, and removes the person from other records, keeping only depersonalised cost rows.
- **Transcript retention** removes transcripts older than the window together with everything derived from them.
- Each store is purged independently; one that fails is named in the audit record and does not stop the others.

### Privacy controls for people

- **Off the record**: marking a Claude Code session private (`/agnes-private`) keeps its transcript from being uploaded, removes any copy already uploaded, and erases its content from live telemetry; the Codex equivalent is a CLI command.
- **Restrict a session or chat**: the session stays stored but is readable only by its owner and a super admin (for a chat, by its participants), and is left out of shared statistics and organization memory.
- **Session sensitivity (in preview)**: automatic scoring that restricts or erases sessions that look confidential or personal, after a hold period.
- Browser usage telemetry records page names, control names and timings, never what a person types, labels, page text or query strings; an admin can turn it off.
- Team rankings never single anyone out: teams smaller than a minimum size are folded into "Other".

### Anonymisation of document sources

- An admin marks individual SharePoint scopes for anonymisation in the connect wizard.
- Before anything is stored, document text **and** file and folder names are pseudonymised: person and company names, e-mail addresses and URLs, plus phone numbers, IBANs (validated by checksum) and national identification numbers, and a custom list of organization-specific terms.
- Pseudonyms are consistent within an instance (the same person gets the same token in every document, so facts still link up) and never correlate across instances.
- **Agnes never holds the original** of an anonymised document: the downloaded bytes are discarded and only the anonymised text is stored, so search, previews and the knowledge graph can only serve the anonymised form.
- **Fail closed**: a document that cannot be anonymised for any reason is counted and dropped, never ingested raw.
- A deterministic pattern-based detector runs by default at no model cost; an optional model-assisted detector adds recall at a per-document cost and also fails closed.
- Admins **preview redaction** on a pasted sample, with per-kind counts, before crawling.
- Batches ingested from outside the built-in crawl carry their own anonymisation declaration, which Agnes records and labels as "declared" rather than "verified"; a marked corpus refuses a batch with no declaration.

## Governance and security

- **Who reads the audit trail**: admins by default; with super admin mode on, only holders of Audit log access read everyone's trail, while everyone still reads their own entries. Entries recording what went into a person's own memory are visible only to that person.
- **Who reads conversations**: the person, people they explicitly share with, and admins or (in super admin mode) holders of Transcript access. Opening Agnes as another person is likewise audited.
- **Operator boundary**: the audit log records what happens inside Agnes; actions an operator takes directly on the host are outside it.
- **Optional operations export** (off unless the operator or an admin enables it): daily instance-level operating numbers sent to a storage destination the operator chose, with opaque ids and no e-mail addresses, prompts, answers, messages, files, queries or titles. An admin can switch it off or clear its token at any time; each run and change is audited.
- **Self-hosted data residency**: data, transcripts and audit records live in the organization's own instance; the organization chooses its model provider.

## Available on

| Surface | Capabilities |
|---|---|
| Web app | Admin Activity timeline, Sessions, Telemetry, Instance settings (retention, export, privacy options), Activity center for every person, data source anonymisation preview |
| CLI | Admin activity, telemetry and retention commands; `agnes restrict-session`, `agnes mark-private`; `/agnes-private` in Claude Code |
| MCP | Activity tool for admins |
| REST API | Activity, audit, retention and purge endpoints |

## Deployment notes

- Audit and retention run inside the instance with no external log service; structured logs can additionally be shipped to the operator's logging backend.
- Managed deployments run a daily database backup with a quick restore check and a scheduled full restore test.
- Anonymisation applies to the built-in SharePoint crawl; the optional model-assisted detector uses the instance's model credential.
