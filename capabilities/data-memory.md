# Corporate memory

## Summary

Corporate memory (also called company memory, or the Brain) keeps an organization's knowledge about how to read its data and run its work: rules, caveats, known pitfalls and procedures such as "partner revenue is booked a month late" or "ignore accounts flagged as internal". Knowledge is captured from real conversations and turned into proposals. By default Agnes approves or rejects each proposal itself against the person's own words (Brain autopilot) and writes what it knows up as Brain pages; contradictions that are not settled by agreement and changes to agreed definitions still wait for a person, and an admin can turn autopilot off so that people review every proposal. Approved items are grouped into **memory domains** that are granted to groups, and each agent session receives the items that reach its user. Company memory is on by default; an admin can turn it off.

## Who uses it

| Role | What they do |
|---|---|
| Any signed-in person | Receives memory items in every agent session, browses domains, dismisses unhelpful items, reports a wrong item, suggests a fact for everyone, answers questions colleagues asked. |
| Domain owner (curator) | Reviews and approves proposals for their domain, answers open questions, keeps items current. |
| Decision owner | Holds decision rights on a domain and settles contradictions and escalated questions. |
| Administrator | Reviews proposals across domains, manages domains and their grants, works source gaps and data requests, sets the checking budget and approval policy. |

## What you can do

**Receive and browse knowledge**

- See every item that reaches you, with its text, domains and why it reached you (how many conversations taught it, or that a reviewer added it); search and filter by domain.
- Open a memory domain and ask the agent about it.
- At the start of every conversation the agent is given the items that reach the person; when a question needs more, the agent searches documents, memory, definitions and the data catalog together and can find every item that reaches the person.
- CLI and Claude Code users get one file per domain written into their workspace by `agnes pull`, loaded automatically at session start.

**Correct and contribute**

- **Dismiss** an item: it stops reaching that person everywhere (chats, workspace files, searches) but still reaches everyone else; restore it at any time.
- **Report a problem** with an item: the report goes to a reviewer as a correction; the item is never edited directly by a report. Reports are rate-limited per person per day.
- **Suggest for everyone** from a chat answer: the fact becomes a proposal; nobody receives it until it is approved, by Agnes under Brain autopilot or by a reviewer.
- Correct the agent in conversation; session analysis notes teaching and correction moments and turns them into proposals with the conversations they came from as evidence.
- **Questions colleagues asked**: under a finished answer on a related topic, the agent may show an unanswered question colleagues asked (only the question, never who asked). A person can answer, say "Not me", or turn these off. Open questions are also routed to a likely expert, such as the metric owner or a domain owner, without flooding anyone.

**Review (owners and admins)**

- A new lesson becomes a proposal to add, change or retire an item, a flagged contradiction, or extra support for a proposal already open; duplicates do not pile up.
- Each proposal is checked automatically for whether it improves answers, within a daily budget an admin sets; reviewers see the result and a clear next step (ready to approve, needs a rewrite, waiting for checks, someone else decides).
- Approve, reject, edit, merge or change who an item reaches; every decision says what it will do before confirmation and leaves a record.
- Under Brain autopilot, on by default, Agnes approves or rejects proposals itself and lists each decision with its reason under What changed, where an admin or a curator of all its domains can undo it while the fact is still as the change left it; with autopilot off, organizations can approve some proposals automatically after their checks pass, and otherwise nothing is applied without a person.
- A rejected lesson stays rejected unless new people teach it again later.
- Items are re-checked over time; an item that no longer holds up or goes unused produces a proposal to update or retire it.
- Knowledge that names an agreed metric or glossary term waits for a person by default and is routed to the metric's owner, because definitions in the semantic layer come first.
- **Source gaps** (a documented table, column or definition turned out to be wrong or silent) are recorded separately as "fix to make" or "knowledge", never silently promoted into memory. Missing data becomes a **data request** in its own queue.

**Contradictions**

- When a conversation says an item was never true, the item is marked **Disputed**; agents still receive it but marked as disputed, so answers do not present it as settled.
- The domain's decision owner gets a decision request showing both statements side by side with who said each and when, and settles it.

**Business-owned domains (option)**

- With routing to business owners turned on, domain owners settle most questions, can pass a question or proposal to the domain's Decision Owners with a reason, and receive a weekly digest of what waits on them.

**Answer quality (Brain Score)**

- Admins keep sets of questions with known answers, each with the answer they expect written in plain words, and choose the real people the questions are asked as.
- A run asks every question as every chosen person, with that person's own groups, data packages and row rules, so it checks both answer quality and access: an expected refusal can be written too, and a figure that appears where it must not is reported as a leak on its own line, never averaged into the score.
- A run is read-only, leaves the people's own chats, memory and budgets untouched, is recorded under the admin who started it, is priced before it starts and stops at a spending limit.
- Each answer is graded, together with how Agnes reached it; a miss comes with a diagnosis, and a suggested fix can be sent to memory review as a proposal. Scores can be compared run to run, and a changed figure that probably means the data moved waits for the admin to confirm instead of counting as wrong.
- Available in the web app, the CLI and, read-only, through MCP. Admins can see expected answers and answers only for people they may view as.

**In preview**: a company decision log, a "Not settled yet" section on Brain pages, automatic sorting of remarks into briefs and data requests, sensitive knowledge per domain (an admin writes in plain words what is sensitive in a domain and which groups may know it; with Brain autopilot on, a sensitive fact reaches only the groups of the domains it belongs to, admins included, and in a conversation read by several people the agent uses only what all of them may know), and screening of automatically captured personal notes for sensitive topics.

## Governance and security

- **Scoped delivery.** An item reaches a person only when it is shared with everyone or with one of their groups and sits in a memory domain granted to them. An item in a domain not yet shared with any group reaches admins only, and the admin view says so.
- **Team-scoped knowledge stays in the team.** A lesson judged to concern one team (one deal's terms, one client's setup) reaches only its author's group, and only a person can widen it. Organizations can list groups that keep their own knowledge (for example one per company in a group of companies).
- **Approval with a record.** A proposal becomes an item only once Agnes (under Brain autopilot, on by default) or an admin or domain owner approves it; every automatic decision keeps its reason, and an admin or a curator of all its domains can undo it while the fact is still as the change left it. An organization that wants a person to approve every proposal turns Brain autopilot off.
- **Evidence, not transcripts, for owners.** Domain owners and decision owners see a summary of a proposal's evidence and the short supporting quote, not other people's conversations. Admins see full evidence; with super admin mode on, reading the underlying conversations needs Transcript access.
- **Sensitive topics are not broadcast.** Questions about a person, pay, HR, health, legal matters or one client's business are never offered to colleagues, and such questions are counted but not listed in improvement summaries. Questions never appear in shared or private conversations, agent runs, schedules or the API.
- **Keeping a session out.** A Claude Code session marked private is never uploaded, and its live telemetry is kept without content, so it never feeds memory; marking it private also erases what its earlier knowledge searches recorded. Usage counting records only item ids, never messages.
- **Admin pause.** An admin who pauses admin mode in the browser sees only the memory their own groups grant, to check what everyone else receives.
- **Agent notebooks.** Where agents are enabled, each agent can keep its own private memory notebook; the owner decides whether it may write and reviews what it saved.
- **Audit.** Proposal decisions, item changes, domain changes and grants are recorded; entries recording what went into a person's own memory are visible only to that person.

## Available on

| Surface | Capabilities |
|---|---|
| Web app | Company memory I get, Memory domains, Improvement (Review, Company memory, Source gaps, Data requests, Open questions, Loop health), Brain Score, Inbox questions, Settings for memory |
| Web chat and other agent surfaces | Items delivered at session start, knowledge search, Suggest for everyone, Questions colleagues asked |
| CLI and Claude Code | Domain files written by `agnes pull`, memory items list, dismiss, restore and report, open questions (`agnes memory asks`), admin proposal, item, question and domain commands, Brain Score sets and runs, `/agnes-private` |
| MCP | Knowledge search, remember, memory and Brain overview tools, read-only Brain Score results |
| REST API | Memory, proposals, domains and questions endpoints |

## Deployment notes

- Session analysis and proposal checks use the instance's configured model provider; checks share an admin-set daily spend budget and wait for the next day rather than overspend.
- Capture works from web chat conversations, uploaded Claude Code and Codex sessions, and live session telemetry.
- Memory delivery and review work on every instance; several review features require the Postgres application-state backend.
