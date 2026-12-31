# Hosted data apps

## Summary

Agnes hosts small web applications next to the organization's data: interactive dashboards, intake forms and surveys, and internal tools. Each app lives at its own stable address, sits behind the same sign-in as the rest of Agnes and opens only for the people it is shared with. An app is usually built by asking for it in chat, where Agnes writes the code and shows a live preview of a draft, but code can also be pushed with git or tracked from an external repository. Every app reads data through Agnes under an explicit data identity (its owner, each viewer, or a service account), so the access rules that govern queries also govern what an app can show. Around the app Agnes provides drafts and publishing, deployment history with approvals and rollback, secrets, alerts, scheduled jobs, usage and query-cost reporting, trash and admin oversight.

## Who uses it

- **App users**: anyone the app is shared with opens and uses it; no special permission is needed.
- **App builders**: members of a group an admin granted the "build apps" permission (admins have it automatically) create, change, deploy and share apps.
- **Collaborators**: people or groups an owner adds with edit rights.
- **Agents**: read what an app shows, call actions it declares, add rows to its tables and act on its screen, within the app's and the agent's limits (in preview).
- **Admins**: see every app, bind apps to service accounts, set sizes, transfer ownership and remove unused apps.
- **External systems**: receive signed webhook alerts; apps hosted elsewhere can be listed ("linked") so people find them in Agnes. Apps appear in the combined search next to documents, memory and tables, for the people who can open them, found by name, description and public tags.

## What you can do

### Create and change an app

- Ask for an app in chat in plain language; Agnes builds a draft and shows a live preview in the conversation, iterates on requested changes, and publishes only when the person says so. An existing app can be opened in a chat that already knows which app is meant.
- Create an empty app and push code to its own git repository with a short-lived push address scoped to that repository, or create an app from an external git repository, public or private, that Agnes fetches and deploys at the latest commit of a branch or at a chosen commit. Where an admin allows it.
- Link an app that runs elsewhere (for example a BI report): Agnes hosts nothing and only lists it with a description and sharing. Admins can catalog every app a connected MCP server lists and publish them to chosen groups.
- Read code and changes in the web page; edit, add, upload, rename and delete files in a web editor. Edits always go into a personal **draft** with its own preview, never into the running app.
- A draft has its own empty tables, files, variables and secrets, never runs as a service account and does not run scheduled jobs. Variable and secret names can be copied from live without revealing values.
- When live has moved on, update the draft and resolve conflicting files (keep mine, take live, or ask Agnes). **Publish** makes the draft live, deploys it and removes the draft; changes reach live only through a draft.

### Deploy, approve, roll back

- Deploy, redeploy (the confirmation names exactly which commit ships), stop, and start a stopped app on the last version that ran.
- A deploy check flags common mistakes that would expose more than intended (serving the whole project as static files, echoing credentials or the environment, debug mode left on). Findings warn by default; an admin can make them block deploys.
- Every deploy, including refused and failed ones, is recorded with version, initiator, outcome and the app's log at that moment.
- Mark deployments **Approved** as safe to return to, revoke approvals, and note bad versions. Roll back to any earlier successful deployment; rolling back to an unapproved version approves it in the same audited step and withdraws the approval if the rollback fails.
- Read the app's recent log output and check whether its container is up.

### Secrets and settings

- Secrets are stored encrypted, can be set or replaced but never read back, and reach the app as environment variables on its next deploy.
- In web chat a secret is entered through a secure form card that sends the value straight to the app's secret store; it never reaches the conversation. The form records whether the token is a service token or a personal one.
- Owners set the idle timeout and sleep mode (pause keeps memory for a while; recreate starts fresh) within admin limits. Apps run in fixed sizes of memory and CPU that only admins change.

### Sharing, collaborators and data identity

- Share an app as **Private**, with **Groups** or with **Everyone**. Collaborators can deploy, roll back, read logs and change settings, secrets, files, tables and sharing; only the owner and admins delete the app or change its data identity.
- Each hosted app reads data under one identity, shown in plain words on the app ("Reads as you", "Reads as each person", "Reads as <account>"):

| Identity | What viewers see |
|---|---|
| Owner | Everything the owner may see, the same for every viewer. |
| Viewer | Only what each person may see; row-level rules apply to them personally. |
| Service account (in preview) | What the bound service account may see; the app keeps running when its builder leaves. Only an admin binds or unbinds it. |

- A person who opens an app that is not shared with them can request access from the page that refused them. The owner is told at once, collaborators only if the owner has not answered within four hours or has left, and any of them or an admin can approve (the person becomes a viewer of that app only) or decline. Approving an app that reads the owner's data asks for an explicit confirmation first.
- Before an owner-identity app is shared broadly, Agnes asks for confirmation, names the data packages that carry row-level rules, and records the confirmation in the audit log; it never switches the identity by itself. Adding a collaborator to an app that reads the owner's (or a service account's) data also asks the owner to confirm first.
- Owner and viewer apps stop reading data while their owner's account is deactivated, until it is reactivated or the app is transferred. Where BigQuery reads as each person, a viewer app receives rows, never the person's cloud credentials.
- Keep related apps together in a Space, the same place that groups artifacts: on the Apps page each Space shows as a folder that narrows the list to its apps. Putting an app in a Space never changes who can open it; a person who can open the Space but not an app sees only a count, never its name.

### Agent access to app data (in preview)

- The app declares named, read-only views (parameterised queries or whole tables), tabs, metrics and charts, and a description of its purpose. Agents read these views without opening the page; parameters are type-checked and bound, never pasted into a query.
- The owner or an admin turns agent access on per app and may limit it to chosen agents. An agent sees only what the app would show the identity it acts for (the asking person, or the agent's owner for a scheduled run), narrowed further by the agent's own scope.
- **Actions** let an agent go through the app's own logic. Agnes calls the app with a signed assertion of who the agent acts for; writes need the person's approval card, with wording the app can define, while actions the app marks read-only run without one. A CI job or other program can call an app's actions with the token of a service account that an admin gave access to that one app.
- With an admin's opt-in, owners of published hosted apps can change a shared app preference in Settings and see an interactive record card from the app in web chat and in the phone apps after an agent reads the record. Cards require a separate app domain.
- **Screen steps** let an agent navigate, open, fill or click in the person's open view of the app; destructive steps always need an explicit Allow.
- An **Ask Agnes** bar in an app opened inside Agnes answers questions about what the app shows, knows which tab was open, and can route to the app's own agents.
- Apps and their jobs can post, update and close items in the owner's Inbox, and a declared metric can be pinned as a number on a person's Home page.

### App tables and files

- A form or survey app saves submissions into its own append-only tables; every row is stamped with when and by whom it was submitted. Owners, collaborators and admins query them like any other table, and admins can add them to a data package to share with groups.
- Chosen agents may add rows to an app's tables, separately from read access; each agent row is stamped with the agent and audited (in preview).
- Apps can store uploaded images and documents of common safe types; files are checked to be what they claim, size-limited, served only to people who may open the app, and non-image files always download rather than render.

### Jobs (in preview)

- An app declares commands that run on a schedule (intervals, daily times, cron) or by hand, with typed parameters and a run form.
- Each run gets its own container at the deployed commit, the app's secrets and short-lived tokens limited to its own app's tables and files; it runs as the owner or, for a service app, with the account's grants. Jobs follow deploys and rollbacks, run one at a time per job and are stopped at their time limit.
- Run history shows outcome, exit code and the end of the output; failed runs of service apps notify every admin once.

### Alerts, usage, cost and screenshots

- **Alerts** (when an admin turns them on): the owner is told about successful and failed deploys and app errors, in the Agnes bell, Telegram, Slack channels and signed webhooks, with repeat suppression, retries, a test send and a delivery log.
- **Usage tracking** (opt-in per app): opens, distinct people, per-day counts, who opened it and which pages are used. Without it, only anonymous counts are shown.
- **Query cost**: query time, query count, failures and data scanned (and data billed for BigQuery), split by person for viewer-identity apps. Consumption is shown, not prices.
- **Screenshots**: after each new deployment Agnes captures the app's first screen for its card as a neutral visitor, only for apps that read as their owner or a service account; an uploaded cover image always wins.

### Sleep, pause and autoscaling

- Idle apps sleep and wake on the next visit or programmatic call; after a host restart an app goes to sleep instead of failing.
- **Autoscaling** (in preview, admin-enabled) reviews running apps and records, notifies about or applies a resize; a resize that does not come up healthy is put back automatically, admins set how far each app may grow, and every decision is listed with its reason.

### Trash, restore and admin oversight

- Where an admin has enabled it, move an app to trash (stopped, code and name kept, audience loses access) and restore it with its code, settings, collaborators and sharing. Apps left in trash are deleted after an admin-set period; collected data is never deleted that way.
- Admins see every app with state, owner, opens, days unused and data identity; transfer ownership (credentials are revoked first and both owners are notified); delete apps; and preview, then remove, apps unused for a chosen number of days.
- Apps can be opened inside Agnes with the navigation beside them, and pinned (or one of their tabs) to the left menu.

## Governance and security

- **Explicit permission to build.** Using an app needs only a share; building and deploying needs the "build apps" permission. Ownership transfer and bulk cleanup are admin-only and cannot be done by a chat agent or MCP connector.
- **Same access model as queries.** Apps reach data only as API clients under a visible, audited data identity.
- **Isolation.** Each hosted app runs in its own container from an allowlisted runtime image; job runs get their own containers and short-lived tokens; an app's tokens reach only its own tables and files; outbound access never reaches private networks.
- **Credential hygiene.** Secrets are encrypted and write-only; push credentials are short-lived and scoped to one repository; the chat sandbox never holds a push credential.
- **Agent safeguards (in preview).** Agent reads are limited to declared views and the agent's scope, audited without row contents, and returned as untrusted data. Writes and destructive screen steps need a person's approval; agents cannot set the identity information sent to the app.
- **Audit.** Visits, deploys, approvals, rollbacks, identity changes, sharing confirmations, secret changes (who set it and whose token, never the value), agent reads, action calls and table appends are recorded.
- **Change control and privacy.** Drafts never affect the running app; usage tracking is off until the owner turns it on.

## Available on

| Surface | What is available |
|---|---|
| Web | Full lifecycle: create from chat with preview, code editor and drafts, deploy and rollback, settings, secrets, sharing, alerts, jobs, tables, files, usage, query cost, trash, Ask bar; admin app list and transfers. |
| CLI | `agnes app` for apps, code and drafts, deployments, logs, settings, secrets, sharing, identity, collaborators, tables, jobs, files, views, actions, agent access, usage, query cost and trash; `agnes admin apps` for usage, transfer, cleanup and autoscaling decisions. |
| MCP | `data_app_*` tools for the same operations, plus admin tools for usage, transfer, cleanup and scaling decisions. |
| REST API | The same capabilities for programmatic clients and for apps themselves (for example Inbox notifications). |
| Chat | Agents build, change and operate apps and read app data; secret forms and approvals appear as cards in web chat. |
| iPhone app | Lists the apps a person can open and opens them in the browser. |

## Deployment notes

- An admin enables hosted data apps per instance; they are off until then. The instance needs the container host service that runs apps. Managed cloud and on-prem run the same code.
- Some parts need the Postgres app-state backend (for example deployment history and usage tracking); sections that need it say so instead of failing.
- Stored app files need a file store configured once by an admin (an S3-compatible bucket, Google Cloud Storage, or a local folder on single-host instances); apps never hold a storage credential.
- Apps can be served on their own address per app or under the main instance address; app screenshots, and showing an app inside Agnes to people other than its owner, need apps to have their own address.
- In preview (turned on by an admin): agent access to app data (views, actions, screen steps, Ask bar, Inbox notifications, agent table writes), app jobs, autoscaling, and service-account identity.
- Alerts, trash, opening apps inside Agnes and pinning appear where an admin has turned them on; app screenshots are on by default and can be switched off.
