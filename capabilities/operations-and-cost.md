# Operations, Cost and Notifications

## Summary

Agnes measures what AI costs instead of estimating it: every LLM call, from chat, agents or server-side work such as extraction and builders, is recorded once with its token counts and priced at the rates of the model that actually served it. Spend is bounded by a daily AI budget per person, a monthly token cap per agent and a per-run budget, and every refusal says which limit it hit. People see their own usage and sessions, admins see the whole instance, and operators get health and coverage views of session telemetry, structured logs, Prometheus metrics, opt-in trace export and an opt-in daily export of operating numbers, with no third-party analytics vendor. A single Inbox, with email, chat and iPhone push delivery, carries what needs a person, including failures of built-in jobs, disk pressure and issue reports filed through **Report a problem**.

## Who uses it

- **End users and analysts**: see their own AI spend, sessions and Activity; receive Inbox notifications and push; report problems and follow them up.
- **Agent owners**: set and raise an agent's run budget and monthly token cap; are told when runs stop at a budget.
- **Teams that answer reports**: triage, reply to and resolve issue reports assigned to them.
- **Admins**: set budgets, grant a person extra budget for a day, read cost and usage across the instance, watch telemetry health, built-in jobs, server resources and the admin queues in their Inbox.
- **Operators** (whoever runs the instance): scrape metrics and health endpoints, ship structured logs and traces to their own tools, receive the daily ops export.
- **External systems**: an organization's own support tracker or chat tool through Issue Connectors; a product-analytics receiver for usage events; an OTLP collector.

## What you can do

### LLM cost accounting per call

- One price list, aware of each model and of prompt caching, turns token counts into dollars everywhere in the product, so every surface reports the same figure.
- Every LLM call, chat and server-side work alike, is recorded as a priced record with the kind of work, its purpose, the person, the agent and the conversation, together with the rates it was priced at, so any figure can be checked.
- Uncached input, output, cache reads and cache writes are recorded separately.
- Chat cost per session and model is a measurement from recorded calls, not a model; turns that used several models are marked as such, and incomplete accounting is reported as partial or unavailable, never as zero.
- An unknown model is priced at a conservative default and the record says so; where per-task model routing (in preview) is used, an admin can set a price for a model the table does not know.
- Admins read cost grouped by kind of work, agent, person, model or purpose from the CLI, the API and their own Claude connector; an agent run cannot read it.

### Budgets and limits

- **Daily AI budget per person**: one dollar amount for everyone, covering their chat messages and the agent runs they start. When it is spent, the next message is refused until midnight UTC.
- **Extra budget for a day**: an admin can add to one person's budget for the rest of the UTC day, with a reason; it ends on its own, can be replaced or removed, and changes are audited. Protected accounts can be restricted to super admins.
- **Agent monthly token cap**: set on the agent itself; a cap of 0 blocks every run and is shown as such.
- **Run budget**: a run that reaches its budget stops and is recorded as stopped for that reason, never as a generic engine error. Each model answer is limited to what is left, so a run stops within its budget instead of overshooting. The agent's page shows how many runs stopped at a budget recently, what applies and quick options to raise it.
- Scheduled workflows and some extraction jobs carry their own time and cost limits.
- Daily-cap refusals are counted per person and surface for operators.

### Usage reporting

- Every person has an Activity center with their own sessions, skills used and activity charts; charts expose their data as accessible tables.
- Usage data is queryable as ordinary tables through a built-in usage data package: people see their own sessions, telemetry events, turns, LLM calls and audit trail; admins see everyone's. An admin can optionally make an instance-wide session and event view readable by every signed-in person, with other people's private sessions excluded.
- Admins export every person's usage for a date range.
- **Product events** (where an admin enables them per instance): one line of metadata per action, such as a message sent, an answer completed, an artifact shared or an agent run finished, with timing, tokens and outcome, sent in batches to a receiver the admin names. Events never contain content, people appear as a hash plus an email domain (or not at all when the admin turns person attribution off), and events are deleted after a retention window. A status view, a test send, export and backfill are available.
- **Claude Enterprise usage**: an admin can bring per-person token usage and engagement from a Claude Enterprise organization into Agnes as tables, refreshed on the sync schedule, with row access so each person sees only their own rows. Usage counts only, never prompt or reply text.

### Session telemetry and its health

- `agnes telemetry enable` makes Claude Code and Codex send their sessions to Agnes as they happen, from any folder, with a token only the telemetry endpoint accepts. Admins can require it for groups; onboarding and updates then keep it on. Google's Antigravity CLI sends its sessions the same way once `agnes telemetry enable --client antigravity` prints the lines for the person's shell profile; it sends no prompt or answer text, so its sessions show turns, tools with their outcome, the model and token counts.
- What is sent: prompts, answers, tool calls with content, token counts and the client's operating system. A person can mark a session private, which erases its content on the server and keeps only counts, models, timing and which tools and skills were used; a workspace policy can mark sessions there private from the start.
- Claude Cowork conversations arriving the same way, when the Claude organization enables monitoring and the Agnes admin accepts it, are in preview.
- Sessions are readable by the person in their Activity center and by instance admins; the person can download their own session.
- Quiet sessions are analysed for task and outcome (an admin can turn this analysis off).
- **Telemetry health** (on by default) answers for any period whether the receiver refused anything, whether the server is keeping up, and who is covered: senders, people required to send who never did, sessions arriving through shared tokens, and unauthorized requests with the client and reason. It also states plainly what no count can see. Telemetry from a tool Agnes does not recognize is never dropped: its batches are kept for seven days within a size cap the admin sets, health lists the tool by name, and its sessions appear once Agnes recognizes that tool. A tool that follows the OpenTelemetry GenAI conventions shows its sessions right away, labelled as unrecognized, until then.
- Assigning sessions from shared tokens to accounts, identity hints and paging, and choosing where telemetry is sent per person are in preview.

### Monitored indicators (in preview)

- Ask Agnes to monitor a business number, such as margin against plan, from an existing metric or a number published by a report or Artifact; follow a shared indicator set and add personal ones.
- An agent assesses each number in its business context daily by default or on the owner's schedule, or on **Evaluate now**; reading results never starts a run. Missing plan data is never invented, and missing, old or failed data is shown explicitly.
- A continuing concern stays one finding; acknowledge or snooze it for yourself. Findings reach the Inbox and Home.
- Following a shared set never grants access to its sources.
- Connected external agents see followed priorities and new findings at session start and manage monitoring on the person's instruction through `monitoring_*` tools; reading a finding never acknowledges it.

### Notifications

- **Inbox** with two tabs: **Needs you** (access requests, expiring artifacts, approvals, questions from agents, items for metric owners, reports waiting on you) and **Updates** (mentions, shares, report replies, finished jobs). Items open in a side panel so the work is done without leaving the list.
- A notification describes the event only and never repeats the text of a comment, request or answer. People are shown by name, never by email address.
- Admin queues (Store submissions, agent shares, issue reports, semantic-layer proposals, certification and data requests and more) appear as items; when any admin handles one it is marked handled for all, with how it ended.
- Notifications are private to their recipient and kept for 90 days.
- The same messages go by email, Slack or Telegram where the instance sends them; Google Chat direct messages are in preview.
- **iPhone push notifications** (where an admin enables them per instance): an answer is ready, an approval or question is waiting, or something new arrived in the Inbox. Lock-screen text is limited to fixed lines and titles the person may open; a few reversible in-app approvals can be answered from the notification, while anything that sends, shares, deletes, spends or runs code always requires opening the app. Each phone chooses everything or only what needs the person, and revoking a sign-in stops its phone at once. An admin report shows how approvals and questions ended and how push was used.
- `agnes notifications` and the `notifications_list` MCP tool read the same Inbox; an agent's own token cannot read a person's notifications.

### Report a problem (where an admin enables it per instance)

- **Report a problem** in the Help menu attaches the page, the chat, the version, the browser, recent errors and, by default, a screenshot the person can turn off. A chat agent can file a report and include a chosen file or chart. The CLI files reports with an optional summary of the CLI setup.
- **My reports** lists a person's reports with their conversations, search, filters and status; colleagues can be added as participants.
- Reports can be routed by triage to one of the organization's teams, to coordinators, or to the operator's support team; teams reassign with a reason, mark a report waiting on the reporter, or mark duplicates.
- **Issue Connectors** link an external support tracker or chat feed, with rate limits, pause and resume, a stalled-feed indicator and token rotation.
- An automated first answer can resolve simple reports; any reply or **Ask for a person** reaches a human.

### Ops export (where an admin enables it per instance)

- Once a day Agnes computes operating numbers (LLM spend and errors, sessions, tool and action counts, extraction runs, issue counts, people counts, memory-loop health, daily state, chat settings and feature switch values) and writes them to a storage bucket the operator chose.
- Rows carry opaque ids only, no content; private conversations' turns are left out. An admin can turn the recent-row lists off and send older days on purpose.

### Metrics, logs, health and traces

- Every server process exposes standard Prometheus metrics and liveness and readiness health endpoints, meant for internal scraping behind the operator's network boundary.
- Production logs are structured JSON with severity, service, environment, replica and request id, ready for any log collector.
- Opt-in OpenTelemetry trace export sends one span per LLM completion to a collector the admin names, over HTTPS to public addresses only; whether prompt content is exported is governed by an explicit content policy.
- Per-route API worker load measurement is in preview.
- Server errors show a request reference a person can quote in a report.
- No data is sent to any third-party analytics or error-tracking vendor.

### Server resources, disk guard and built-in job alerts

- The admin dashboard has a **Server resources** card: data disk used and free, size of synced copies per source, memory and CPU, with a warning and a "Data disk almost full" item before the disk fills; `agnes admin resources` prints the same.
- **Disk guard** (in preview): a table sync that would not fit on the disk waits instead of failing, other sources keep syncing, admins are told in their Inbox (and optionally by webhook), and the waits are audited.
- **Built-in jobs**: admins see every scheduled built-in job with its schedule, last run and last failure. When a knowledge or memory job fails or finishes with errors, every admin gets one Inbox item that closes itself on the next successful run.

## Governance and security

- **Per-person scope**: people see only their own usage, sessions, notifications and reports unless they are admins; a session marked private loses its content on the server.
- **Budgets fail closed**: a spent daily budget, a zero token cap or an exhausted run budget refuses the next call, and the refusal names the limit.
- **Audit**: budget changes, extra budget grants, disk-guard waits and admin actions on queues are recorded in the audit log.
- **No content in reporting**: product events, the ops export and usage statistics carry metadata and counts, not prompts, answers or documents. Claude Enterprise usage brings counts only.
- **Operator-controlled destinations**: product events, ops export and traces go only where an admin configured them; credentials for those destinations are stored encrypted, not in settings.
- **Push privacy**: lock-screen content is limited, high-risk approvals cannot be answered from a notification, and a notification for a different signed-in account is ignored.
- **Internal endpoints**: metrics and health endpoints are documented as internal-only and must not be exposed publicly.

## Available on

| Surface | What is available |
|---|---|
| Web | Activity center, Inbox, My reports, Report a problem, agent budget controls, admin cost and usage views, telemetry health, built-in jobs, server resources, per-person extra budget, Home monitored numbers |
| CLI | `agnes telemetry`, `agnes notifications`, `agnes issue`, `agnes push-devices`, `agnes query` on usage tables; admin telemetry (cost, LLM calls, health, identities), daily budget, product events, ops export, resources, scheduled jobs, issue connectors, push secrets |
| MCP | `notifications_list` and read state, `report_issue`, issue queue tools, `monitoring_*`, telemetry status and admin telemetry health tools, admin LLM cost and settings change history (a person only, never an agent run) |
| REST API | Admin cost, usage and telemetry endpoints; notifications; issue reports; per-person usage export |
| Slack / Telegram / email | Notification delivery where configured |
| Google Chat | Notification direct messages (in preview) |
| iPhone app | Push notifications with actions for low-risk approvals, Inbox badge count |
| Claude Code / Codex / Antigravity | Session telemetry into the Activity center (Claude Cowork in preview) |
| Operator tooling | Prometheus metrics, health endpoints, JSON logs, OTLP traces, daily ops export |

## Deployment notes

- Cost accounting, budgets, the Inbox, session telemetry with its health page, built-in job alerts and the server resources card work on every instance; the per-call ledger and several usage tables require the Postgres app-state backend.
- An admin enables per instance: Report a problem and its triage, product events, the ops export, iPhone push notifications (needs an Apple push key stored in the server vault), and Claude Enterprise usage (needs an Analytics API key from the Claude organization owner).
- In preview: monitored indicators, disk guard, Google Chat notifications, Claude Cowork telemetry, per-task model routing, per-route worker load metrics, and several telemetry identity tools.
- Email delivery needs SMTP configured on the instance.
- The daily budget per person is an instance setting; most other limits and destinations are instance settings an admin changes without a restart.
- Same code on the managed cloud and on customer infrastructure; observability uses open standards (Prometheus, JSON logs, OTLP) so operators plug in their own stack.
