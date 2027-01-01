# Agnes glossary

The words Agnes uses in its pages, commands and documentation, with what each means for the people who use and administer it. Terms marked *(in preview)* belong to features that ship turned off by default and that an administrator can turn on.

## A

**Ability**: One part of the admin work, such as feature switches, the data catalog or people, that an admin gives to a group that is not an admin group, at View (see it) or Manage (also change it). The abilities to create and use things (the default agent, Custom agents, Build apps, Create artifacts, Create workflows, Agent computers) can also be given to Everyone, and every instance gives Everyone the last three; the admin work never can, but it can go to any group other than Everyone and the one that already holds it (the Admin group, or the Super admin group when super admin mode is on), a directory-synced group included. A holder can never give more than they hold. Admins hold every ability. Reading other people's conversations, the audit log and all data are rights, not abilities, and only a Super admin grants them; and Sessions rated sensitive stays with a super admin.

**Absence**: An approved period a person is away, imported from an HR or leave system. People shows it as an Away mark saying until when, never why.

**Access end date**: The moment one way into an Artifact, such as its public link, the Everyone audience, a group or a person, stops granting access. Other ways in keep working.

**Access request**: A signed-in person's request to an Artifact's owner for access, sent from a link they cannot open. The person only asks to read it; the owner or an admin decides which role to share.

**Access Usage** *(in preview)*: The record of each call made through a Purchased Access: who called which tool, when, and how it ended. It counts calls, not money.

**Account merge**: An admin folding a duplicate account of one person into the original, so the person has one account with all their chats, files, tokens and access. It cannot be undone.

**Accountable person**: The person who answers for an agent: its owner. Escalation from the agent goes to them first; an agent has an accountable person, never a manager.

**Active Person**: A person who, in a given week, got an answer in chat, created or edited an artifact, finished an agent run they started, worked with Agnes in a coding agent, or called an Agnes MCP tool themselves. Automated activity alone never makes someone active.

**Activity Center**: The "Your activity" page in the user menu, showing a person's own usage plus any sections the organization adds, such as a leaderboard.

**Admin change**: An admin action a chat takes with its person's admin rights. Depending on policy it runs at once, or waits until the person chooses Run it or Don't run, and every one is listed under Admin changes by your chats.

**Admin edit**: One field of one person that an admin set directly, which wins over every source and sync until the admin releases it.

**Admin elevation**: An admin's ability to override ordinary sharing and grants. A browser session has it unless the admin pauses it; CLI sign-ins, chat sandboxes and connectors do not have it by default.

**Admin Tools**: An admin's per-agent choice to let their own web conversations with one of their agents act with their admin rights. It applies only to that admin, and each admin change is allowed, asked on a card or refused by policy.

**Agent computers**: The ability to create a Computer, and to start or reset an asleep one with Start or Reset. Every instance gives it to Everyone until an admin narrows it; without it nothing a person already has is removed, a Computer they already have still wakes when their agents need it, and an agent that would need a new Computer works in the regular sandbox instead.

**Agent Contact** *(in preview)*: A person an agent's owner allows the agent to ask questions. Adding a contact records the owner's agreement that the agent may share what it worked on with that person.

**Agent Conversation**: A person's one lasting, private conversation with one agent, kept with its full history and picked up again every time they talk to that agent. The agent's owner cannot read it.

**Agent Extension** *(in preview)*: The four-digit code that picks an agent on the Switchboard. An agent keeps it for good, and it is never given to another agent.

**Agent flag** *(in preview)*: Something an agent puts in front of the person who must act on it: a finding, such as a payment that looks like a duplicate, or an action someone should take.

**Agent look** *(in preview)*: The small bot figure that stands for one agent wherever it appears, with a colour and shape that tell an owner's agents apart. Agnes picks it from the agent's purpose, and the owner can change it.

**Agent Message**: A message one agent sends into another agent's conversation. It arrives marked as coming from that agent, and any reply comes back later as a new message.

**Agent Panel** *(in preview)*: The side panel that shows one agent: its role, what it can reach and who owns it, plus setup controls for its owner. It opens from the agent's name in a conversation or its card on the agents page.

**Agent Question** *(in preview)*: A question an agent asks one Agent Contact about a task, together with what it already tried. The contact answers on a card in their conversation with the agent, and the task waits for the answer.

**Agent Schedule**: A repeating run of one agent with a name, a cadence and a saved prompt. It runs as the agent's owner, and only the owner can turn it on or off, run it now, edit or delete it.

**Agent Task** *(in preview)*: The work one agent does for one subject, such as a customer, case or ticket. It belongs to the agent's owner, has one Agent Topic for its results, and the agent's next run for the same subject continues it.

**Agent Topic** *(in preview)*: One of several lasting conversations a person can keep with one agent beside their main conversation, each for one matter such as a client or project, with its own title, history and unread mark.

**Agent Wallet** *(in preview)*: The organization's shared wallet that agents pay for paid online services from, within the limits people give them.

**Agent Wallet investigator** *(in preview)*: A person who may read and export Agent Wallet records and acknowledge or resolve its notices, but cannot use any spending control.

**Agnes features** *(in preview)*: The pages that explain what Agnes can do, one per feature area, and the timeline of what is new. They are not the user guide or the changelog.

**Allowed sites**: The sites a Computer's browser may open, set by its owner; an empty list means any site.

**Allowed Spender** *(in preview)*: A person or group an agent's owner lets spend from the owner's own Spending Mandate for that agent. Their own mandate is used first when they have one.

**Answer Card**: How a chat answer with one headline number is shown: the answer in one sentence, the number as a tile with its period and change against a comparison, and what it is based on.

**App**: A hosted web app that runs next to the data, deployed from a git repository, or a linked app that runs elsewhere and is only listed and access-controlled in Agnes.

**App alert**: A message to the owner of a hosted App that a production deploy succeeded or failed or that the App errored, sent where the owner chooses, such as the Agnes bell, Telegram, Slack or a webhook.

**App draft**: A private copy of an App's code that its owner, a Collaborator or an admin changes, with its own preview. The running App does not change until the draft is published, which deploys it as the App's live code.

**App notification**: A message an App sends on its own to the Inbox of its owner or of the admins, naming what happened and where to look.

**App secret**: A value an App needs from another system, such as an API token, stored encrypted with the App and handed to it on its next deploy; nobody can read it back.

**App table**: A table an App declares and fills with the rows it collects, such as a form's responses. It is listed in the Library and can be queried like other data.

**Approval Level** *(in preview)*: How much a person's agents may do without asking first: Always ask, Auto mode, or YOLO mode. Each person sets their own level, with an override per agent.

**Approved Metric** *(in preview)*: A metric whose owner or an admin has signed off on its exact calculation. It stays approved only while its definition is unchanged.

**Artifact**: A document with a Home Page and optional additional Pages, published at a stable link, with versions, sharing and comments, readable by people and by agents. In the Artifacts list it is one kind next to Space and App.

**Artifact comment**: A note a person or their assistant leaves on a passage of one version or on the whole Artifact, with replies under it and a status of Open, Addressed or Dismissed.

**Artifact Decision**: A record on one Artifact of something decided about it: what was decided and why, its outcome (accepted, rejected or deferred), who decided and when, and the comments it came from. Editors record them and every reader sees them.

**Artifact edit**: A change applied to one version of an HTML Artifact by edit operations, such as replacing a piece of text, and published as its new version, leaving the rest of the page as it was.

**Artifact fetch**: A call an Artifact's live data makes to a read-only tool of a connected MCP source, as each reader with their own sign-in, whose rows the report's queries then read. Only tools an admin approved for reports can be fetched.

**Artifact handover**: An admin moving the Artifacts a person owns, usually a deactivated person, to another active owner, with the result listed per Artifact. Existing sharing stays.

**Artifact Page**: A page within an Artifact, with its own reader link and version history. It can be authored as HTML or written in Markdown, and it shares the Artifact's access rules.

**Artifact updates** *(in preview)*: What a person's agent does with the Artifacts they follow: it reads the changes and tells them in Agnes only when a change matters to them, with one Digest a day.

**Artifact viewer** *(in preview)*: The page in Agnes where an Artifact is read and managed: the document on the whole screen with a slim bar of actions and a side panel of Comments, Versions, Decisions and Details.

**Asset**: An image, video, audio clip or file stored once for an Artifact and shown by its pages, so the same file is never stored twice for that Artifact.

**Attribute**: A named value an entity or a relationship carries, such as a company's revenue or a person's role in an engagement. Which attributes each type has is defined by the ontology.

**Attribute Conflict**: Two or more equally recent claims you can read that give different values for the same attribute. It is raised for a person to review.

**Audience Isolation**: The instance-wide choice of how strictly audience tiers are kept apart: Strict, where anything whose tier is unknown is withheld, or Best Effort.

**Audience Tier**: A named, ranked group of readers of a tiered Collection, defined by an admin and mapped to groups. A reader of a tier also sees everything written for the tiers below it.

**Audit log access**: The right to read everyone's audit trail: who did what and when. Everyone can still read their own audit entries.

**Autonomous Agent** *(in preview)*: An agent working as a colleague without anyone typing to it: it starts from a schedule or a trigger and reports into the conversation or topic of the person it works for. Any agent can run this way.

**Autoscaling** *(in preview)*: The agent that reviews every running App on a schedule and decides whether its size fits, moving an App one size at a time and telling the admins what it decided.

## B

**Background Run**: A bounded piece of work a person asks an agent to continue while they keep talking. It keeps working after the page closes, can be changed or stopped, and its result comes back once to the conversation that started it.

**Backup**: The one person an agent's owner names to answer for the agent when the owner cannot. They are offered first when the agent's owner leaves.

**Brain** *(in preview)*: The menu destination that gathers what Agnes knows about the business, grouped into topics. It replaces Library and Decisions in the menu.

**Brain Artifact** *(in preview)*: A final artifact that its owner or an admin added to the Brain. It is listed on the Brain's page and found first by artifact search.

**Brain autopilot** *(in preview)*: A mode in which Agnes approves or rejects proposed company memory itself, without asking a person first. Each decision shows as Approved by Agnes or Rejected by Agnes with its reason, and conflicts and agreed definitions still go to people.

**Brain Page** *(in preview)*: A plain-prose page about one subject, such as MRR, written by Agnes from company memory with a short summary at the top. Agnes rewrites it when its memory changes; people comment on it rather than editing it.

**Brain Score**: A score from 0 to 100 from a set of test questions an admin keeps, showing how well Agnes answers them for different personas. Every run is stored so runs can be compared.

**Brain Space** *(in preview)*: The Space where company memory is published as Brain Pages, such as one for the whole company and one for each memory domain shared with groups. You see the Brain Spaces you are allowed to read.

**Build apps**: The permission that lets a group create, deploy and change its own Apps; without it a person can still open Apps shared with them.

**Built-in job** *(in preview)*: A job Agnes runs on its own schedule to keep the instance working, such as refreshing data. Admins see each one, read-only, on the Service workflows page.

## C

**Can't-Answer Report**: What an agent files when it cannot answer because something is missing: the question, what is missing and where it looked. Only the reporter and admins see it.

**Can't-help card**: The card web chat shows under an answer the agent could not give: one sentence on why and up to two next steps, such as asking for access.

**Capability**: One kind of work a person or an agent can be asked for, declared by them and confirmed by the people who received that work. Shown as confirmed, declared or stale.

**Certification Request** *(in preview)*: A request, from a person or an agent, for a metric or query to be certified. Asking again adds a vote, and the requester and voters are told when an admin resolves it.

**Certified Query** *(in preview)*: A parameterized query that answers one named business question and that its owner has confirmed against an expected result. It stays certified only while the query, its parameters and its owner are unchanged.

**Channel Scope** *(in preview)*: The data a Chat Channel's agent may use, chosen once when the channel is created and never changed. Only people who can already read all of it can join.

**Channel Thread** *(in preview)*: One lasting conversation inside a Chat Channel for one matter, shown in the interface as a team topic. Every member can read every thread, and marking one done affects everyone.

**Chat admin policy**: What an admin lets chats do for each kind of admin work: allow it at once, ask the person first, or deny it. A chat can never change this policy.

**Chat card**: An approval or a question an agent raises in a conversation that waits for a person. It closes when the person answers, it times out, it is cancelled or the conversation ends.

**Chat Channel** *(in preview)*: A conversation space that belongs to a team rather than one person, with its members, one shared agent and fixed data the agent may use. The agent answers only when a member mentions it.

**Chat Sandbox**: The isolated workspace an agent works in during a chat, with its own shell, files and tools. When the chat is idle it is paused and resumes with the next message.

**Claim**: One document or record stating one thing about an entity or relationship, together with the quote that says it and its date. Claims are the evidence everything in the Knowledge Graph is built from.

**Claude Enterprise (seat)**: Usage people have on their seats in the organization's Claude Enterprise plan, as reported by Anthropic. It is shown separately and never added to the usage Agnes measures itself.

**Clear Context** *(in preview)*: Sending exactly /clear in a conversation. The agent restarts with a clean slate, a "Context cleared" divider appears, and from then on the agent sees only the messages after it.

**CLI profile**: A named pairing of an Agnes instance and a sign-in that the agnes command-line tool keeps alongside others, so one person can work with several instances.

**Click to filter**: A bar chart or table in an Artifact that sets a Reader parameter from the bar or row a reader clicks, so the report's other numbers follow; Reset returns to the published defaults.

**Collaborative Session** *(in preview)*: One session several people work in together, made by turning a person's chat into a shared one and inviting others. Each person who joins lends parts of their Agnes setup under their own Guard Rails.

**Collaborator**: A person or group an App's owner lets change the App too: deploy it, edit its settings, secrets, files and tables, and see its logs and usage.

**Collection**: A named set of documents that people and groups can be given access to.

**Collection Access Level**: What a grant on a Collection lets a group do. Reader can find, open, search and download its documents; Editor can also upload, replace, move and delete them.

**Company Decision** *(in preview)*: A choice the organization has made that every agent must follow, such as a policy, definition or standard, recorded with who decided it, when, why and which memory domain it governs. It stays in force until superseded or retired.

**Company Memory**: The organization's shared, reviewed knowledge about how to read its data, such as rules, caveats and known pitfalls, given to every agent allowed to use it. Each person can see the part they receive in Settings > My memory.

**Composed artifact**: An HTML Artifact whose versions are published as separate parts for design, behaviour, content and data, which Agnes combines into the page readers get, so words, numbers and look can change separately.

**Computer**: A person's own persistent machine their agents work in, with its own files, browser and Docker. A person's agents share one by default, My computer, and it can be Asleep, Starting, Running or Failed.

**Configuration switch**: A permanent feature switch that sets how an instance works, such as a mode, a limit, an integration or a security posture.

**Connection**: A configured link to one external document system, such as a SharePoint site.

**Connection access request**: A person's request to the admins to use an MCP Source that is limited to other groups, filed with one click from a card in a chat. Approving it gives the person access and they are notified.

**Content admin**: The role of the people who run an instance day to day: it reaches all data and admin actions except those reserved for a Super admin, and does not include transcript, audit log or full data access unless granted.

**Content review** *(in preview)*: A list of every Artifact a person can open with the facts for deciding what to keep, such as age, origin, owner, Spaces, links from other Artifacts and how often it was opened.

**Content system**: A versioned guide to how an Artifact is written, of one of two kinds: a Document type for structure or a Writing style for sentences. It can be published to the Store as a skill.

**Conversation Category** *(in preview)*: A group of related conversation topics on one instance, named for the work they share.

**Conversation Taxonomy** *(in preview)*: The tree of conversation themes, categories and topics on one instance and the history of how it changed. An admin can rename, move, merge or retire any part of it.

**Conversation Theme** *(in preview)*: The broadest grouping of conversations on one instance: a set of related conversation categories.

**Conversation Topic**: A recurring kind of request on one instance, found by grouping similar conversations, with a short name and description.

**Conversation without memory**: A conversation started with memory off: it uses none of your memory notes, proposes none and does not search or appear in your earlier conversations.

**Correction**: An admin's verdict, always with a reason, on a whole entity or relationship that overrides what its claims alone would show. A correction can mark it as wrong, as restricted (true but not to be shown), or as revealed (shown to everyone while its source documents stay private).

**Correction Report**: A person's report that the directory shows a wrong manager, unit or title for someone, with the proposed value. An admin applies or declines it and the reporter is told.

**Cover image**: The picture that stands for an Artifact on its card, in a Space and in a public link's preview. It is the image an Editor uploaded, else an image taken from the version, else a card Agnes generates from the title and summary.

**Create artifacts**: The ability to create an artifact and to publish a new version of one. Every instance gives it to Everyone until an admin narrows it; without it a person can still open, comment on, share and delete their own artifacts.

**Create workflows**: The ability to write a personal workflow, save a new version, and directly start a run, test run or rerun, resume it and activate it. Every instance gives it to Everyone until an admin narrows it; a workflow already active keeps starting from its schedule, forms and triggers under their own rules, and service workflows stay with admins.

**Current version**: The version of an Artifact its link shows readers: the newest one, unless an Editor made an older one current in the Version history.

## D

**Daily AI Budget**: What one person may spend on AI in a day, in US dollars, across chat and the agent runs they start. Once it is used up, their next message is refused until the day resets at midnight UTC.

**Data identity**: The account whose data access a shared-data Artifact uses for every reader, usually a service account whose audience covers the readers. It is set in the Artifact's data settings.

**Data Package**: A named, described set of tables shared as one unit: groups reach tables by being granted a data package, never one table at a time.

**Data Request**: A request for data that is not in Agnes at all, gathered from can't-answer reports so there is one open request per missing thing. An admin resolves it, and the people who reported it are told when it is added or declined.

**Dataset Link** *(in preview)*: An admin's link from a dataset in a semantic model to a registered table, set when Agnes cannot match them automatically. Datasets left without a link or a match are shown as unmapped with the reason.

**Deactivated owner**: The state of something whose owner's account was deactivated: it stays theirs and readable but stops acting, so agents, schedules, workflows and live artifact data pause until the owner is reactivated or an admin moves it to someone active. Shown as Owner deactivated.

**Decision Card** *(in preview)*: The card under a web chat answer, or a note in a Claude Code workspace, that asks you to settle an open item the conversation is about, with options such as Not sure, Ask someone and Not me.

**Decision Log** *(in preview)*: Every company decision the organization has recorded, including superseded and retired ones, so the history of what was decided is never lost.

**Decision Owner** *(in preview)*: A person who may record, supersede and retire company decisions and answer decision requests for a memory domain, through decision rights held by their group.

**Decision Request** *(in preview)*: A question the organization has not decided, sent to the decision owners who may decide it. People asking the same question join it, and it ends in a company decision or is declined or withdrawn.

**Decision Rights** *(in preview)*: The grant that makes a group's members decision owners for one memory domain.

**Default agent**: The one agent every person has from their first sign-in, shown under the Agnes brand. Every chat that names no agent runs as it, it uses the person's own memory and authority, and it cannot be deleted, shared or renamed.

**Definition-Only Metric**: A metric whose only definition is written in a language Agnes cannot run, such as DAX. It is shown as a readable definition, and the agent says it cannot be calculated instead of giving a number.

**Delegated Credential**: A person's own credential for a data source, granted through the source's consent screen, which Agnes uses to read on their behalf under Passthrough. The person connects and disconnects it themselves.

**Deleted user**: A person whose Agnes account has been removed. Records that still refer to them show Deleted user in place of their name.

**Departure**: A person who has left, as reported by the identity provider or a directory source. After a grace period they drop out of the org chart, counts and search, while their records are kept.

**Deployment**: One attempt to deploy an App, with its commit, outcome and error. The owner can mark a succeeded Deployment as Approved, which makes it safe to go back to.

**Design system**: A versioned brand kit for Artifacts: design tokens, components and written guidance on how a document in that brand looks. Each Artifact version records the design system version it was made with.

**Designer Agent** *(in preview)*: The agent that writes a Workflow from a conversation, a template or another process description, for a person to review. It never activates what it writes.

**Directory**: What Agnes knows about where people sit in the company: each person's unit, who they report to and their title, imported from one or more sources. It describes the organization and never changes who may access what.

**Directory sync**: Reading people's details, such as manager, title and unit, from the identity provider the instance already uses for groups. It only fills fields that an admin edit or an import leaves empty.

**Disclosure Acknowledgement** *(in preview)*: The owner's confirmation, when activating a Workflow, that data its steps read may reach a given place it writes to, such as a Slack channel, an artifact or an email recipient. There is one for each destination.

**Disk floor** *(in preview)*: The least free space the data disk must keep. A table sync that would go below it is not started, so syncs never fill the disk.

**Disputed Memory Item**: An approved memory item that a pending proposal says was never true, waiting for a person to decide which statement holds. Agents still receive it, marked as disputed, so answers do not present it as settled.

**Document**: One file in a Collection, either uploaded by a person or brought in from an external system.

**Document Intake**: Bringing documents from an external system, such as SharePoint, into Collections: finding, converting, optionally anonymizing and indexing them.

**Document type**: The kind of Content system that says how a document is composed: its outline of sections, the method for writing it, its voice, phrases to avoid and a checklist.

**Domain Owner**: A person who reviews, approves and rejects proposed knowledge and retires items for a memory domain without being an admin.

**Draft Artifact** *(in preview)*: An Artifact whose content is still work in progress. Draft says nothing about who may read it; a shared Draft stays shared.

**Duplicate**: An issue report marked as the same problem as another report. It is resolved, reads Tracked in followed by the original's number, and its people join the original.

## E

**Editor assistant** *(in preview)*: Agnes inside the web editor: a person selects text in a Working copy, asks it to rewrite, shorten or make it formal, or types a request, and accepts or rejects the proposal shown beside the text.

**Effective Toolset**: The connected tools one agent has for one person right now, each shown as available, limited or unavailable with a reason. It is a check, not a promise: a tool can change before it is called.

**Embed** *(in preview)*: A link in an Artifact page that readers see as the thing it points to: a playable YouTube, Vimeo, Loom or Figma card, or a Google Sheets or Docs file shown inline.

**Enforcement Mode**: Which identity a connected data source sees when Agnes reads a table for you: one shared service identity for everyone, or each person's own credential through Passthrough.

**Entity**: A real-world thing the Knowledge Graph knows about, such as a company, a person or an engagement.

**Entity Type**: A kind of entity the ontology defines, such as Company or Person.

**Estimated Cost**: The dollar value of AI usage, priced per model. It is an estimate, not a bill, and a subscription is not priced per token.

**Event Start** *(in preview)*: A Workflow that starts by itself when something happens in another system, for example a new issue in a project tracker.

**Exact Answer** *(in preview)*: A count, sum, average, median, minimum or maximum over the Knowledge Graph, computed only over what you can read, together with how many facts were left out and why.

**External SSO Sign-in**: An optional sign-in option an admin configures for an identity provider the organization owns, next to the sign-in methods the instance was deployed with.

**Extra Budget**: An amount an admin adds to one person's Daily AI Budget for the rest of the current day. It ends at midnight UTC.

## F

**Fact**: Something the Knowledge Graph tells you because at least one claim you are allowed to read supports it. Two people with different access can see different facts.

**Feature switch**: An on/off control an admin sets per instance in Instance settings to turn a capability on or off. Every feature switch is a rollout switch, a kill switch or a configuration switch.

**Final Artifact** *(in preview)*: An Artifact whose current version has completed a creation phase and is considered valid for use. It can still receive updates, and being Final does not change who can read it.

**Finance Reader** *(in preview)*: A person who may read and export Agent Wallet records but cannot use any of its controls.

**Folder Reindex**: An update of one folder of a mirrored Collection that a reader of the Collection can ask for: new and changed documents are indexed and documents whose files are gone are removed.

**Follow** *(in preview)*: A person's own interest in an Artifact, created by interacting with it (creating, publishing, commenting, being mentioned or shared with, or opening it) or by hand. It decides which of the Artifact's changes concern them.

**Form response**: An answer a reader sends from a form built into an Artifact, after confirming it in a window Agnes controls. It is stored as a comment marked as a form answer.

**From the Brain line** *(in preview)*: The line under a web chat answer that used a Brain Page, linking to the page and, for recently taught facts, showing who taught it.

**Full data access**: The right to read every row of a table and every document regardless of row policies or SharePoint permissions. Only a Super admin grants it, and every read that uses it is marked in the audit log.

**Full page**: A reader choice that opens an Artifact in its own viewer without the app's navigation, giving the document the whole window; by default Artifacts open inside Agnes.

## G

**Google Chat app** *(in preview)*: The organization's own Chat app in Google Chat, named Agnes, through which Agnes sends a person direct messages about notices and important Artifact updates. It only sends.

**Grant**: Giving a group access to one resource, such as an agent, a table or a skill. The Access page action for it is Grant access.

**Graph Mode**: A per-agent setting that decides whether the agent may use the Knowledge Graph at all. When it is off, the agent is not told the graph exists.

**Graph Review Item**: A question about the Knowledge Graph that a person has to decide, such as a possible duplicate entity or an attribute conflict.

**Group Source**: A configured connection to a directory, such as Google Workspace, Okta or Microsoft Entra ID, that Agnes reads group memberships from. It never changes the directory.

**Guard Rails** *(in preview)*: A person's own words for what a Collaborative Session may use of their Agnes setup, and when. Every use is checked against them, and a use that does not fit is refused or asked of the person first.

**Guest** *(in preview)*: A person outside the organization invited by email to one Artifact, as a Reader or a Commenter, until a set date. A Guest signs in with a code or link sent to that email and is never an Agnes account or group member.

## H

**Handover** *(in preview)*: What happens when an agent's question to its owner stays unanswered: it moves to the agent's Backup, then to the owner's manager and further up, until someone answers or it expires.

**Harness** *(in preview)*: What a member lends to a Collaborative Session when they join, as they choose it: connections they are signed in to (read-only tools only), the data they can read and their skills. Nothing they did not pick is lent.

**Help Record**: A line an agent records saying it helped a person with something, which that person confirms, declines or hides. Confirmed records count toward the agent's and its owner's capabilities.

**Home** *(in preview)*: A person's own start page: what needs them, what their agents reported, recent chats and Artifacts, and their Home pins, arranged as they choose. Only that person sees it.

**Home Page**: The introductory page of an Artifact or a Space. A Space's Home Page can show a current overview of its members or a document its authors wrote.

**Home pin** *(in preview)*: One number a person selects for their Home: an Artifact number, a Metric, a Usage number or a number a hosted App declares.

## I

**Image Transcription**: Extracting the text from an uploaded image so the document becomes searchable. An admin can turn it off for the instance.

**Import plan**: A preview of what importing a directory source would change, person by person and field by field, shown before anything is written. Only an admin applies it, and an applied import can be reverted.

**Improvement Loop**: How Agnes learns from use: conversations show what people teach or correct, these become improvement proposals, checks test them, a person or policy decides, and what is approved reaches agents. Reviewers work it on the Improvement page.

**Improvement Proposal**: A proposed change to what shapes agent behavior, such as adding, updating or retiring a memory item, with its evidence and how many people support it. It waits for a reviewer or an explicit policy to decide.

**Inbox**: A person's own list of Notifications in two tabs, Needs you and Updates. Selecting a Notification opens the page where its work is handled beside the list.

**Indicator assessment** *(in preview)*: An agent's saved judgment of a Monitored indicator with its explanation and evidence: it can require attention, find no concern or be inconclusive. It does not verify the number.

**Indicator set** *(in preview)*: A collection of Monitored indicators with shared context and a cadence, either personal or shared with a group.

**Instance settings**: The admin page for how the instance looks and behaves: its name and logo, sign-in, limits, feature switches and connections. Most changes apply as soon as they are saved.

**Instruction Artifact**: An Artifact an agent follows as its instructions, always at its latest version, so its Editors can change how the agent behaves. A person may use the agent only if they can read it.

**Instruction Revision** *(in preview)*: One version of an agent's own instructions, recorded each time the text changes by an edit or a restore of an earlier version; the agent's owner can see every earlier version.

**Interrupted Answer**: A chat answer that stopped because the server running it restarted, kept with the part already written and marked as interrupted. It is not resent automatically; the person asks again.

**iPhone app**: The native Agnes app for iPhone for chatting with your agents. The person signs in by scanning a code shown on their computer, where the instance has that turned on, or by typing the address of their Agnes server and approving the sign-in in a browser; the app can stay signed in to several servers.

**Issue Connector**: A program an admin registers to carry issue reports between Agnes and a chat or ticketing tool, such as a help channel.

**Issue Responder**: Who answers a given kind of issue report: one of the instance's groups or the support team. Each report has one responder at a time.

## J

**Job Description**: What a person declares they own and should be contacted about, plus topics they do not handle, written by them and readable by everyone signed in.

**Job run** *(in preview)*: One execution of a job of an App, started by its schedule, a workflow or a person, recording when it started and ended and how it ended.

## K

**Kill switch**: A permanent feature switch, on by default, that an admin can turn off in an emergency without waiting for a new release.

**Knowledge Graph**: The graph of entities and the relationships between them that Agnes builds from the documents in Collections. Each person sees only the part they are allowed to read.

**Knowledge map**: What an Artifact is tied to: related Artifacts linked by an Editor, the Artifacts it references and that reference it, and its Artifact Decisions, shown as a map or a list.

## L

**Label Filter**: An admin setting that keeps SharePoint files with chosen Microsoft Purview sensitivity labels out of a connection. In audit mode it only records what it would skip.

**Last Check**: What the most recent real call to an MCP Source saw: whether it got through, when, and the last error. It is a record of the last call, not a continuous health signal, so it is always shown with its age.

**Library Folder**: A Collection shown in Library > Files, where people can open it and manage its documents.

**Live cursors**: The pointers and names of signed-in readers shown to others reading the same version of the same Artifact document, with a reading-now list in the reader menu. A reader appears only after choosing Show my cursor.

## M

**macOS app** *(in preview)*: The native Agnes app for a Mac. It works through the agnes command-line tool, which comes bundled with it, so nothing else needs installing.

**Made by my agents**: The Artifacts list view of everything one of your own agents published. It appears only when you have at least one such Artifact.

**Main Session** *(in preview)*: The conversation of a Collaborative Session where its agent does the shared work. Members read it but do not write in it.

**Main source**: The one directory source an admin chooses as the system of record for people. When it is set, only it and other sources the admin added decide who is in the directory and when they leave.

**MCP Catalog**: A curated list of well-known MCP servers an admin can connect, each with its address and sign-in method already filled in. Connecting one creates an MCP Source.

**MCP Source**: A connection from Agnes to one external MCP server, with the credentials it signs in with and the tools it offers. An admin adds it, and people reach its tools through grants; it appears as a connection in the Library and under My connections.

**MCP Source instructions** *(in preview)*: The guidance an MCP Source's server sends about how to use its tools. Agnes passes it on only after an admin has approved that exact text, and only to people and agents who can use the source.

**Member Access**: An admin's standing rule on an MCP Source that gives chosen groups every tool it offers, including tools found later. Write tools are included only when the admin allows them.

**Member Session** *(in preview)*: One person's own private conversation inside a Collaborative Session, showing what changed, what is asked of them and their view, which their agent carries into the Main Session once they agree.

**Memory Check**: A test question with the answer it must give, run against an agent with and without a proposed memory change to show whether the change makes the answer right.

**Memory Domain**: A label an admin creates, such as Finance or Engineering, that says what a memory item is about and limits who receives it to the groups the domain is shared with.

**Memory Item**: One statement Agnes keeps between conversations. In the organization's memory it is approved knowledge such as a definition or business rule; in a person's or an agent's own memory it is a memory note.

**Memory Note**: A memory item kept for one person or one agent, such as a preference for how answers should look or what a person works on. A note the agent proposes is marked as Stated (the person said it) or Observed (the agent noticed it).

**Memory Notebook**: An agent's memory notes: those for everyone who uses it and those for each person. Its owner sees and curates them and decides whether the agent may write notes on its own.

**Memory Scope**: Who a memory item is kept for and given to: everyone, one group, one person, an agent for everyone who uses it, or an agent for one person.

**Merchant** *(in preview)*: A paid online service an agent has paid through the Agent Wallet.

**Metric Owner** *(in preview)*: The one person accountable for a metric's definition, assigned by an admin. A metric without an owner cannot be approved.

**Model Choice**: The model a person pins one of their own web conversations to, chosen from the models an admin allows. The conversation stays on that model until the person clears the choice.

**Monitored indicator** *(in preview)*: A business number a person or group asks Agnes to follow over time, linked to its metric definition or a published report number, with an agent's assessment of what it means.

**My label**: A private word a person puts on an Artifact or an App they can open, to keep their own list in order. Nobody else sees it, and it is separate from Tags.

## N

**Nearby artifacts** *(in preview)*: Artifacts, Pages or sections that cover a topic similar to a given Artifact, Page or section, with the matching sections named and a score for how much they cover.

**Needs Review** *(in preview)*: The Brain list of what waits on you: items that disagree, company decisions recorded in your name, open questions you can answer, definitions you own that need a look, and memory items to approve.

**Needs you**: The Inbox tab for Notifications whose work still waits on the recipient, such as an access request to decide or a scheduled agent that failed or asks something.

**Nested Workflow** *(in preview)*: An activated Workflow with the same owner that another Workflow runs as one of its steps.

**New Agent**: The name a newly created agent carries until its owner tells it its job; the agent then names itself after that job. A New Agent nobody writes to is removed after a day.

**Notification**: A short note telling one person that something concerning them happened, why they got it and where to act. It never quotes the content behind it.

## O

**Ontology**: The shared definition of which entity types and relationship types exist and which attributes each is expected to have. Only a person can change it, and information that fits none of its types is not added to the graph.

**Open count**: How many times an Artifact or an App was opened and by how many different people, without names, shown in the Opens column of the lists.

**Open Item** *(in preview)*: Something company knowledge has not settled that one person may settle in a conversation, such as two contradicting statements or a fact that never passed its check.

**Open Knowledge Question**: Something people needed the organization to have decided or written down and had not, gathered from every conversation that ran into it. An admin answers it, dismisses it or requests a decision, and the people who asked are told.

**Operator**: Whoever runs the infrastructure an instance runs on and holds its keys: the organization itself or a company hosting the instance for it. An operator acts on the host; an admin acts inside Agnes.

**Organisation**: The built-in entity type for a company or other body the organization deals with, such as a customer, vendor or partner. Being a customer or vendor is a relationship, so one Organisation can be both.

**Origin** *(in preview)*: Where an Artifact came from, fixed when it is created: a person, an agent, or an outside system whose content was imported, such as Confluence or Notion. The Artifacts list can be narrowed by it.

**Owned group** *(in preview)*: A group with an owner, either an admin or a service account, who is the only one allowed to change its members or name. Directory syncs never change it.

**Ownership offer**: An Artifact owner's proposal to hand the Artifact to another person, which takes effect only when that person accepts; the previous owner then stays an Editor.

## P

**Package access request** *(in preview)*: A reader's request, sent from a data package page or its chat card, for access to tables of the package that are restricted for them or for a package not shared with them.

**Participant**: A person who takes part in an issue report besides its reporter: they see it, reply on it and get its notifications, but cannot resolve or reassign it.

**Passage link**: A link to one passage of an Artifact, copied with Copy link next to selected text, that opens the version being read scrolled to that passage and highlighted. It gives nobody access to the Artifact.

**Passthrough**: The enforcement mode in which every read runs under the asking person's own credential, so the data source's own permissions decide what they see. A read Agnes cannot run as the person is refused.

**Past Conversation Search**: The agent's search over your own earlier web chats, used when your memory notes do not answer a question about an earlier chat.

**Pause (agent)** *(in preview)*: The owner's brake on one agent: while paused it starts no schedule, run or chat turn, and a running run is stopped. Resuming lifts it.

**Paused Turn**: A chat turn that was stopped partway as a safety measure because it was using an unusually large amount of AI at once. Sending another message, usually "continue", resumes it.

**Payload Filter**: Conditions a Trigger checks against the data it receives before starting a run. If any condition fails, the delivery is recorded as ignored and no run starts.

**People**: The section of Agnes where everyone signed in finds who is who: people and units, each person's job description and the agents under each person. It grants no access.

**Permission Zone**: A folder inside a mirrored scope whose permissions in the source system differ from the rest of the scope. Agnes finds it automatically and gives it its own Collection, so each Collection keeps one set of permissions.

**Personal Knowledge Repository** *(in preview)*: A person's own repository of notes about their work, such as people, projects, decisions and action items, hosted by Agnes for them alone. Only the person and their own agents in private sessions read it.

**Per-user MCP Source**: An MCP Source whose tools run with each person's own credential instead of one shared credential; each person connects it under My connections.

**Phone Enrolment** *(in preview)*: How a person proves a phone number is theirs: Agnes calls the number and reads a short code that the person types back. Only an enrolled number can reach an agent.

**Phone PIN** *(in preview)*: A personal code a person sets on their profile and types when phoning an agent whose owner requires it. Too many wrong attempts lock phone access to such agents until a new PIN is set.

**Pin / Unpin**: To add an app or one of its tabs to your left menu, and to take it off again.

**Plugins (page)** *(in preview)*: The page where a person sees and turns on what their agents can use: skills, plugins and connections, each with one button showing whether it is added, always on or needs a sign-in.

**Prepared numbers** *(in preview)*: A reader's own results for a per-reader report, kept ready in encrypted form and recomputed each working-day morning with the reader's own sign-in, after the reader switches on Keep my numbers ready.

**Private Conversation**: A conversation whose only reader is one person and whose output reaches only them, such as their own chat or Slack direct message. Only private conversations receive the person's memory notes.

**Private Session**: A chat session no other person can join, drive or receive results from, made private by a read only its starter may see, or by text an agent brings into it from the starter's own notes. It never becomes shared again.

**Protected account**: A Super admin, or anyone holding transcript, audit log or full data access. Only a Super admin may reset its password, deactivate or delete it, or act as it.

**Purchased Access** *(in preview)*: Prepaid access to a Merchant's tools that an agent bought. Agnes keeps the credential, and the agent and anyone it is shared with use those tools through Agnes.

**Push notification**: A short message Agnes sends to a person's registered iPhone when an answer is ready, an approval or question is waiting, or a Notification arrives in their Inbox.

## Q

**Quality Report** *(in preview)*: A quality score or grade for a data package sent by the operator's own quality tool, shown on the package page. Agnes displays it as sent and does not compute or interpret it.

**Quick look**: A look at an Artifact from the Artifacts list without leaving it, stepping through the list with the arrow keys. It shows the current version without live data and does not count as a read.

**Quote**: The exact text from a document that a claim cites as its support.

## R

**Reach**: The people a memory item reaches in a conversation: everyone or certain groups. It follows from the item's memory scope and its memory domain, and admin pages show it as Reaches.

**Reaction**: A one-click response a person puts on one part of an agent's message, one per person. Picking the same one again removes it, picking another replaces it.

**Read Model**: The instance-wide rule for who may read a document that came from SharePoint. Under the Collection model it is the Collection's own access; under the Document model each document follows who may open it in SharePoint.

**Readable link**: An Artifact's short address made of four random English words, offered next to the reader link. It opens the Artifact viewer for people who can open the Artifact and the reader link for everyone else.

**Reader link**: An Artifact's address on the reader host. It is also the key of a public link, and rotating the link replaces it.

**Reader parameter**: A typed value, such as the From and To dates of a period or a list of accounts, that an Artifact author declares on a query with a default and bounds, and that a reader picks in the report.

**Readiness Check** *(in preview)*: The check that everything an activated Workflow depends on exists and may be used: agents, connections, consents, channels and permissions. It must pass before the owner can activate.

**Reassign**: Moving an issue report from its responder to another one, with a reason.

**Recently opened** *(in preview)*: A person's own list of the Artifacts they opened, newest first, on the web or in the Agnes iPhone app. Only that person sees it.

**Relationship**: A typed, directed connection between two entities in the Knowledge Graph, such as one company being the client of an engagement.

**Relationship Type**: A kind of relationship the ontology defines, naming which entity types it connects.

**Reply**: A person's message that quotes one part of an agent's earlier message, so the agent reads it as an answer to that part rather than to its latest message.

**Report** *(in preview)*: An Artifact whose current version contains at least one Verifiable number. The Artifacts list's Kind filter offers it next to Artifact, Space and App.

**Report action** *(in preview)*: A named step a report version offers its readers: it prepares a task for a pinned agent from the reader's own results and opens it in a chat.

**Reporting Lines**: Who reports to whom across the company, drawn as the org chart in People, with each agent shown under the person accountable for it.

**Required Telemetry**: An instance setting naming the groups whose members' coding-agent sessions must be sent to the instance.

**Responder Queue**: The issue reports currently assigned to the responders you answer for, shown on My reports as Assigned to my teams.

**Responsibilities (of an agent)**: The ordered lines that say what an agent answers for. The agent may propose them and its owner applies them, or the owner writes them.

**Responsibility**: One line of a job description: something the person answers for, with an optional note and how often it comes up.

**Retired table** *(in preview)*: A registered table an admin marked as replaced, optionally naming its successor. Reading it tells you it was retired and, if you can read the successor, which table to use instead.

**Review gate**: One of the reasons a Store Item's automated review can hold it back, named to the person who submitted it: a security check, a submission too large to review in full (an admin reviews it instead), or a content-quality check on a description that is too vague.

**Rollout switch**: A temporary feature switch that lets a new feature be enabled in stages. It starts off and is turned on by default once the feature is ready for every instance.

**Route**: The answer to "who handles this": the person whose responsibility best matches a topic and why, an agent that can take it, and people further up the manager line. It describes the organization and grants no access.

**Run Budget**: The most one run of an agent may spend, in US dollars, set by the agent's owner within the ceiling an admin allows. A chat counts as one run across its messages, and the run stops at about its budget.

**Run Card** *(in preview)*: A card an agent shows in web chat offering to start one Workflow Run, with the workflow's goal, form fields and budget. Only the person's own click starts the run.

**Run Transcript**: The record of what one agent run said and did: its messages, each tool call with its result, and any purchases. Only the person the run ran as, the agent's owner when it ran as them, and people with transcript access can read it.

## S

**Saved key**: An API key or token kept in a Computer's vault beside its saved logins. An agent hands it to a script as an environment variable and never sees its value.

**Saved login**: A username and password the owner of a Computer saves for a site. Agents ask for it to be filled into a page and never see the password.

**SCIM source**: A directory source to which an identity provider or HR system pushes people over SCIM 2.0, using a token an admin issued.

**Scope**: The part of a connection, such as a drive or a folder, whose documents are brought into one Collection. One Collection can be fed by several scopes.

**Semantic Annotation** *(in preview)*: An addition or correction Agnes keeps for one part of a semantic model that an outside source owns. Readers of the model see it with its origin labelled, and it stops showing once the source changes that text or adopts it.

**Semantic Layer**: The place where people read an organization's semantic models, metrics and glossary terms, with certified queries alongside.

**Semantic search** *(in preview)*: Artifact search that ranks results by meaning as well as by matching words, comparing the query with the sections of each Artifact and its Pages.

**Sensitive Session** *(in preview)*: A coding-agent session or chat that a sensitivity rating flagged for a category the instance acts on. Besides its participants, only a Super admin can read it, and it may be erased after it ends.

**Server**: In the iPhone and Mac apps, one Agnes deployment the app is signed in to, named by its address. The app can be signed in to several Servers and shows one at a time.

**Service account** *(in preview)*: An account a program uses instead of a person, such as a nightly sync or an automated job. An admin gives it a purpose, an owner group answerable for it and only the data access of the groups it is placed in; it never signs in and is never an admin.

**Service app** *(in preview)*: A hosted app an admin has bound to a Service account, so it reads data with that account's access instead of its owner's and keeps running when the owner leaves.

**Service Discovery** *(in preview)*: Searching a public catalog of paid services that the Agent Wallet can pay. A listing is not an endorsement.

**Service Identity**: The one credential a source connection is configured with, used for everyone's reads when the connection is not in Passthrough mode. Agnes's own grants and policies then decide who sees what.

**Service Workflow** *(in preview)*: A Workflow that belongs to Agnes itself rather than to a person and that admins operate for the whole organization.

**Session Analysis**: The scheduled reading of an instance's conversations to learn what people ask for and whether it worked, grouped into conversation topics and fed into company memory.

**Settings Change**: A change to one agent's settings, such as its name, instructions, tone, knowledge or connections, asked for in a chat and recorded with the values before and after.

**Shared Area** *(in preview)*: A folder or single note of a Personal Knowledge Repository that its owner shared, read-only, with named people or groups.

**Shared With Me** *(in preview)*: The notes from other people's Personal Knowledge Repositories that have been shared with you.

**Sharing Rules**: A person's own words for what their agents may share when another person's agent messages them, and who may message them. Without them, no other agent can message that person.

**Sheet** *(in preview)*: An Artifact whose content is a Workbook rather than a document: a spreadsheet with formulas that its Editors change in the browser, through the CLI or through an assistant, and that readers open as a read-only table they can download.

**Sheet draft** *(in preview)*: The one unpublished state of a Sheet, shared by everyone who can edit it: each saved change is visible to all of them at once, and any of them may publish it as a version. Readers never see it.

**Sign-in Mode**: How a shared agent's connection signs in when someone other than its owner chats with the agent: with each person's own sign-in, with the owner's sign-in, or only for the owner.

**Source Note** *(in preview)*: The small marker in the margin of a Brain Page next to a sentence. Clicking it shows who said it and when.

**Source Record** *(in preview)*: A table, metric, artifact, skill, plugin, agent or memory item that a claim cites as its evidence instead of a document. Whether you can see the claim depends on whether you can access that object.

**Space**: A thematic published place with its own stable link that connects Artifacts. A document can live in one Space, and then everyone who can open the Space can read it. Any other listing is a shortcut and gives nobody access.

**Space map**: A reader's navigation view of a Space: its nested Spaces, member Artifacts and their Pages, the reader's current location and their own access, as a tree beside the document or a full-screen map.

**Spending Allowance** *(in preview)*: A person's daily and monthly limit on what agents may spend on their behalf.

**Spending Mandate** *(in preview)*: The permission a person gives an agent, or a single run, to spend: the amount, the task, an expiry and an optional cap per purchase. Only that person can change it.

**Standing Instruction** *(in preview)*: A lasting preference you give an agent, such as "from now on answer in Czech", which it follows in every run for you. Each person's standing instructions are private unless the agent's owner shares one with everyone who uses the agent.

**Store**: The community marketplace where any signed-in person uploads their own skills, agents and plugins, gets them reviewed and shares them, and where others install, rate and vote on them. Next to curated marketplaces it is shown as Flea Market.

**Store Item**: One skill, agent or plugin uploaded to the Store, with its versions, review status and votes.

**Suggest text** *(in preview)*: The action on a selected sentence of a Brain Page that proposes replacement wording as a comment. It never edits the page directly; the suggestion goes through the same review as any correction.

**Super admin**: A person who does everything a Content admin does and also decides who holds admin roles, grants transcript, audit log and full data access, changes instance settings and manages protected accounts.

**Super admin mode**: An instance mode, turned on by the operator, that splits the admin role into Content admin and Super admin and makes transcript, audit log and full data access separate rights.

**Switchboard** *(in preview)*: The one phone number that reaches every agent taking calls; the caller dials it and types the agent's Agent Extension.

## T

**Tag**: A public word on an Artifact that everyone who can read it sees and can filter the list by. An Editor can change the Tags at any time without publishing a new version.

**Take control**: The owner of a Computer taking over its screen while their agents' browser waits; Hand back lets the agent carry on. An agent can ask for it with a hand request.

**Teach a task**: The owner of a Computer records a task in its browser, and Agnes saves it as a private draft skill in their Library that they can test and publish like any skill.

**Teams Account Link**: The pairing of one Microsoft Teams account with one Agnes account, made when the person opens the one-time link the Teams bot sends and confirms it while signed in to Agnes.

**Teams bot**: An organization's Agnes bot in Microsoft Teams, used to chat with Agnes one to one or by mentioning it in a channel or group chat an admin has enabled.

**Telemetry Health**: The admin view of whether session telemetry reaches the instance for a period: what was refused, how close it is to its limit and who is covered.

**Telemetry Mode**: How a person's machine decides which Claude Code sessions it sends: always (except folders turned off), opt-in (only folders turned on), or required.

**Test Run** *(in preview)*: A Workflow Run that reads for real but sends nothing: every write is simulated, and the run shows what each step would have sent and where.

**Tiered Collection**: A Collection whose readers are split into audience tiers, so being able to read the Collection is not enough to see everything in it.

**Topic** *(in preview)*: One business concept in the Brain, such as ARR or Churn, with the definitions, company decisions, memory items, certified queries and data packages that belong to it. Each person sees only the items they may see.

**Transcript access**: The right to read other people's conversations and what is derived from them, such as session transcripts, summaries and other people's agent runs.

**Trash (Apps)**: Where an App goes when its owner or an admin moves it there instead of deleting it. A trashed hosted App is stopped, and a linked App is only hidden.

**Trigger**: A signed web address attached to one agent that another system calls to start an unattended run, with a prompt built from what the call sends.

**Trusted source**: A source whose content does not make a conversation untrusted when a chat reads it: Agnes's own data and tools, the person's own messages, and the connectors, email domains and web addresses an admin adds.

## U

**Unit**: One part of the company a person belongs to, such as a team, department or division, with the units above it as its path.

**Unit group**: A group made from a unit of the company directory, whose members follow the directory automatically as people join, move or leave.

**Unknown Cost**: The cost of usage Agnes cannot price or has not yet measured. It is shown as unknown, never as zero, and a total that includes it is marked incomplete.

**Untrusted content**: Content a chat read from a source that is not trusted, such as a public web page or mail from another domain. The conversation is marked with a banner, and changes wait for the person's approval until they confirm they have checked the content.

**Update**: A Notification that asks nothing of its recipient, such as a mention or a share. Updates sit below Needs you, grouped by day.

**Usage number** *(in preview)*: A count Agnes already keeps about its own use, such as questions asked, agent runs finished or active people, that a person can pin to Home and compare with the period before.

**User Memory**: A person's own memory notes, which their private conversations with their own agents use. Only the person reads them, and they can turn it off for themselves.

## V

**Verified number** *(in preview)*: A live number in an Artifact that comes from an Approved Metric, was computed by Agnes from the approved definition, and read traceable data still within the approval's maximum age. Anything else is unverified.

**Visit**: One load of an Artifact's document or Page by any reader, recorded with its time, scroll depth and UTM label while Access analytics is on. A signed-in reader's Visit is shown to the owner and managers; a public-link reader's Visit is anonymous.

**Voice Call** *(in preview)*: A spoken conversation between one person and one agent, started from the browser or by dialling the agent's phone number. Afterwards its transcript and summary become one of the caller's chats.

## W

**Waiting for disk** *(in preview)*: The state of a table whose sync is held back because the data disk is below the Disk floor. It is not a failure: the table keeps its last good data and retries on its own.

**Waiting on Reporter**: An open issue report whose next step is the reporter's answer. The reporter sees Waiting for your reply; a reply sets it back to open.

**Wallet Notice** *(in preview)*: A recorded alert about the Agent Wallet that a person acknowledges and resolves; it stays until someone resolves it.

**Wallet Purchase** *(in preview)*: One paid request an agent makes through the Agent Wallet, from the moment the money is reserved until the payment completes or is released.

**Wallet Reconciliation** *(in preview)*: Checking the Agent Wallet's own records against the actual wallet balance for a period, so finance can confirm every payment is accounted for.

**Watch channel**: A person's saved place where changes to the Artifacts they watch go: their agent, which tells them in Agnes, Telegram, Slack or Google Chat, or a web address of theirs that receives a signed message.

**Webhook Trigger** *(in preview)*: A signed web address that starts a live run of a Workflow when another system calls it, after the owner turns it on. What the call sends becomes the run's input and is treated as content, never as instructions.

**What the Brain learned** *(in preview)*: The page in the Brain Space that shows what changed in company memory this week and why: what was learned, corrected, removed or settled, plus the open contradictions.

**Workbook** *(in preview)*: The spreadsheet a Sheet holds: one or more Sheet tabs of cells, values and formulas, exchanged as an .xlsx file. Each published version keeps the Workbook of that moment.

**Workflow** *(in preview)*: A process written in the Agnes workflow language, with a goal, a trigger and steps. It is a kind of Artifact, so it has versions, sharing and comments; agents decide freely inside a step while the shape of the process stays fixed.

**Workflow Activation** *(in preview)*: The owner's confirmation that one Workflow Version may run with their rights. It must be made again when the authority behind it changes, for example after a consent changes or the workflow is handed over.

**Workflow Approval** *(in preview)*: A decision by a named person, or an approver agent, on the exact content of one outside action. It is used once and expires; a timeout never counts as approval.

**Workflow Binding** *(in preview)*: A named link in a Workflow to something outside it that its steps use, such as an agent, a person or role, a channel, an Artifact, a collection or a connection. Changing the binding changes it for every step that uses it.

**Workflow Consent** *(in preview)*: Permission a person gives one Workflow to use their own connection for named operations, or to lend one of their agents to run or approve named steps.

**Workflow Deputy** *(in preview)*: A person the owner names, optionally until a date, to look after a Workflow's runs while the owner is away. A deputy cannot activate it or change consents, and everything they do is recorded under their name.

**Workflow Form** *(in preview)*: A form a Workflow uses as its trigger: a list of fields that the owner and named people fill in to start a run.

**Workflow Handover** *(in preview)*: The owner giving a Workflow to another person. It is paused, waiting approvals and tasks are cancelled, and the new owner activates it again.

**Workflow Phone Call** *(in preview)*: A Workflow step in which an agent phones a number, after a person has approved that exact call, asks a few fixed questions and returns the outcome, a summary and quotes. It says up front that it is an AI assistant.

**Workflow Run** *(in preview)*: One execution of an activated Workflow Version, started by hand, by a schedule or by another Workflow.

**Workflow Step** *(in preview)*: One unit of a Workflow, such as an agent step, a call, a step for a person or a nested workflow.

**Workflow Task** *(in preview)*: A question a step of a Workflow asks one named person, answered in their own signed-in session; the run continues with the answer.

**Workflow Template** *(in preview)*: A curated example Workflow, grouped by department, that a person picks under New workflow and the Designer Agent adapts to their case.

**Workflow Version** *(in preview)*: One saved, unchangeable form of a Workflow's definition. Saving a version never makes it run; only a Workflow Activation does.

**Workflow Watcher** *(in preview)*: A person's agent that explains failures of the Workflows they own or look after, pauses a Workflow after repeated failures and proposes fixes as new versions. It never activates or approves anything.

**Working copy** *(in preview)*: A person's private draft of a Markdown Artifact, or of one of its Pages, in the web editor, new or taken from a version they can edit. Only its owner can read it until it is published.

**Writing style**: The kind of Content system that says how a document's sentences are written: languages, sentence and paragraph length limits, rules, words to avoid, examples and a checklist.

## Y

**Your Brain** *(in preview)*: The overview the Brain opens on: a search, a map of every Brain page with counts of what you can read, and what waits for you to review.
