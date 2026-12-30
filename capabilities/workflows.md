# Agentic workflows

## Summary

Agentic workflows (in preview) turn a repeating business process into a declarative definition: a goal, what starts it, the agents, people and channels it uses, and the steps it takes. A workflow is stored as a workflow artifact with versions, sharing and comments, and it is validated before it can be saved, so a missing agent, a message aimed at the wrong place or an unbounded loop shows up while writing, not in production. Agents decide freely inside a step, but the shape of the process and everything it may do outside Agnes are fixed in the definition: agent steps only read, writes go through explicit action steps with approvals, and destinations never come from an agent's answer. A version runs only after its owner checks readiness and activates it, and every run is recorded step by step with its sends, approvals and costs.

## Who uses it

- **Workflow owners**: anyone signed in who holds Create workflows (every instance gives it to Everyone) can write a workflow and becomes its owner; only the owner activates, runs live and hands it over.
- **Editors and readers**: sharing follows artifacts; an Editor saves new versions and starts test runs, a Reader opens it.
- **Approvers and task assignees**: named people (or people resolved from a role) answer questions and approve exact actions from their Inbox, even without access to the workflow.
- **Deputies**: people the owner names until an end date to watch runs, pause and resume, answer approvals routed to the owner and rerun failed runs.
- **Lenders**: people whose connection or agent a workflow uses, who consent explicitly.
- **Admins**: turn workflows on, set limits, choose which groups may create workflows, and operate service workflows that keep the instance itself running.
- **External systems**: start runs with signed calls (generic, GitHub or Linear signatures), Jira issue events, and receive signed run events.

## What you can do

### Define a workflow

- Describe a process in plain words and let the designer build it: **New workflow** creates an empty draft and opens it in a diagram with the designer chat beside it, which builds the steps and asks only about what it could not work out.
- Start from a curated gallery of templates grouped by department; a template that needs something not enabled on the instance says what.
- Edit in the diagram without YAML, or as YAML with problems listed by line as you type, or with structured edit operations previewed before saving.
- Import a BPMN 2.0 diagram into a draft: tasks, exclusive and parallel gateways and sub-processes are carried over; elements that cannot be (timers, messages, boundary events, unbounded loops) are listed with the reason, and people or agents become placeholders to fill in. The file is treated as untrusted input.
- Validate at any time: every problem comes with a code and its place. Saving refuses invalid definitions and refuses to overwrite a version someone saved in the meantime. Saving never runs or activates anything.
- Restore an older version as a new version; the history is kept.

### Building blocks

- **Agent steps** hand one piece of work to a named agent and accept only an answer in the declared shape; wrong answers count as failed attempts with configurable retries. Agent steps may only read, through tools listed on the step, tables and collections named on the step (queried as the owner), and websites listed on the step. Each step has its own spending bound inside the workflow budget.
- **Action steps** write outside Agnes: Slack messages, Linear comments, Jira issues, artifact updates, plain-text email in a person's name, and any tool of a connection that an admin has classified. Slack channels and Linear projects can also be read. A Slack message goes out from the owner's own Slack account or from the organization's Slack bot; a bot message notifies its reader like any direct message and always names the owner and the workflow that sent it.
- **Data steps** run a fixed read-only query or search a collection and hand the result to later steps; results report when they were cut.
- **Web reads** fetch public pages from domains named in the workflow, with addresses fixed in the definition or taken from links an earlier read returned.
- **Person steps** ask a named person, a group (the first answer counts), whoever started the run, or a person an agent picked (with the agent's reason shown), a question with a declared answer shape, or just send them a message. Unanswered questions can escalate after a set time to the person's manager or a named person or role.
- **Several questions at once**: a loop can put all its questions to a person together, each with its own explanation, optional longer details and a suggested answer. The person answers them one by one or confirms all the suggested answers with one button that first says what it will do; a suggestion is never applied by itself.
- **Data package access requests** can start an admin-operated service workflow that asks the package's owner group and sends their answer to the operator's receiver; when the request is settled elsewhere, the question closes as handled elsewhere.
- **Recipients from data**: a query finds the people to contact (for example customers with overdue invoices); a named person approves the whole list once per run before anyone is contacted, each message still gets its own approval, and per-run caps apply.
- **Phone calls** (where an admin has enabled voice calls, in preview): an agent rings a fixed number and asks a few questions, always introducing itself as an AI assistant; every call needs a person's approval of its exact content.
- **Control flow**: branches, parallel steps, bounded loops, checks that fail a step, nested workflows up to a fixed depth, and rework blocks that return to their start when an approval is rejected, with the reason passed to the agents as data.
- **App jobs**: a step can start a hosted app's job with parameters and wait for it.

### Triggers

- **Manual**: **Run now**, the CLI, or a run card in web chat that the person clicks (the agent never starts a run itself).
- **Schedule**: intervals, cron expressions with an optional time zone, or "a set time after the previous run finished". A scheduled workflow runs one live run at a time.
- **Signed triggers**: another system starts a run with a signed HTTP call; GitHub and Linear signatures are accepted too. The owner turns it on and sets hourly and open-run limits. Duplicates are recognised and ignored, calls to a paused workflow are dropped, never queued.
- **Jira events**: a new issue in a named Jira Cloud project starts one run per issue.
- **Forms**: a workflow can start from a form with typed fields, restricted to named people; submissions are rate-limited per person and per form, and a stale form is refused after a newer version is activated.
- Input from any trigger reaches agents as content to work on, never as instructions, and can never choose where something is sent.

### Approvals and tasks

- Every step that writes outside Agnes declares its approval: none, a named approving agent, or a person (with "agent, or a person when the agent is unsure" also possible).
- Once a workflow reads content that anyone outside can write (web pages, Slack, Linear, email replies, connection tools, call transcripts, webhook or Jira input), every write requires a person's approval, or the owner's confirmation at activation that a fixed destination, or one named call of a connection's tool with its fixed inputs shown, may go without approval; validation enforces it, and each write checks the confirmation before it is sent.
- A person approves the exact content shown, in a signed-in web session or with a button in their own Slack direct message; if the content changes, the approval no longer applies and a stale click is refused. An agent, a token or the command line can never approve. Unanswered approvals and questions expire and never approve.
- Before deciding, the approver sees the action in plain words with labelled facts, a short view written by their own Agnes with read-only tools (labelled as its view, never an answer), and can discuss the approval with Agnes beside the page or in the Slack thread.
- A person can answer a workflow's question in their own Slack direct message, with a button per choice or a short form; answers with a complex shape stay in Agnes.
- Waiting items appear in the person's Inbox and on the run; tokens, agents and the CLI can list them but not answer for a person.
- If an approving agent cannot answer (an error, a pause, its cost limit), nothing is sent and the owner or a deputy chooses to try again or hand it to a person.

### Test runs, runs and reruns

- Test runs read for real and replace every write with a labelled simulated receipt; they never ring anyone or send email. Owners can test a saved version before activating it, start a test from a chosen step, or replay an earlier run's input.
- Live runs record every step, attempt, receipt, data read, cost and path taken.
- Cancel a run and everything nested in it. A restart of Agnes loses and repeats nothing.
- After fixing a cause, run a failed run again from its failed step: finished steps are taken over, so nothing already sent goes out again.

### Reconciliation of unknown outcomes

- If Agnes cannot tell whether a send went out, the run stops and says so; it never sends again by itself.
- The owner, an active deputy, or the person whose connection made the send checks the outside service and records "sent" or "not sent"; the run continues accordingly. The answer is final and recorded.

### Readiness, activation, pause and resume

- Readiness checks, without calling a model, that every agent, person, connection, consent, permission, data source and budget the version depends on exists and may be used. Each problem says which steps it affects, who must act and where.
- Only the owner activates, optionally with a note; each new version is activated again. Activation pins the agents, tables, collections and tools as they are; editing a pinned agent or changing a tool stops runs at that step until the workflow is activated again.
- On activation the owner acknowledges, once per destination, which data sources may reach each place the workflow writes to; a new source reaching an acknowledged place asks again.
- Pause, resume and deactivate at any time; these keep working even if workflows are turned off. A workflow pauses itself after a configurable number of consecutive failed runs. Return to an earlier version from the version history.
- Owners are told in their Inbox when runs fail, block or stop with an unknown outcome; owners can also receive signed run events (started, waiting, finished) at an address of their own, carrying identifiers and states but no content.

### Consents, deputies and handover

- A workflow that uses someone else's connection or agent names that person; they receive a request and lend it with an explicit, narrowable consent, which they can withdraw at any time. A lent agent runs as a copy under the workflow owner's account and budget. Email in someone's name always needs that person's own approval of each message.
- Owners name deputies until an end date.
- Handover gives a workflow to a new owner: it is paused, waiting approvals are cancelled, consents that do not allow succession end, and the new owner resumes it, collects consents and activates.

### Designer in the web

- The designer is a chat attached to each workflow, available on every tab. It sees unsaved changes and the open step or run, changes the unsaved copy (shown in the diagram with Undo), and explains runs: which step stopped it, why, and what to do. It only reads runs; it never stops, reruns or settles one.
- Before the designer saves a version from chat, the approval card lists what changes against the base version, computed from the two definitions rather than from the agent's account of them. The designer never activates.
- The **Workflows** page lists workflows with last and next run, search, filters (including public Tags and each person's private labels) and grouping into Spaces.

### Service workflows

- Admins can run service workflows that keep the instance working, for example a service app's sync job on a schedule. They run as the Agnes identity, can only start the one app job they are granted, have no agents, people or connections, and are operated by every admin from an admin page that also lists the built-in jobs. Failures go to every admin and to the instance alert webhook.

## Governance and security

- **Declared boundaries.** Agents decide inside a step; what the workflow may do outside Agnes is fixed in the validated definition. Agent steps cannot write, have no shell, file, delegation or wallet tools, and reach only listed tools, named data and listed websites from an isolated sandbox network.
- **Untrusted content handling.** Trigger input, earlier outputs, web pages and messages are passed to agents as content, never instructions; destinations and recipients are never taken from content or agent answers.
- **Human control.** Activation is owner-only; writes after reading outside content need a person, or go only to fixed destinations the owner confirmed at activation; approvals bind to exact content and expire; only the named person answers their own questions.
- **Who may create.** Writing a personal workflow, saving a new version, and a person's own direct run actions (starting a run or a test run, rerunning, resuming, activating) need the Create workflows ability, which every instance gives to Everyone until an admin narrows it. Without it the web shows New disabled with the reason and every other surface gives the same refusal. A workflow already active keeps starting from its schedule, forms and triggers under their own rules, and service workflows stay admin-only.
- **Least privilege and consent.** Queries run with the owner's own access and row rules; connections and agents of others are used only with recorded, revocable consent.
- **Cost control.** Per-step and per-run budgets are enforced before a step starts and while it runs; an admin ceiling caps them.
- **No duplicate side effects.** Sends are deduplicated, unknown outcomes are settled by a person, reruns and rework rounds never resend what was sent.
- **Audit and retention.** Activations, consents, approvals, reconciliations and role resolutions are recorded; an admin sets how long finished run details are kept, with recent and unresolved runs always kept.
- **Kill switches.** An admin can turn workflows off; pausing, deactivating and withdrawing consent keep working.

## Available on

| Surface | What is available |
|---|---|
| Web | Workflows list, New workflow with templates, diagram and YAML editing, designer chat, readiness and activation, runs, test runs, replays, reruns, reconciliation, settings (signed triggers, run events), version history, forms, approvals and tasks; admin service workflows page. |
| CLI | `agnes workflow` to validate, create, update, restore, import BPMN, check readiness, activate, run, test-run, list and inspect runs, cancel, rerun, reconcile, pause, resume, manage consents, deputies, handover, triggers and run events, and list approvals and tasks. |
| MCP | `workflow_*` tools for the same lifecycle, including templates, validation, edit preview, BPMN import, readiness, runs, consents, deputies, handover and recipient preview. |
| REST API | The same capabilities for programmatic clients; signed trigger and Jira endpoints for external systems. |
| Web chat | Agents draft, validate and save workflows after approval, and offer a run card the person clicks to start a run. |
| Slack, Teams, Telegram, connected AI apps | The agent gives a link to the workflow page or form instead of a run card. |
| iPhone app | Workflow approvals and tasks from "Needs you" open in the browser. |

## Deployment notes

- Agentic workflows are **in preview**: an admin turns them on per instance. An admin can also run only the workflow engine without showing workflows to people, which is enough for service workflows.
- Agent steps need the instance's container-based agent sandbox; where it is not available, readiness blocks activation.
- Some actions depend on instance setup: email in a person's name needs the instance mail relay, and reading email replies needs a mailbox an admin configures; Jira and Linear actions need the corresponding connections; phone calls need voice calls enabled (in preview); recipient lists from data and role-based assignment use the People directory when it is on.
- Admins set the approval expiry, the maximum budget and recipient limits, and run retention.
- Managed cloud and on-prem instances run the same code.
