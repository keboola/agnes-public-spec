# Governed data access

## Summary

Agnes gives people and AI agents governed, SQL-level access to an organization's data. Administrators register tables from connected sources, bundle them into **data packages**, and grant packages to groups. Every read, from any surface, is checked on the server against the caller's own grants. Analysts query the same governed catalog from the web chat, the command line, Claude Code, Codex or any MCP client, and each table declares where its data lives and how fresh it is.

Core ideas:

- **Catalog**: the registered tables a caller may see, with columns, descriptions, example questions, caveats ("good to know"), sample rows, size, row count and last sync time.
- **Data package**: a named bundle of tables (for example "Sales" or "Finance") that is the unit of granting.
- **Stack**: the set of packages, memory domains and other resources a person's agents use. Granted packages are either added automatically or added by the person.
- **Query mode**: per table, whether the data is copied (`local`), produced by a scheduled server-side query (`materialized`), or queried live in the source (`remote`).
- **Server-only**: a distribution flag; the table is queryable but never copied to a laptop.

## Who uses it

| Role | What they do |
|---|---|
| Data analyst | Pulls governed data to a laptop, queries locally or on the server, takes filtered snapshots of large live tables, works in Claude Code or Codex. |
| Business user | Asks questions in web chat, Slack, Microsoft Teams or other surfaces; the agent queries on their behalf with their access. |
| Administrator | Registers tables, chooses query modes and sync schedules, builds and grants data packages, sets cost caps, checks what a person can reach. |
| AI agent | Queries through the same governed tools, bounded by its owner's and caller's access. |

## What you can do

**Discover**

- Browse the Library: data packages, files, memory, definitions, with search across names, descriptions and table names and ids.
- Open a package to see its tables, descriptions, example questions, gotchas, last update, size and availability (copied locally or not).
- Open a table page: columns and types, nullability, a preview of real rows, query mode, row count, size, last sync time, and an "Ask Agnes" button that starts a chat from that table.
- See whether a row or column policy applies to a table and why it shows you no rows; package pages that mark restricted tables and masked columns before a query is run are in preview.
- Search one box across documents, memory, metrics, glossary terms and tables together.

**Query**

- Run read-only SQL from the web chat agent, the CLI, MCP tools, or the REST API.
- Default "auto" scope: a query runs locally when the table is on the laptop and transparently re-runs on the server when it is not, saying where it ran. An explicit local-only scope refuses to leave the machine; an explicit remote scope always runs on the server.
- Query live warehouse tables (BigQuery, Snowflake, Databricks, Keboola) without copying them; each warehouse executes its own statements under its own cost control.
- Take a filtered **snapshot** of a large live table (selected columns and rows, or the result of a query) and join it locally with other data. Snapshots carry an expiry and are re-checked against the caller's current access on each sync.
- Run certified queries by name with parameters (in preview; see [data-semantic-layer.md](data-semantic-layer.md)).
- Ask the agent to check a query against the semantic layer before running it.

**Distribute**

- `agnes pull` copies the caller's permitted packages to the laptop as columnar files and rebuilds local views over them; only changed files are downloaded.
- Packages are granted as **Automatic** (always copied for CLI users) or **Optional** (the person chooses "Download locally"). A package can be marked "Coming soon" until published.
- Optional object-store distribution serves downloads from the organization's object storage instead of from the server, with the same access checks.

**Administer**

- Register tables from a guided "Add source" flow, the Tables admin page, the CLI or an admin MCP tool; bulk-discover tables from a connected project.
- Choose per table: query mode, server-only, sync schedule, connection (for multi-project instances).
- Build data packages, add descriptions and example questions, and grant packages to groups.
- Cancel a running sync; see per-source sync status and run logs; see disk use per source on the admin dashboard.
- Run "Access by person": see exactly which tables a person reaches and how many rows each row policy leaves them.

### Query modes

| Aspect | `local` | `materialized` | `remote` |
|---|---|---|---|
| Where the data lives | Copied from the source on a schedule | Result of an admin-registered SQL query, run on a schedule | Stays in the source warehouse |
| Who runs the query | Local engine (laptop or server) | Local engine (laptop or server) | The source warehouse, on demand |
| Freshness | As of the last sync | As of the last scheduled run | Live |
| Copied to laptops | Yes, unless server-only | Yes, unless server-only | Never |
| Cost | Free after sync | Free after each run | Per query, under a scan cap |
| Typical use | Reference data, daily facts | Aggregates, daily snapshots, recent windows | Very large or residency-restricted tables |

### Freshness and sync behaviour

- Sync schedules per table: fixed daily time, every N minutes or hours, cron expressions, manual only, and (for Keboola) "on change", which checks cheaply and downloads only when the source reports a change.
- A sync completes before readers see its data, so they never see a half-written state.
- Jira data arrives in near real time.
- Table pages and the CLI show the last sync time; a failed or skipped sync shows in place of the "Live" label for live tables, and failed rebuilds surface as table errors and operator alerts until a later sync succeeds.

### Cost and safety caps on live queries

- BigQuery: a dry-run cost estimate runs before any query; a statement over the per-query scan cap is refused before it runs.
- Databricks: returned bytes are capped and a truncated result is refused rather than returned short.
- Keboola live tables: a row-count ceiling refuses scans of very large live tables with a pointer to materialized registration.
- A statement may not mix two remote engines; materialized scheduled queries have their own cost cap.
- Snapshots and auto-snapshots estimate their scan first and refuse over the cap with a narrower command suggested.

## Governance and security

- **Server-side, on every surface.** Table visibility is decided by one authority and re-checked independently at every read surface: the sync manifest, file download, catalog, schema, sample, scan, per-table MCP tools, the query API, metrics and knowledge search. The manifest never lists a table the caller cannot access, and the download endpoint re-checks rather than trusting the manifest.
- **Grants are to packages, not tables.** Analyst access to tables is package-mediated (plus tables derived from collections the person holds and tables owned by apps they own). A package edit reaches every holder on the next request.
- **Read-only SQL.** The query API is read-only, cannot read server files or reach remote locations, and answers only over registered tables the caller may read, including when a warehouse table is referenced by its own path.
- **Row and column policies.** An optional admin-attached policy filters rows and masks columns by the caller's identity on every server-side read; the caller is always told they got a slice. See [governance-access-control.md](governance-access-control.md).
- **Distribution follows access.** When a person loses access to a table, or a table becomes live or server-only, the local copy is removed at the next `agnes pull`. Snapshots of policy-filtered data are blocked when the policy or the caller's groups change.
- **Per-person warehouse identity (BigQuery).** A BigQuery connection or a single table can run in "passthrough" mode: every read runs as the person under their own connected Google account, so BigQuery's own IAM, policy tags, masking and row access policies apply per person and Agnes can only narrow them. Passthrough keeps no shared or materialized copy; anything Agnes cannot run as the person is refused, never silently run as the service account. In preview, an administrator can instead bind a service account to a dedicated Google service account that one hosted app alone may use, through workload identity federation with no stored key and no grant to the instance's own Google identity.
- **Honest refusals.** A table that exists but is not shared returns "Not shared with you yet" with a request to copy for an admin; an unknown one returns "not found". The refusal carries only the id the caller sent, never the object's name.
- **Requesting access.** Where an admin has configured an approval destination, package and table pages show **Request access**; the request goes to the organization's own approval process, and Agnes never grants access itself.
- **Usage tables.** Agnes's own usage tables (sessions, telemetry, audit) return only the caller's own rows unless the caller is an admin on a full-admin credential, with a scope note on every result.
- **Audit.** Reads that return data content (queries, samples, downloads, exports) are recorded in the audit log. See [governance-audit-and-compliance.md](governance-audit-and-compliance.md).

## Available on

| Surface | Capabilities |
|---|---|
| Web app | Library, data package and table pages, preview data, Ask Agnes, access requests, admin Tables, Data sources, Sync and Access pages |
| Web chat, Slack, Microsoft Teams | Agent queries on the person's behalf, restricted-table cards with Request access |
| CLI | `agnes pull`, `agnes query` (auto, local, remote scope), `agnes catalog`, `agnes schema`, `agnes snapshot`, `agnes library`, admin table registration and sync control |
| Claude Code, Codex | Workspace with pulled data and local views, plus the MCP tools |
| MCP (any client) | Catalog, schema, describe, query, effective-access and library tools |
| REST API | Catalog, query, manifest, scan, sample and admin registration endpoints |

## Deployment notes

- All of this runs inside the self-hosted instance; data copied by connectors is stored on the instance's data disk, and live tables never leave the source warehouse except as query results.
- Warehouse credentials are configured once per connection by an admin and stored encrypted; analysts never need warehouse credentials of their own (except for BigQuery passthrough, where each person connects their own Google account).
- Local querying uses an embedded analytical engine on the laptop; no local database server is required.
- An optional lakehouse mode on the server gives concurrent reads of consistent snapshots; switching modes never re-syncs sources.
- Some features (per-table passthrough overrides, several admin views) require the Postgres application-state backend, which is the default for new installations.
