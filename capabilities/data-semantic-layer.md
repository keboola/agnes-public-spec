# Semantic layer: metrics, definitions and glossary

## Summary

The semantic layer holds the organization's agreed meaning of its data: **semantic models** (which datasets exist, how they relate, which metrics are computed from them), **metrics** (with grain, dimensions, synonyms, SQL, variants and caveats), and **glossary terms** (short authoritative definitions of business words). Agents read these definitions before writing a query, so "monthly recurring revenue" or "active customer" means the same thing in every answer. Business rules can be encoded as constraints that are checked against a query, and every query result is checked against the layer after it runs.

Models are stored in the open, vendor-neutral Apache Ossie semantic model format, so they can be imported from and exported to other tools.

## Who uses it

| Role | What they do |
|---|---|
| Business user and analyst | Looks up a metric or term, asks the agent to use the registered definition, checks the Sources and Assumptions on an answer, reports an answer that looks wrong. |
| Model author | Builds a model with the agent in the web model builder, or maintains models in git. |
| Administrator | Connects semantic sources, publishes or reviews submitted models, reviews feedback, monitors coverage and health. |
| AI agent | Reads definitions and glossary terms first, validates SQL against modelled data, cites the metrics it used. |

## What you can do

**Find and read definitions**

- Browse semantic models, all metrics and the glossary from the Library's Definitions view.
- Open a metric: description, type, unit, grain, tables used, dimensions, synonyms, the SQL that calculates it, ready-made variants, and notes with caveats; jump to the model it belongs to.
- Search metrics, glossary terms, tables and documents together from one search.

**Get answers that use the definitions**

- The agent looks up registered metrics and glossary terms on its own and is instructed to use them rather than invent a calculation; when a term is undefined it says so or asks.
- In every agent session (web chat, named agents, Slack, CLI chat and the agent API) the agent knows which models the person can read, without being told.
- Answers with figures in the web chat show a **Sources** row (tables, metrics, glossary terms, documents and memory items the answer relied on; a source nothing actually ran on is marked unverified) and, where relevant, an **Assumptions** toggle listing choices the agent made on its own judgment.
- Agreed definitions from a conversation can be submitted for everyone: an admin's submission takes effect immediately, anyone else's goes to review.

**Validate queries against modelled data**

- Models can carry constraints, for example a required filter such as "net revenue excludes cancelled and returned orders".
- A query can be checked before it runs (web agent, CLI or MCP tool): constraint violations, metrics whose only definitions target another SQL engine, and the objects the query references.
- After every successful query the same check runs automatically and attaches an advisory only when there is something to say (an error-severity constraint violation, or a metric with no expression for the engine that ran). The check never changes rows, status or results and never fails a query.
- Rules that cannot be checked before running are returned as post-execution checks for the reader, not guessed as violations.

**Build and import models**

- Build a model with the agent in the web model builder: describe what it should answer, the agent drafts datasets and metrics beside the conversation, edit by hand, then publish (admins) or submit for review (everyone else).
- Link a published model to a data package so everyone who receives the package also receives its definitions.
- Sync models from semantic sources: a git repository (with a path pattern), documents uploaded through the admin API or CLI, or a connected platform: Keboola's metric and glossary layer, Snowflake semantic definitions, and Databricks Unity Catalog metric views.
- A metric written in a language Agnes cannot execute (for example DAX) is kept as a readable definition and is never run; asking for its number shows the definition and says it cannot be calculated, never 0 or empty.
- Export models in the Ossie format.

**Keep the layer honest**

- Report an answer that looks wrong from the chat ("flag it as a semantic-layer issue") or the CLI; the report carries the question, SQL, metric and comment and goes to admins for review. The agent asks before filing.
- Admins see per-source sync status and counts, orphaned definitions from removed connections, coverage gaps (tables without metrics or glossary), definitions that exist but are not linked to their source, and layer health.
- Imported models are read-only in Agnes; the source system stays the owner, and a sync prunes only the definitions that source itself contributed.

**In preview** (off unless an admin enables metric governance or the related option):

- **Metric owners and approvals**: an owner or admin signs off on the exact contract behind a metric (table, aggregate, always-applied filters, allowed dimensions and time grains, maximum age of a number). Approval states are approved, lapsed (the definition changed since) or none. Owners receive proposed changes, wrong-answer reports and source gaps for their metrics.
- **Certified queries**: parameterised read-only queries that answer one business question, certified by their owner against an expected result. States are certified, stale (SQL, parameters, inputs or owner changed) or uncertified. Queries used by artifacts are re-run daily as their owner and compared with the expected result; the owner is notified when the check starts failing and when it passes again. Anyone runs a certified query as themselves, with only typed parameter values supplied and the SQL never altered; a row-filtered run says the number is the caller's slice.
- **Certification requests**: ask for a metric or number to be certified; duplicate requests become votes; admins resolve each one.
- Power BI models (model file or TMDL project) imported through the newer Ossie version; Power BI roles are kept beside the model but not enforced.
- Reviewed caveats and corrections added in Agnes to a model owned by another system, and links between model datasets and catalog tables.

## Governance and security

- **Access follows grants.** A person sees a model through a data package grant or a direct grant on the model; query validation consults only the models the caller can read.
- **Certified results never widen access.** A certified query runs as the caller with the caller's own table access and row policies; a person sees only queries whose every table they can read. Certification runs as the query's owner, never as the admin who certifies, so the reference result is what the owner may see.
- **Placeholders are values only.** A certified query placeholder can stand only for a value (comparison, IN list, range bound, function argument), never for a table, column or sort order, and is typed with optional allowed values or ranges.
- **Review before publication.** Non-admin model submissions and definition changes go through admin review; owners decide changes to their own approved metrics; nothing is approved automatically on an owner's behalf.
- **Git sources are contained.** A git semantic source reads only the files its pattern matches inside its own clone.
- **Audit.** Publishing, approvals, revocations, certifications and source syncs are recorded.

## Available on

| Surface | Capabilities |
|---|---|
| Web app | Definitions (semantic models, all metrics, glossary), model builder, admin semantic layer page with sources, coverage and health; metric catalog and certified queries in preview |
| Web chat and other agent surfaces | Definition lookup, validation, Sources and Assumptions on answers, wrong-answer reports |
| CLI | Catalog of metrics, glossary search, unified search, semantic model context and validate-query, feedback submit, admin semantic source commands; certified query and metrics commands in preview |
| MCP | Glossary search, semantic context, semantic model search, query validation, metric list and get, feedback tools; certified query tools in preview |
| REST API | Semantic models, context, validation, sources and feedback endpoints |

## Deployment notes

- The layer is part of every instance; no separate semantic server is needed.
- Semantic sources refresh on a schedule; a failed fetch records an error and changes nothing.
- Keboola's semantic layer sync needs an additional token on the connection; each connection's definitions are kept apart from the others.
- Approvals, certified queries and feedback require the Postgres application-state backend.
