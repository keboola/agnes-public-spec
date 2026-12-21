# Artifacts

## Summary

Artifacts are self-contained HTML or Markdown documents (reports, one-pagers, dashboards, diagrams, slide decks) published at a stable link. Every publish creates a new numbered version while the link stays the same, so everyone who received it sees the current version. Each artifact has its own sharing (Reader, Commenter and Editor roles for groups and people, everyone signed in, or a public link), comments, recorded decisions and optional live data that refreshes from governed data in Agnes instead of a pasted snapshot. People, their AI agents and unattended jobs publish under the same rules, which makes an artifact the standard way to hand a result to colleagues and, where allowed, to people outside the organization.

## Who uses it

- **Authors and analysts**: publish from a chat, the Library, an upload or the browser editor, and improve the document version by version.
- **Readers and reviewers**: open the link, comment, ask Agnes about the document, watch it for changes.
- **AI agents**: create, read, comment on and, with permission, edit artifacts through the same tools as people.
- **Automations**: jobs and CI pipelines publish new versions under a service account.
- **Guests**: people outside the organization invited to one artifact (in preview).
- **Admins**: enable the capability, choose which groups may create artifacts, control public links and guests, review the inventory, hand over a leaver's artifacts, approve live-data authors.

## What you can do

### Create and publish

- In preview, editors can review an agent’s suggestions against the original comments, ask for revisions and publish only accepted changes together in one version.

- Publish any `.html` or `.md` file from a chat or the Library, upload or paste at the Artifacts page, or use `agnes artifact create`.
- **New report** opens a chat that builds a decision report from the organization's starter and suggests decisions from catalog entries the person can read.
- Besides its reader link, every artifact gets a **readable link** of four random words unrelated to the title.
- Fonts are served by Agnes itself, so opening an artifact sends no reader's address to a font provider.
- Scheduled agents publish from a file in their sandbox; they add versions only to artifacts they can edit, a new artifact starts private, and making it visible to everyone still waits for a person.

### Versions and status

- Each publish is an immutable numbered version; older versions stay available. A publish based on an outdated version is refused instead of overwriting a colleague's change.
- Editors can make an older version current and compare any version with the current one, including side by side with changed blocks highlighted.
- **Draft / Final** status with a **Valid until** date and expiry reminders. Status never controls who can read; an admin can turn Draft/Final off for the instance.
- Readers are told when a newer version appears; a wall-screen mode follows new versions and refreshes live data no faster than the author allows. **Present as slides** works from the document menu.
- **Live cursors**: signed-in readers of the same version see each other's pointer and who is reading now. Nobody is shown until they choose to be; an Editor can turn it off per artifact, an admin for the instance.
- **Open counts**: everyone who can see an artifact or a hosted app sees how many times and by how many people it was opened, without names; an admin can limit this to items whose owner tracks readership.

### Sharing and access

- Three roles for groups and people: **Reader** (reads; comments while commenting is open to everyone), **Commenter** (always comments), **Editor** (publishes versions, changes settings, handles comments).
- **Who can open the link**: listed people and groups only, **everyone signed in**, or a **public link** without sign-in. The owner can set a **password** on a public link and **rotate the link**, retiring the old address for good.
- **Access end dates** on the public link, on everyone-signed-in access, on a group or on a person; afterwards that route is closed on every path (web, API, agents, anonymous readers).
- **Access requests**: a signed-in person sees who owns the artifact (never the owner's email), who the request goes to and when it was last updated, and asks with a short message. The owner picks the role or declines, from the artifact page or the request email, which changes nothing until the owner confirms.
- Owners can share from the chat ("give the Sales group edit access") with an Undo card; making an artifact public or open to everyone still needs an approval card.
- Shares notify people by email, Slack, Telegram or Google Chat where set up. **Share** opens one dialog with access requests, people, groups, roles and the link. A focused settings layout is in preview.

### Guests from outside the organization (in preview)

- An Editor invites a person by email as **Reader** or **Commenter** of one artifact for 7, 30, 90 days or a year.
- A guest gets no Agnes account and sees nothing else. Sign-in uses a one-time emailed code valid for 15 minutes; a session lasts at most 12 hours and never past the invitation's end.
- Guest reads are recorded under the guest's name, and the invitation says so. With Access analytics on, so are active time and scroll depth. Artifacts with live data cannot have guests. Invitations are rate limited.

### Comments, forms and decisions

- **Passage comments** on selected text, **document comments** (such as a full suggested rewrite from a reader's assistant), replies, reactions and Markdown.
- The author marks each comment **Addressed** in a version or **Dismisses** it; filters by status and person; links to a passage or comment keep pointing at the same text in later versions.
- `@mentions` notify only people who can read that comment. Owners choose whether anyone who can open the artifact may comment and whether all comments are visible to everyone or each person sees only their own.
- **Incorporate into a new version**: Agnes drafts the edit for one comment and asks for approval before publishing and again before marking it addressed.
- **Forms in the document**: readers confirm exactly what is sent; answers arrive as comments marked as form answers.
- **Decisions**: Editors record outcomes (accepted, rejected, deferred), who decided, the version and the source comments; a new decision can supersede an old one. Agnes can suggest decisions from a version's changes, saved only after an Editor accepts them.

### Live data

- An artifact can carry **named queries** that fill its charts and tables, in one of two modes:
  - **Shared**: queries run once under an admin-managed service account; every reader sees the same numbers. The account must be able to read every table and may serve only the groups an admin chose.
  - **Per reader**: each query runs as the reader, who sees only the rows they may see. Publishing it requires an admin-approved live-data author, and each version passes a security check before its data is shown.
- **Verified numbers** (in preview): a query can use an approved metric or a certified query; numbers count as verified only while the approval stands and the data is traceable and fresh. Readers open **Check numbers** for the proof and can **Request certification**.
- Report components (KPI card with target, table, chart, provenance), reader filters the metric owner allows, reader-chosen date ranges and parameters, click-to-filter. A filter can only narrow, never widen, what a reader sees.
- Author-set refresh interval within an admin floor; per-query row limits that show an error instead of partial data; a per-query data status view.
- **Numbers from connected tools**: a per-reader report can take rows from tools such as Linear or GitHub, fetched with the reader's own sign-in. Only read-only tools an admin listed can be used; the list starts empty.
- In preview: per-person data approvals for shared data, prepared per-reader numbers visible only to that reader, staying on the last approved version while a new one is checked, and report actions that pass numbers to an agent the reader may run.

### Precise edits and render

- Precise text edits to HTML artifacts (markup and scripts untouched) with a receipt; composed artifacts keep text, data, design and behaviour apart, and the owner can **lock the look**.
- **Render**: a headless-browser check at desktop, tablet and phone sizes reporting console errors, failed requests and whether live data loaded, run with the requester's own access. It needs a renderer on the instance; without one, editing and publishing still work.

### Editing in the browser (in preview)

- Write or edit Markdown in the browser; changes live in a private, auto-saved **working copy** until published. **Edit with Agnes** rewrites or shortens selected text.
- **Sheets**: spreadsheet artifacts with formulas and `.xlsx` import and download.

### Pages and Spaces

- **Pages**: extra Markdown or HTML pages inside one artifact, each with its own versions; they share the artifact's access. A page tree, with pages under one another, is in preview. Page links survive link rotation; backlinks and a page map show how pages connect. Agents can read and replace one section of a page.
- **Spaces**: an artifact acts as a homepage for several artifacts, and Spaces can nest. A document can live in one Space: everyone who can open the Space can read it, and its owner sees who gains access before moving it in. Every other listing is a shortcut that gives nobody access, and adding one warns when the Space reaches more people than the artifact.
- A Space can show an authored homepage or an automatic overview, breadcrumbs that follow the reader's route, and a map showing the reader's role on each item. For people who are signed in, the map also lists the titles of documents placed directly in the Space that they cannot open, never their content. Visitors without sign-in see only what they can open. An admin can turn the map off.

### Covers and link previews

- A cover comes from an Editor's upload, the preview image the document names, a background screenshot, or a generated card. Screenshots are never taken of per-reader data, password-protected artifacts or data from connected tools.
- Only a public link without a password shows a rich preview in Slack, Teams or LinkedIn; other links show a plain "Open in Agnes" card without title, summary or owner.

### Watches, webhooks and artifact updates

- **Watch** any artifact you can read to get new versions and comments in a channel you choose (your own agent or a URL); whoever manages the artifact can also watch reads and expiry. A channel's name, timing and receiver URL can be changed later. The owner never sees who watches.
- **Webhooks** for owners and Editors on new versions, comments, reads, expiry and (with certified queries, in preview) re-certification of a used certified query; deliveries are signed and go only to HTTPS addresses on the public internet.
- **Artifact updates** (in preview): Agnes follows artifacts you took part in, messages you only about changes that matter, and sends a daily digest. It reads only what you can read and never changes an artifact.

### Finding and connecting artifacts

- Search covers the current text, summary, keywords, decisions, owner and personal labels, with highlighted excerpts; people only find artifacts they can open. Views, filters, saved views and personal labels organize the list.
- A **knowledge map** per artifact shows related links, references detected on publish, and artifacts that link here, with its decisions.
- In preview, readers can save artifacts to Favorites and to private lists with a reading order and notes, from one Save button. They can save directly from an artifact or select several from search results and recently opened artifacts. Saving preserves source permissions.
- In preview: meaning-based search including pages, **Nearby artifacts** with matching sections, **Content review** for bulk clean-up, and a private **Recent** list of what you opened.

### Asking Agnes

- Each reader has one conversation per artifact with the document docked beside it (**Ask Agnes**, enabled per artifact by an Editor); answers cite the artifact and version used. **Copy for an AI assistant** hands the link to a reader's own assistant.

### Scheduled publishing

- An admin creates a service account and a time-limited token, shown once and renewable only from an admin's signed-in session. A job then publishes a new version of the same artifact on every run, so the link never changes and nothing depends on one person's account.

### Agent content grants

- The owner lets a named agent edit content without any authority over sharing or settings; grants can be revoked.

### Assets, export and import

- Store images, video, audio and files per artifact, deduplicated by content.
- Export a whole artifact as a ZIP readable in any Markdown editor or Obsidian, with versions, pages, comments, form answers and decisions, and import it on another Agnes instance. An admin can turn this export off for the instance. Sharing, passwords, webhooks and live-data settings are not carried; imported authors appear as "Originally ..." and are not linked to local accounts.

### Ownership, trash and restore

- **Ownership offers**: the owner offers an artifact to one active colleague; it moves only when they accept, and the previous owner stays an Editor. Before accepting, the recipient sees only the title, sender and note.
- **Trash**: Editors can trash; only the owner sees, restores or permanently deletes. A trashed artifact's links answer "does not exist"; restoring brings them back as Draft.

### Offline copies on iPhone (in preview)

- Save an artifact with its pages and comments on the iPhone and read it offline. A comment written offline is posted after the person pressed Send, under the usual permissions, once the app is online.

### Content systems and design systems

- Each artifact can follow a **document type** (structure), a **writing style** (sentence rules) and a **design system** (look), and drafts can be checked against them. They are described on the [Marketplace and skills](marketplace-and-skills.md) page.

### Admin overview

- An overview (attention, usage, exposure, live data, reading, services) and an inventory of every artifact (title, owner and owner state, sharing, status, kind, live data, activity) that never returns content, comments or link secrets.
- Turn off any artifact's public link with a recorded reason.
- **Handover**: move a deactivated person's artifacts to an active person in bulk, with a preview of what changes and a per-artifact result.
- Approve or revoke the security check of an artifact's scripts; manage approved live-data authors.

## Governance and security

- **Roles**: only the owner shares, makes a link public, sets a password, rotates the link, restores or permanently deletes.
- **Admin content boundary**: the admin role does not open, share or take over another active person's artifact; an admin requests access like anyone else. Admins still see the inventory, turn off public links, hand over a deactivated person's artifacts, permanently delete what that person left in the trash, and approve live data. A super admin keeps access to every artifact while super admin mode is on.
- **Who may create**: creating an artifact and publishing a new version need the Create artifacts ability, which every instance gives to Everyone; an admin can take it off Everyone and give it to chosen groups. Without it a person still opens, comments on, answers forms in, shares and deletes their own artifacts; New and Edit show as disabled with the reason, and any other attempt to publish, such as from a draft saved earlier, is refused with the same reason. The web, the CLI and API, MCP, the Claude connector and web chat give the same refusal, an agent acting for the person is judged by that person, and automations under a service account keep publishing.
- **Isolated rendering**: author HTML is served from a separate reader host, sandboxed so it cannot reach any network but its own reader host, not indexed by search engines and not cached.
- **Instance-wide controls**: admins can turn public links off (public artifacts then open only for the people they are shared with and return unchanged when re-enabled); guests have an emergency off that ends every guest session at once.
- **Live data**: per-reader data always runs with the reader's own access; shared data runs under an account limited to groups it may serve; an author losing approval holds their versions' per-reader data at once.
- **Agents**: Agnes asks for approval before commenting, replying or publishing on a person's behalf in chat; agents publish as their human owner and never with more access than that person.
- **Audit and analytics**: signed-in opens are audited; readership analytics are opt-in per artifact and disclosed to readers in the document menu.
- **No lost work**: publishes, page edits, sharing saves and section replacements refuse instead of overwriting newer changes.
- **Limits**: version caps, daily publish limits, webhook counts, invitation, offer and link-opening rate limits and per-query row limits, adjustable by admins.

## Available on

| Surface | What is available |
|---|---|
| Web | Full experience: list and views, artifact page and settings, sharing, reader and review pages, comments, decisions, live data, watches, webhooks, admin overview, inventory and handover. |
| CLI | `agnes artifact` (create, update, read, share, comments, decisions, versions, data, watches, transfers, guests, export, import) and `agnes admin artifacts`. |
| MCP | `artifact_*` tools for the same operations (for example `artifact_create`, `artifact_share`, `artifact_comment`, `artifact_render`) and `admin_artifacts_*` for admins. |
| REST API | All of the above, including service-account publishing. |
| Web chat | Publish and share from a chat, Ask Agnes per artifact, incorporate comments, sources cite artifacts and versions. |
| Slack, Telegram, Google Chat | Share and access-request notifications and Artifact updates where these channels are set up. |
| macOS app | The web Artifacts pages and reader, shown inside the app; artifact links in a chat open there. |
| iPhone app | Artifact links open in the app; offline copies (in preview). |

## Deployment notes

- Artifacts is off until an admin enables it per instance.
- It needs the Postgres app-state backend, an object store for documents (S3-compatible bucket, Google Cloud Storage, or local disk on a single host) and a separate host name with TLS for the reader host. A store failure stays inside Artifacts.
- The same code runs on the managed cloud and on a customer's own infrastructure.
- Public links, guests, live cursors, open counts, the Space map, Draft/Final, live-data limits and refresh floors are instance settings changed at runtime without a restart.
- In preview (off until an admin turns them on): the page tree, the browser editor, Edit with Agnes, Sheets, guests, verified numbers, Artifact updates, comment reply emails, meaning-based search, Nearby artifacts, Content review, Recent, offline copies on iPhone, embeds, per-person data approvals, prepared numbers, and fallback to the last approved version.
