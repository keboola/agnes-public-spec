# Agnes user guide

The end-user and administrator documentation that ships inside every Agnes instance, grouped by topic. Links inside the pages that pointed to screens of a running instance are shown as plain text.

## Getting started

- [Getting started with Agnes](getting-started.md): What Agnes is, what to do in your first ten minutes, and where everything lives.
- [Home](home.md): Your start page in Agnes — what needs you, what your agents reported, the numbers you pinned, and a box to ask the next question.
- [People](people.md): Find who is who, whom they report to, what they answer for and which agents they run; write your own Job Description; let an agent lead a unit; declare Capabilities and confirm when someone helped you.
- [Asking good questions](asking-good-questions.md): How to phrase questions so Agnes gets them right, and how to check where an answer came from.
- [Conversations, files and sharing](chats.md): Start and manage conversations, attach files, get results out of Agnes, and use it from Slack.
- [Ask Agnes beside the page](agnes-beside-the-page.md): Ask about what you are looking at from any page, without leaving it, in one topic per thing you look at.
- [Approval cards](approval-cards.md): When an agent asks for your OK, the card says in one plain sentence what will happen.
- [Answer questions and approvals with the keyboard](answering-cards-with-keys.md): Number keys choose, Enter continues and Esc is the safe answer on a question or approval card.
- [When an approval times out](approval-timeouts.md): A request that expired stays in the conversation, and you can ask the agent to try again.
- [Keep talking while work continues](background-runs.md): Start background work, change its task and receive its result in the same conversation.
- [Connecting your accounts](connect-your-accounts.md): Connect your own Gmail, calendar, GitHub and other accounts so Agnes can help you with them, using your own account.
- [Inbox](notifications.md): Where Agnes keeps what needs you and what happened while you were away — access requests, schedules, expiring artifacts, mentions and shares — and how to act on it without leaving the list.

## Working with data

- [Finding and adding data](finding-data.md): Use the Library to see which data you can use, add what you need, and find out what to do when a table is missing.
- [Making files available: what to index and who can read it](files-and-access.md): Best practices for bringing files and SharePoint documents into collections, what indexing does with them, what to leave out, and how to decide who can read them.
- [Proposing who a data package is shared with](package-access-proposals.md): How members of a data package's owner group propose the groups it should be shared with, and what happens to the proposal.
- [Connecting your Google account for BigQuery](connect-bigquery-account.md): Connect your own Google account once, so BigQuery shows you exactly what your account may see.
- [Metrics, definitions and the glossary](metrics-and-definitions.md): Find your organization's agreed definitions of metrics and business terms, make sure answers use them, and report an answer that looks wrong.
- [Verified caveats and corrections in semantic models](semantic-annotations.md): How admins add a reviewed caveat or correction to a semantic model that another system owns, and what you see when one applies.
- [Knowledge and memory](corporate-memory.md): How Agnes keeps your organization's shared knowledge, what the agent is given, how knowledge gets added, and how to keep a session out of it.
- [Company decisions](company-decisions.md): How Agnes records the choices your organization has made, who may record one, and how a decision recorded in someone else's name waits for them to confirm it.
- [Review the documents of a Collection](document-review.md): See which documents of a Collection may be wrong to answer from, and record what to do with each.

## Building with Agnes

- [Agents](agents.md): Build a named, focused agent over your own access — its role, the data and tools it may use, its schedule — and run it from chat, the CLI or the API.
- [Creating an agent from chat](creating-agents-from-chat.md): Ask one of your agents to create a new agent for you, in your chat on the web, in Slack or in Teams.
- [How much agents may do without asking](agent-approvals.md): Choose whether your agents ask before every action, only when something does not match what you asked for, or never.
- [Talking to an agent in one conversation](agent-conversations.md): Every conversation belongs to an agent. You have one lasting main conversation with each agent that keeps its full history, and topics next to it.
- [Topics with an agent](agent-topics.md): Keep several topics with one agent, each with its own history, and let the agent post a result into the right one.
- [Agents messaging other agents](messaging-agents.md): Let an agent send a message to another agent, yours or a colleague's, and get the answer back as a new message.
- [Your agent](your-agent.md): Every person has one agent of their own, their Default agent, that works for them with their own context, connections and memory, and answers what they ask from the CLI, Claude Code or chat.
- [Calling an agent](voice-calls.md): Talk to an agent out loud, in the browser or by dialling its phone number, and find the transcript among your conversations afterwards.
- [Skills and plugins](skills-and-plugins.md): Find, add and build the skills, plugins and agent templates that teach Agnes how your team works.
- [Skill review findings](skill-guidelines.md): What each advisory finding on a skill means, why it matters and how to fix it.
- [Artifacts](artifacts.md): Publish a report, dashboard or write-up as a document with a stable link, share it with the right people, and collect comments on it.
- [Page links and backlinks](artifact-page-links.md): See which pages of an artifact link to a page, and which pages it links to.
- [Images, video, audio and files](artifact-assets.md): Store images, video, audio clips and files for an artifact, show them on its pages and see how much room is left.
- [Edit one section of a page](artifact-page-sections.md): Read the outline of a page and one section of it, and replace a section of a Markdown page without sending the whole page.
- [Find nearby artifacts](artifact-nearby.md): See which other artifacts cover a topic similar to an artifact, one of its pages or one section, and where they match.
- [Properties on a revision](artifact-revision-properties.md): Attach a small map of your own fields, such as a kind or an owner, to each revision of an artifact or page.
- [Review artifacts for clean-up](artifact-content-review.md): List the artifacts you can open with what helps decide what to keep, and move many of them to the trash at once.
- [Sharing an artifact from the chat](artifact-sharing-from-chat.md): Ask the chat to share an artifact with a person or a group, change their role, and undo it.
- [Apps and artifacts](apps-and-artifacts.md): What an app does that an artifact does not, and the other way round — who may build each, how each is shared, how each reads data, and what admins can do.
- [Handing an artifact to someone else](artifact-ownership-offers.md): Offer an artifact you own to another person; it changes hands only when they accept, and you stay an Editor.
- [Publishing an artifact on a schedule](artifact-scheduled-publishing.md): Let a nightly job or a CI pipeline publish a new version of the same artifact under a service account, so the link never changes and nothing depends on one person.
- [Report actions: define your own action](report-actions.md): Let a report open a ready-made request to one of your agents, with your task and the reader's own numbers already written in.
- [Seeing who else is reading an artifact](artifact-live-cursors.md): See the cursors and names of colleagues reading the same document, choose whether yours is shown, and turn it off for an artifact.
- [Data apps](data-apps.md): Host a small web app — a dashboard, a form, an internal tool — next to your data, built with Agnes's help and shared with the people who need it.
- [Your computer](computers.md): A persistent machine of your own, with files, a browser and Docker, where your agents do their work and where you can watch them.

## Using Agnes in your tools

- [Connecting your AI tools](connect-your-tools.md): Use Agnes from Claude Code, Cursor, VS Code and other MCP clients with one connector URL.
- [Connecting Claude Desktop, Claude.ai, ChatGPT, Microsoft 365 Copilot and Gemini Enterprise](connect-cloud-assistants.md): Add Agnes as a connector to an assistant that runs in its vendor's cloud.
- [The Agnes CLI and Claude Code](cli-and-claude-code.md): Install the agnes command-line tool, work with your data from Claude Code, and keep your workspace up to date.
- [Chatting with Agnes in Microsoft Teams](teams.md): Find the Agnes bot in Teams, link your Teams account once, then ask questions in a 1:1 chat or by mentioning it in a channel. Send new to start over and stop to stop an answer.
- [Using Agnes from Codex](using-agnes-from-codex.md): Set up Agnes for the Codex command-line tool, trust its hooks once, and run agnes commands and upload sessions from a Codex workspace.
- [Connect Grok Bot with your company sign-in](grok-bot-company-sign-in.md): Add Agnes to Grok Bot through your company's sign-in page, so the Bot works as you with the tools your admin allows and no token to paste.
- [The Agnes app for iPhone](iphone-app.md): Talk to your agents from your iPhone, see what needs you, get notified, read artifacts and open apps - sign in to this server, open a conversation or a topic, answer approvals and stop an answer.
- [Sign in to the phone app](phone-sign-in.md): Sign in to the app on your iPhone or Android phone, see the devices you are signed in on and sign one out.
- [Sending your Claude Code and Codex sessions](session-telemetry.md): What `agnes telemetry enable` sets up, what is sent to Agnes, who can read it, and how to stop.
- [Push notifications on your phone](push-notifications.md): Get a push notification on your iPhone or Android phone when an answer is ready, an approval or question is waiting for you or an alert arrives, and manage the phones that receive them.

## Help and privacy

- [Privacy and your data](privacy-and-your-data.md): What Agnes records about your work, who can see your conversations, and how to keep a session off the record.
- [How your sessions are classified](session-classification.md): What a session's rating checks, what each category means, and how to see or report a rating.
- [Usage reporting](usage-reporting.md): What Agnes records about how it is used, what it sends to the receiver your administrators chose, and what never leaves the instance.
- [What the chat remembers about you](chat-memory.md): How Agnes can remember a standing preference, what you work on or the people you work with, how it looks up what you said in an earlier chat, how you undo, edit or approve a note, and how to start a conversation without memory.
- [Troubleshooting and getting help](troubleshooting.md): Fixes for the most common problems (missing data, wrong-looking answers, expired tokens, sync issues) and how to get help.
- [Reporting a problem](reporting-a-problem.md): How to file an issue report, follow it up, bring colleagues in and answer reports for your team.

## For admins

- [Admin guide: setting up your instance](admin-guide.md): The first-day path for an admin, from connecting a data source to checking what your analysts will see.
- [Admin guide: connecting SharePoint](admin-sharepoint.md): The end-to-end path for SharePoint documents, from what to ask IT for, which folders to index and which read model to choose, to the first crawl and how permissions stay current.
- [Admin guide: artifacts, tables, metrics, skills, memory and organisations as graph evidence](graph-source-records.md): What Source Records do to the knowledge graph, and who can see a claim that cites one.
- [Admin guide: people, groups and access](admin-access.md): How groups, grants and data packages decide what each person can reach, and how to check it before you tell anyone.
- [Admin guide: company sign-on (SSO)](admin-sso.md): How to let people sign in to Agnes with your company's own login (Microsoft Entra, Okta or another OpenID Connect provider), what to ask your identity provider's admin for, and how to test it before anyone sees the button.
- [Admin guide: the directory](admin-directory.md): How to import where people sit in the company, what the import file holds, how a plan is checked by guards, applied and reverted, how to refresh it from a job, how to check what people and the Activity center see, and how to keep it current.
- [Feature switches](admin-feature-switches.md): Turn features on and off for the instance, as an admin or as a member of a group that holds the Feature switches ability.
- [Admin guide: setting up issue reporting](admin-issue-reporting.md): How issue reporting runs on your instance, how triage sends each report to the right team, and what you agree with your operator.
- [Data catalog, Semantic layer, Row policies and Data connections abilities](admin-data-abilities.md): What a member of a group that holds the Data catalog, Semantic layer, Row policies or Data connections ability can see and change.
- [Admin guide: workload identity for a Service app](workload-identity.md): Make this instance an issuer of short-lived identity tokens that name one hosted app, so an outside system can trust that app alone.
- [Admin guide: the database backend](admin-database-backend.md): Where your instance keeps its application state, how to move it between DuckDB and Postgres from the admin page, and how to cancel or follow a migration.
- [Admin guide: setting up the Microsoft Teams bot](admin-teams.md): What to create in your Microsoft tenant for the Teams bot, and where to enter its app ID, tenant ID, app type and app password in Agnes.
- [Admin guide: importing Microsoft 365 Copilot conversations](admin-m365-copilot.md): Let Agnes learn from your people's Microsoft 365 Copilot chats the way it learns from Claude Code and Codex sessions. How to connect your Microsoft tenant with the provided app or your own app registration, how to limit who is imported and how often.
- [Admin guide: Google MCP servers (Gmail, Calendar, BigQuery and more)](admin-google-mcp.md): How to create the Google OAuth client that Google's Workspace MCP servers accept, with "Use this client for an AI-powered agent" turned on, and connect Gmail, Google Calendar, Chat, Drive, Docs or Sheets; and what Google BigQuery needs instead.
- [Admin guide: handing over a leaver's artifacts](admin-artifact-handover.md): Move the artifacts a deactivated person owns to someone else, and what stays the same and what needs setting up again.
- [Admin guide: handing over a leaver's apps](admin-app-handover.md): See every app with its owner and sharing, find the apps a deactivated person still owns, and move them to someone else.
- [Admin guide: serving your instance on your own domain](admin-custom-domain.md): How to move Agnes to an address on your organization's domain, what your DNS team and your operator each do, and what changes for your users.
- [Admin guide: tables the auto-draft sweep cannot read](admin-semantic-drafter.md): Why the semantic auto-draft sweep skips some tables, and how to let it read them.
- [Admin guide: link a dataset to its table](admin-semantic-dataset-links.md): What to do when a semantic model's dataset is not linked to a registered table, and how to link it.
- [Build the ontology](ontology-builder.md): The six steps of the guided ontology builder, what each one costs, and what publishing changes.
- [How the ontology helps search](ontology-search-map.md): How a saved ontology adds the other names of a thing to a document search, what the agent sees, and what it never changes.
- [Admin guide: Default numbers on Home](admin-home-defaults.md): Make a number appear first on Home for everyone or for a group, without anyone pinning it.
- [Admin guide: restoring after a database restore, and lake tables](admin-storage-restore.md): What to run after the Postgres database of a Kubernetes instance is restored to an earlier point, and how to bring one lake table back or drop a custom connector's table.
- [Admin guide: Instance mirror](instance-mirror.md): Copy finished sessions and Brain knowledge from your production instance to a staging instance every hour, without paying to analyse them again.
- [Admin guide: cloud agents through your company sign-in](admin-edge-identity.md): Let a cloud agent such as Grok Bot reach the MCP endpoint as the signed-in person, through an identity-aware proxy, with the tools you allow and a full audit trail.
- [Admin guide: Claude Enterprise usage](admin-claude-enterprise-usage.md): How to bring per-user token usage and engagement from your Claude Enterprise organization into Agnes, and how to let each person see only their own rows.
- [Admin guide: built-in jobs](admin-internal-job-alerts.md): The jobs Agnes runs on its own schedule, where admins see their last runs, and which ones alert in the Inbox when they fail.
- [Admin guide: Google Drive](admin-google-drive.md): How to sync the Google Docs of one Drive folder into a Collection with a service account, on a schedule, and what the sync does and does not cover.
- [Brain Score](brain-score.md): Check how well Agnes answers questions with known answers, asked as real people, and see why each miss happened.
- [Admin guide: Confluence Cloud](admin-confluence.md): Sync pages from a Confluence Cloud space into a Collection with an Atlassian service account.
- [Admin guide: GitHub](admin-github.md): Sync Markdown from a public or private GitHub repository branch into a searchable Collection.
- [Admin guide: Rotating the vault key](admin-vault-key-rotation.md): How to replace the key that seals stored secrets without an outage, and how to tell when the old key can go.
