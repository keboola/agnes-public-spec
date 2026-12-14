# Data connectors

## Summary

Agnes connects to data warehouses, SaaS systems and document systems through built-in connectors. Table sources feed the governed catalog (see [data-access.md](data-access.md)); document sources feed **Collections**, which are searchable document corpora (see [data-documents-and-search.md](data-documents-and-search.md)). All table sources share one query, distribution and access path. Connections are created and managed by admins from a guided "Add source" flow, the CLI or the API; their credentials are stored encrypted and are never shown again after saving.

## Who uses it

| Role | What they do |
|---|---|
| Administrator | Adds connections, stores credentials, picks tables or folders, sets schedules and query modes, monitors sync runs. |
| Analyst and business user | Sees the result: tables in the catalog with their freshness, documents in Collections, and clear messages when a source refuses a read. |
| IT / identity admin | Provides a service account or app registration with read access in the source system. |

## What you can do

### Supported sources

| Source | Kind | What it brings | How data arrives |
|---|---|---|---|
| Keboola | Warehouse / data platform | Buckets and tables as synced copies, scheduled exports or live tables; also metric definitions and glossary terms from Keboola's semantic layer | Scheduled pull (full refresh, incremental, partitioned), "on change" detection, whole-table export, or live query; several projects per instance |
| Google BigQuery | Warehouse | Live tables, scheduled materialized SQL results | Live query under a scan cap; materialized SQL on a schedule; optional per-person passthrough identity |
| Snowflake | Warehouse | Live tables and materialized SQL results; semantic definitions | Live query through a SQL warehouse, or scheduled materialization |
| Databricks | Warehouse / lakehouse | Materialized SQL results, live per-query execution, Unity Catalog metric views as semantic-layer metrics | Scheduled materialization on a SQL warehouse; live statements under a returned-bytes cap |
| Atlassian Jira | SaaS | Issues, comments, attachments, changelog, issue links, remote links and organizations as tables | Near real time from signed Jira events, with periodic consistency checks |
| Claude Enterprise | SaaS usage | Per-person token usage and activity from the Claude Enterprise Analytics API, as a data package where each person sees only their own rows | Scheduled pull |
| Microsoft SharePoint | Document system | Documents from chosen sites, libraries or folders as Collections, with optional permission following and optional anonymisation | Scheduled crawl of changes plus change notifications; per-folder on-demand reindex |
| Google Drive | Document system | Google Docs of one shared folder (optionally recursive) as a Collection | Scheduled full-folder read; unchanged documents left alone, removed documents removed |
| Confluence Cloud | Document system | Pages of one space as a Collection, with links back to the originals | Scheduled sync with a service account (default every six hours), "Sync now" on demand |
| GitHub | Document system | Markdown files from a public or private repository branch as a Collection, with links to the indexed revisions | Scheduled or on-demand sync. A private repository uses a GitHub App with read access to that repository. Collection grants govern access to the indexed documents. |
| Upstream MCP servers | Tools / SaaS | Data exposed by an external MCP server, materialized into tables | Materialized by an admin per source or per tool |
| Files (CSV, Excel, PDF, Markdown, text, office documents) | Upload | CSV and Excel files become tables that can be added to a data package; documents become searchable Collection files | Uploaded in the Library or a chat; stays as uploaded until replaced |
| Agnes itself | Internal | The instance's own usage, telemetry and audit tables through the same query path, row-filtered per person | Maintained by the instance |

In preview (available only where an admin enables them): per-reader permission-checked pilots for SharePoint, Google Drive, Confluence Cloud and HCL Domino document sources, and a guided Confluence knowledge import.

### Common admin actions

- Add a source in four steps: connect, choose tables, bundle into a data package, share.
- Test a connection with its stored credential before saving.
- Register only the tables needed; a source with thousands of tables does not flood the catalog.
- Pin a table to a specific connection on a multi-project instance, and move it to another connection on the next sync.
- Set per-table sync schedules and query modes; set server-only for data that must not leave the server.
- Watch sync status per source card, open run logs, cancel a running sync.
- For document sources: pick folders, choose a sync schedule, choose a read model (collection-level access or per-document permissions for SharePoint), preview anonymisation on a sample before crawling.

### How sync behaves for users

- Tables show their query mode and last sync time; live tables say "Live".
- A sync replaces data atomically; a failed sync leaves the last good data in place and reports an error to admins.
- Tables a cancelled sync had not reached keep the data of their last finished sync.
- Keboola materialized exports retype the result to the source's real column types.
- Jira tables update within moments of a change in Jira.
- Document sources keep their Collection current on the crawl schedule; a person who reads a SharePoint-fed Collection can reindex a single folder on demand and sees a "Files up to date as of" time per folder.
- A document source that cannot read its full inventory keeps existing documents rather than deleting them; a large unexpected disappearance needs an explicit "Remove them and sync" confirmation.

## Governance and security

- **The connection's own principal is the real boundary.** Agnes reaches a source as the service account, token or workload identity configured on the connection, and that principal's permissions in the source system limit what can be read. Agnes governs who may reach a connection and its tables; it does not scope inside the upstream system. To restrict a group to part of a source, scope a narrower connection at the source.
- **Per-person identity where supported.** BigQuery passthrough runs every read as the person; SharePoint's document read model shows each person only the documents they can open in SharePoint.
- **Encrypted credentials.** Connector credentials, MCP secrets and connection secrets are encrypted at rest with an operator-held key. Without that key configured, Agnes refuses to store a credential instead of storing it in plaintext, and the Add source button is disabled with a notice.
- **Credential egress control.** A connector cannot aim a stored credential at an arbitrary host: extensions, credential references and destination hosts are separately allowlisted.
- **Signed inbound events.** Jira webhooks and SharePoint change notifications are verified before they are processed.
- **Identifier validation.** Source, bucket and table identifiers are validated before use; invalid ones are skipped and logged.
- **Fail loudly, not empty.** A semantic or document sync that cannot fetch records an error and imports nothing, so a failed fetch is never mistaken for "the source is now empty".
- **Audit.** Connection changes, credential changes and sync runs are recorded.

## Available on

| Surface | Capabilities |
|---|---|
| Web app (admin) | Data sources page with "Add source", source cards, Tables, Sync, Instance secrets, anonymisation preview |
| CLI | Connection create/list/secret/mode, table registration and update, sync trigger and cancel, SharePoint scope and folder reindex commands |
| MCP | Admin table registration and update tools, source connection listing, Collection reindex for readers |
| REST API | Source connection, table registration, sync and webhook endpoints |

## Deployment notes

- Connectors run inside the instance; no separate ETL product is required.
- Some connectors, SharePoint among them, are switched on per instance in the admin instance settings before they appear in the Add source flow.
- An instance with no warehouse behind it is valid: files and uploads alone can populate the catalog and Collections.
- An instance without internet access can run its warehouse connectors from mirrored components.
- Several sources (Google Drive and Confluence service-account connections, GitHub repositories, document per-reader pilots) require the Postgres application-state backend.
- Large document estates have their own sizing guidance; see [../architecture/deployment.md](../architecture/deployment.md).
- Optional OCR of scanned PDFs runs in an isolated runner with no source credentials and no publication rights.
