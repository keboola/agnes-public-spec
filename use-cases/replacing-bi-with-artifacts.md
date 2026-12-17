# Replacing BI with Artifacts

## Summary

An organisation can move reports from a BI tool such as Tableau into Agnes [Artifacts](../capabilities/artifacts.md). A report becomes an artifact: a document with a stable link and numbered versions whose charts and tables read live data from the same warehouse tables as before, through the governed Agnes catalog. An agent builds it, readers filter it, and in per-reader mode each reader sees only the rows they are entitled to. Agents work with the whole document (text, data, design and scripts) under the same access rules as the person they act for, readers can hold a conversation with Agnes about each report, and reports sit next to the organisation's documents, comments and decisions instead of in a separate system.

This page describes the journey, the capabilities involved, how BI concepts map to Agnes, and the limits an evaluator should know. Features that exist but are off by default are labelled **(in preview)**. Artifacts itself is optional and enabled per instance.

## From a BI report to an artifact

1. **An agent rebuilds the report.** The author tells an agent which report to move. The agent writes queries over the same tables in the Agnes catalog and builds the artifact in the organisation's design system. Where the organisation uses Tableau Cloud, an agent can read existing dashboards through a Tableau Cloud connector in the tool catalog. There is no automatic workbook conversion; reports are rebuilt, not imported.
2. **The agent checks the layout.** The agent renders the artifact at a few screen sizes and sees console errors, failed requests and the state of each query (in preview). A render is a defect check, not a proof of correctness, and it never shows per-reader data to an agent; a person with the right access checks those numbers.
3. **The author chooses whose data the report shows.** Either every reader sees the same numbers, computed under an admin-managed service account, or each query runs as the reader and each reader sees only their own rows. Every version with per-reader data passes a security check of its code.
4. **Readers open and filter.** In per-reader mode, queries run as the reader on open and numbers appear as each query finishes; a returning reader sees their own last numbers immediately, labelled with their age, while fresh ones load. A shared report shows the numbers computed at publish or at the last refresh. Readers change the period, pick values from lists and click a bar or a table row to filter the rest of the report.
5. **Numbers show their verification status** (in preview). A number from an approved metric or a certified query is verified only while the approval stands, its lineage is traceable and its data is fresh; an approved definition alone does not guarantee a verified number, and a number read from a remote table stays unverified. Readers open **Check numbers** to see who approved the definition and how old the data is.
6. **The report is shared, measured and discussed.** The author shares it with groups or people. With access analytics turned on, the author sees who opened it, how long they read and how far they scrolled. Webhooks and watches announce changes, readers can ask Agnes about the report, and decisions taken from the numbers stay on the report.

## Capabilities involved

### Live data and reader filters

What it gives the organisation:
- Numbers computed from queries instead of a pasted snapshot: the author's own SQL, or an approved metric or certified query (in preview).
- Readers narrow the data themselves: date ranges with presets, single or multi-select parameters, and click-to-filter on charts and tables. A filter can only narrow what a reader may see, never widen it.
- Report components: KPI card with a target, table, chart and a provenance block.
- A wall-screen mode that follows new versions and refreshes data no faster than the author allows.

How it works for the user:
1. An agent or the author attaches named queries to the artifact.
2. The author sets the refresh interval within an admin floor and declares which parameters readers may change.
3. Shared numbers are computed at publish and on **Refresh data**; on open, only numbers from approved metrics and certified queries are refreshed, and only when the definition's owner allowed it and a refresh is due. Per-reader numbers are computed for each reader on open. A data status view lists each query's state, row count and last run.

Status: available. Faster opening of per-reader reports, prepared per-reader numbers and report actions that hand a reader's numbers to an agent are in preview.

### Data from connected tools

What it gives the organisation:
- Reports are not limited to warehouse tables: a report can read rows from a connected tool an admin listed for reports, and a certified query can read inputs from one (in preview).
- Each reader's rows are fetched with that reader's own sign-in to the source.

How it works for the user: it works only in per-reader reports, never with shared data. A reader who is not connected to the source sees a link to connect instead of numbers.

Status: available once an admin lists the tools; the list starts empty. Connected tools in certified queries are in preview.

### Per-reader data and row rules

What it gives the organisation:
- One report for everyone, with each reader limited to their own rows.
- Row and column rules that an admin attaches per table apply on every server-side read: queries, chat, agents and artifacts.
- Report code cannot bypass access: only admin-approved live-data authors can publish per-reader data, and every version passes an automatic security check or an admin approval, re-checked on every data call.

How it works for the user:
1. An admin grants the table to the readers' groups through a data package and attaches a row rule based on the reader's identity or groups, previewing it as a given person.
2. The admin approves the author as a live-data author.
3. The author publishes the report in per-reader mode.
4. Each version waits for its security check; a report built only from standard Agnes components passes at once.

Status: per-reader data is available; row and column rules are optional and enabled per instance. Time-bound row rules and per-person data approvals for shared reports are in preview.

### Service accounts

What it gives the organisation:
- Shared numbers that do not depend on one person's account and survive that person leaving.
- An admin-set audience: the account may serve only the groups an admin chose, and sharing the report wider is refused.
- Scheduled publishing: a job or CI pipeline publishes new versions of the same artifact under the account, so the link never changes.

How it works for the user:
1. An admin creates the service account and grants its group the tables.
2. The admin sets the groups the account may serve.
3. The author picks the account in the artifact's data settings; if the account cannot read a table, publishing is refused and the table is named.

Status: available. Service accounts with an owner group, a stated purpose and restricted rights are in preview.

### Webhooks, watches and notifications

What it gives the organisation:
- Signed HTTPS webhooks to company systems on new versions, comments, reads, expiry and engagement, carrying no content and no reader identity.
- Watches: any reader can follow an artifact and get changes through their own agent (Agnes inbox, Slack, Telegram) or a URL.
- Artifact updates: a personal agent reports only the changes that matter and sends a daily digest (in preview).

How it works for the user:
1. The owner adds a webhook address, picks events and sends a test before saving.
2. A reader clicks the watch control and picks a channel once.

Status: webhooks and watches are available, with read and expiry events for whoever manages the artifact. Artifact updates, comment reply emails and Google Chat delivery are in preview.

### Measuring reading

What it gives the organisation:
- Opens, unique readers, the version read, active reading time and scroll depth per artifact.
- Tracked links labelled per channel, and an engagement webhook when a visit ends.
- An admin reading overview and an inventory of every artifact with export, including artifacts nobody reads.

How it works for the user:
1. The owner turns on access analytics for the artifact; readers are told in the document menu that reads, time and scroll depth are recorded.
2. The owner shares tracked links and reads the analytics panel or the CLI.

Status: available, opt-in per artifact.

### Live cursors and presenting

What it gives the organisation:
- Any artifact can be presented as slides, also on a phone.
- Live cursors: signed-in readers of the same version see each other's pointer and how many people are reading now; an admin can turn them off.
- A browser editor with a private working copy (in preview).

How it works for the user:
1. A reader opts in to showing their cursor; position is never stored and an Editor can turn cursors off per artifact.
2. Presenting starts from the document menu.

Status: presenting and live cursors are available; the browser editor is in preview.

### Asking Agnes about a report

What it gives the organisation:
- Each reader has one conversation per artifact with the document shown beside it, and it picks up where they left off.
- Agnes can comment, reply or publish a new version from that conversation, but every write waits for the person's approval.

How it works for the user: an Editor turns on Ask Agnes for the artifact; readers open it from the artifact page or the document menu.

Status: available, enabled per artifact by an Editor.

### One interface for agents over design, content, data and scripts

What it gives the organisation:
- Agents create and change whole reports through MCP tools and the CLI, under their person's access.
- Text-only edits leave markup, styles and scripts untouched and return a receipt (in preview).
- Composed artifacts keep content, data, design and behaviour apart; the owner can lock design and scripts so no person or tool changes them while text and numbers still can.
- One call gives an agent an artifact's outline, decisions, comments, links, versions and queries (in preview).

How it works for the user:
1. A person asks an agent for a report on a topic in the organisation's design.
2. The agent creates it from parts, renders it, checks it and publishes.
3. Later changes are small operations with receipts.

Status: creating and updating artifacts by agents is available; the rest is in preview.

### Shared design systems

What it gives the organisation:
- Consistent look across every report, whoever made it.
- Versioned, forkable design systems; an artifact keeps its pinned version until the author changes it.
- Fonts served by Agnes itself.

How it works for the user: create a design system from the Systems tab (from a prompt for an agent or empty), or import starter systems as an admin; pick it when creating or publishing.

Status: available.

### Content systems

What it gives the organisation:
- Document types (for example data report, findings report, decision report) define sections and order; writing styles define sentence rules and words to avoid.
- A check before publishing reports missing or out-of-order sections, overlong sentences and banned words.

How it works for the user: pick a document type and writing style when creating, or name them in chat; custom ones are published through the Store.

Status: available.

### Decisions

What it gives the organisation:
- Decisions taken from a report's numbers stay on the report: outcome, rationale, who decided, when and in which version, with a supersede chain.
- Agnes can suggest decisions from a version's changes and resolved comments, saved only after an Editor accepts them.

Status: available.

### Embeds and similar artifacts

What it gives the organisation:
- YouTube, Vimeo, Loom and Figma embeds, and inline Google Sheets and Docs on pages without live data or forms.
- Nearby artifacts and similar sections found by meaning, limited to what the reader can open, and a knowledge map.

Status: in preview.

### Sharing and access

What it gives the organisation:
- Reader, Commenter and Editor roles for people and groups; everyone signed in or a public link with an optional password and access end dates.
- Access requests, and guests from outside the organisation invited by email to one artifact (in preview).
- Spaces that group artifacts. A document that lives in a Space is readable by everyone who can open the Space; a shortcut gives nobody access.

Status: available; guests are in preview.

### Number verification (in preview)

What it gives the organisation:
- A number is verified only while its approval stands, its lineage is traceable and its data is fresh; own SQL is never verified.
- **Check numbers**, which the author cannot change, shows the approver, data age and expiry; readers can request certification of an unverified query.

Status: in preview.

## BI concepts mapped to Agnes

| BI concept (Tableau term) | In Agnes | Difference |
|---|---|---|
| Workbook, dashboard | Artifact with a stable link and versions | More: decisions on the report and agents editing text, data, design and scripts; versions and comments exist on both sides |
| Data source | Catalog tables; approved metrics and certified queries (in preview) | Same warehouse and tables |
| Extract refresh | Connectors sync catalog tables; shared numbers compute at publish and on request | Less: no refresh schedule for shared report data |
| Filters, parameters, filter actions | Reader filters, date ranges, list parameters, click-to-filter | Less: only filters the author declared |
| User filters, row-level security | Per-reader data with row and column rules | Same when readers hold table access; plus a security check per version |
| Embedded credentials | Service account for shared data | Same; plus an admin-set audience |
| Creator / Explorer / Viewer | Reader / Commenter / Editor on each artifact | Different: no one-to-one mapping. Tableau site roles are licence capabilities; Agnes roles apply to one artifact. A Commenter cannot change a report, only an Editor can; anyone allowed to create artifacts can have an agent build a separate one |
| Projects and permissions | Sharing, groups, Spaces | Close: a document that lives in a Space is readable by everyone who can open the Space; editing is granted on each artifact |
| Certified data source | Verification status per number, Check numbers (in preview) | More: verification per number shown |
| Subscriptions | Watches, webhooks, Artifact updates (in preview) | Less: no scheduled snapshot email |
| Data-driven alerts | Webhooks and watches on document events | Less: no threshold alerts on numbers |
| Tableau Agent, Pulse | Agents that build and change whole reports; Ask Agnes on a report | Different: Tableau Agent also builds charts, views and calculations; Agnes agents work on the whole document and keep decisions with it |
| Embedding | Media embedded inside artifacts; sharing by link | Different: embedding artifacts in other sites is not covered here |
| Usage statistics | Access analytics, admin reading overview | More: active time, scroll depth, tracked links, webhook |
| Themes | Versioned design systems | More: shared and pinned; locking the look is in preview |
| PDF, image, crosstab export | Markdown download; whole-artifact ZIP for Editors and spreadsheets as xlsx (in preview) | Less: no PDF or PowerPoint |
| Mobile app | Phone-friendly web; iPhone app in test distribution | Less: no Android app |
| Revision history | Immutable versions and comparison | Same |

## Limits to know

| Today | What to use instead |
|---|---|
| A report cannot lend its own data access to readers who have no access to the tables; in per-reader mode each reader needs their own grant. | Grant readers the tables through a data package with a row rule, or use shared mode under a service account when everyone may see the same numbers. |
| Shared report data has no refresh schedule; it recomputes at publish, on request and in screen mode. | Per-reader data (computed on open), approved metrics that refresh on open (in preview), or a service account publishing a new version on a schedule. |
| No scheduled email subscriptions and no PDF or PowerPoint export. | Watches to chat channels, webhooks into company systems, Markdown download. |
| Readers cannot explore freely (drag fields, build views); they use the filters the author declared. | Ask Agnes about the report, have an agent build a new report, or use a hosted [data app](../capabilities/data-apps.md) for free-form input or editing data. |
| Each query has a row limit set by an admin and an artifact has a maximum number of queries; a result over the limit shows an error, never partial data. | Aggregate in the query; put large detail tables in a hosted data app. |
| Guests from outside the organisation cannot be invited to artifacts with live data. | An artifact without live data, or a public snapshot of a shared report. |
| Live data needs sign-in; the only exception is an author-enabled, read-only public snapshot of a shared report on a password-less public link, without filters. | Sign-in through the organisation's SSO, or the public snapshot where it is enough. |
| The iPhone app is distributed as a test build; there is no Android app. | The web, which adapts to phones. |
| No simultaneous editing of one document; each Editor has a private working copy. | Passage comments and successive versions; spreadsheet artifacts (in preview) share one working draft. |
| A per-reader report computes each reader's numbers when they open it and shows them as each query finishes. | Returning readers see their last numbers at once; faster opening and prepared numbers are in preview. |
| No automatic import of BI workbooks. | An agent rebuilds each report on the same tables. |
| Artifacts and many capabilities above are off until an admin enables them on the instance; Artifacts needs a separate reader host and an object store. | Confirm the enabled feature set with the instance operator. |
