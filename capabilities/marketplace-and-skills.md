# Skills Marketplace, Library and Plugins

## Summary

Agnes gives an organization one governed place for the procedures, roles and tools its AI agents should follow. A **skill** is a written procedure an agent loads when a task calls for it; a **plugin** installs several skills, agent templates, commands, helper scripts or tool connections in one step; an **agent template** is a ready-made role with no data access of its own. Items come from curated git repositories an admin registers, from a Store where colleagues publish their own work after automated security review, and from plugins built into Agnes. Each person sees only what their groups were granted, adds items to their own stack, and that stack follows them into web chat, Claude Code, Codex and other connected AI tools, and their own agents. The same catalog also carries content systems (how a kind of document is composed and written) and design systems (how a published document looks).

## Who uses it

- **End users and analysts**: browse, add and remove skills and plugins; use them in chat with `/`; rate items.
- **Authors** (any signed-in person): build a skill in the Builder or upload a skill or plugin package, choose who can use it, update it in place.
- **Agent owners**: choose which skills and plugins each agent may use.
- **Curators / platform teams**: maintain a plugin repository in git that every instance syncs.
- **Admins**: register curated marketplaces, grant plugins to groups as required or available, disable or retire plugins, work the Store review queue, tune skill review, back up and restore Store items.
- **External AI clients** (Claude Code, Codex, other MCP clients): receive the person's filtered stack.

## What you can do

### Find what you may use

- One Library lists governed data, documents, memory, skills, plugins, agent templates and connections; the web page, the REST API, `agnes library` and the `library_*` MCP tools read the same model, so name, owner, sharing and access state never differ between surfaces.
- Skills, plugins and connections can also be browsed on a dedicated Plugins (Marketplace) page with Skills, Plugins and Connections tabs (a separate Plugins destination in the navigation is in preview).
- Search by name or topic; filter by kind, by whether agents use it (not added, added, always on), by trust level, and by source marketplace.
- Each item carries a provenance mark: **Organization** (published by the organization), **Verified** (checked by the organization), **You**, or the colleague who shared it (**Community**). Organization and Verified items are listed first.
- An item's page shows what it does, its use cases, example questions and its contents; a plugin lists the skills it includes.
- `marketplace_search` / `agnes marketplace search` search curated and community items from any agent or terminal.

### A person's stack

- **Add** puts a skill or plugin into the person's stack; removing works the same way.
- Admins can mark a plugin **required** for a group; it is always on and cannot be removed.
- Adding a plugin that no group of the person holds is refused; a plugin whose grant was later withdrawn is listed as "subscribed, not delivered" with the reason.
- A plugin granted to Everyone can be made automatic for every account's agents, regardless of tier (in preview).

### Where skills and plugins apply

- **Web chat**: the agent uses a skill when a question calls for it, or the person picks one from the `/` menu. A plugin arrives whole, including helper scripts. Depending on the chat engine, plugin commands, sub-agents, MCP servers and lifecycle hooks also load; an MCP tool call from a plugin asks for approval, and a hook can block a tool call or add context but can never approve one.
- **Claude Code**: the stack is delivered as one personal plugin marketplace, kept up to date when a session starts, and refreshable mid-session.
- **Codex and other folders**: the stack is enabled with `agnes global enable`.
- **Agents**: an agent uses only the skills and plugins its owner enables under its Capabilities, within the owner's access.
- **MCP clients**: skills are listed and readable through MCP tools; reading a marketplace skill's full instructions over MCP in parts is in preview.

### Curated marketplaces from git

- An admin registers any git repository that follows the Claude Code marketplace format, on any git host (GitHub, Bitbucket, GitLab and others), private repositories included.
- Repositories sync nightly and on demand; a marketplace can be pinned to a tag or commit so upstream changes never reach users unreviewed.
- A repository can keep a separate manifest for Agnes in a subfolder (in preview).
- Curators can add covers, demo videos, documentation links, categories and deprecation notes in an Agnes-specific metadata file that plain Claude Code ignores; a CLI command scaffolds it and can check it in CI. A plugin the curator marks deprecated is retired automatically on every instance using the repository.
- Admins record the access token's expiry and get warnings before it lapses; a sync rejected for its credential says so plainly. Documentation recommends a read-only, single-repository credential owned by a shared account.
- An admin can disable a plugin instance-wide (it disappears from every surface for everyone, admins included) and optionally revoke all its group grants; re-enabling restores the grants intact.
- Built-in plugins ship with Agnes (an analyst toolkit, an operator toolkit, an artifact publisher, a data app builder, and an agent wallet plugin where that capability is on). A built-in plugin whose capability is switched off is hidden until the capability is turned on, with its grants untouched.

### Building and contributing a skill

- The **Builder** drafts a skill from a conversation or an attached file; everything it drafts stays editable. It can also build plugins.
- An advisory check reviews the draft for craft; **Preview** runs a real conversation with the draft loaded, including question and approval cards.
- Choose who can use it: **Only me**, **These groups**, or **Everyone in the organization**.
- A packaged skill with supporting files, or a plugin, is uploaded as a ZIP; `agnes store publish-md` publishes from a single Markdown file and `agnes store status --wait` follows the review.
- Published items are updated in place and versioned: users keep receiving the last approved version until the new one passes review; approved prior versions can be restored (and are re-checked against today's rules). The item's type cannot change.
- An upload still waiting for review can be withdrawn by its author.
- Worked examples of passing and failing submissions are published inside the instance.
- An admin page for pasting a single skill file into a contributed marketplace and granting it to a group is available where an admin enables it per instance.
- Admins can back up Store items to an archive and restore them on another instance.

### Moderation, trust and security review of uploads

- Every upload first passes instant, deterministic checks: a valid package within size limits, required files, enough content, and a static scan for code execution, hard-coded secrets, destructive file operations, path traversal and suspicious networking. A failure is refused with each reason, file and line, and nothing is stored.
- A model-based security review then reads the package and returns a risk verdict with findings and fix hints.
- A package too large to review in full is never auto-approved; it goes to an admin. Resubmitting the same files gives the same answer.
- A weak component description is reported as a content-quality issue with a suggested rewrite.
- Review depends on audience: **Only me** needs no further review while private; **These groups** can use the item immediately while the review runs and lose access if it is rejected; **Everyone** stays hidden until the review passes, or until an admin approves it when no AI provider is configured.
- Admins work a submissions queue: retry a held review or override a block, with the override recorded in the audit log. A consolidated Moderation and Trust page is available where an admin enables it per instance.
- An organization-verification step (Verify, Request changes, Request verification, and the Verified mark) is available where an admin enables it per instance; otherwise publisher attribution carries accountability.
- Rejected package bytes are purged after a retention period while the submission record and its checksum are kept.
- Skill quality findings (length, craft, how the skill is triggered, likely duplicates) are advisory, never block publishing, and are listed for admins to dismiss or re-check.

### Ratings

- Any person can give an item a thumbs up or thumbs down, change or clear it, with one vote per person per item, from the item page or with `store_rate`.

### Connections to other systems

- The Plugins page also lists connections (MCP sources) with their tools, marking tools that change data. A tool that writes stays unavailable until an admin allows writes for one of the person's groups.
- Agents a person creates get only the connection tools granted to that person's groups, in every surface. A view showing admins which tools their agents would get is in preview.
- Connections run on a shared workspace sign-in or on each person's own sign-in, with sign-in and reconnect prompts.

### Content systems and design systems

A published document has three independent choices: a **document type** (how it is composed), a **writing style** (how its sentences are written) and a **design system** (how it looks). Document types and writing styles are the two kinds of **content system**. Together they let an organization make reports, proposals and briefs consistent no matter which person or agent writes them. Design systems apply to [Artifacts](artifacts.md).

**Content systems**

- A **document type** sets the sections, their order, the question each answers, how long each may be and a checklist. A **writing style** sets sentence and paragraph limits, rules, words to avoid with replacements, and the languages it covers.
- Several ship with Agnes: document types such as a design proposal, data report, decision report, findings report, strategy brief, living register, runbook, company strategy, product feature and end-to-end test plan; writing styles such as plain language, simple technical English, concise executive and a style for documents that will be listened to rather than read.
- Ask for one by name in a chat ("write this as a findings report, in plain language"), pick it when creating an artifact, or pass it on the CLI. The artifact records which ones it follows, and a new version keeps them unless changed.
- **Check a draft** before publishing: against a document type, missing, empty, out-of-order or over-long sections and banned phrases; against a writing style, over-long sentences and paragraphs and avoided words, each with the line and a suggested replacement. Agents run the same check.
- Each content system has a guide with when to use it, what it is a good and a poor fit for, its outline or limits, a worked example and a ready prompt for an agent. Admins can import worked examples as artifacts.
- Colleagues publish their own document types and writing styles to the Store, privately or for everyone after review, and they then appear in the Library. A content system is published or changed only by a person, never by an agent inside a chat.
- A document type or writing style only shapes the writing; it cannot make Agnes share, publish or do anything else.

**Design systems**

- A **design system** gives artifacts the organization's colours, fonts, components and style guide, with an optional dark look.
- People browse design systems with colour and type previews, start a new artifact from one, and create, fork and version them; building one with an agent is the suggested path, and an empty one can be started by hand.
- An artifact pins the design system version it uses, so its look does not change when the design system is updated; switching to a newer version is an explicit choice.
- Fonts are served by Agnes itself, never from a third-party font provider; a design system that points at an external font stylesheet is refused.
- Agents list, read, create and version design systems with the same rules as people.

## Governance and security

- **Grant-based visibility.** A person sees and receives only plugins granted to one of their groups; admins are not given everything in their own feed and curate their view by granting to their own groups.
- **Required versus available tiers** per group grant; required items cannot be removed by the person.
- **Instance-wide disable** overrides every grant; retirement can revoke grants in one action.
- **Fail-closed review**: everything published to the whole organization passes deterministic checks plus a model security review; no review provider means admin approval. The review can be turned off by an admin, in which case deterministic checks still run.
- **Versioned updates**: a new version never replaces the approved one until it passes review; only approved versions can be restored.
- **Least privilege for agents**: agents use only enabled skills and plugins and only the connection tools granted to their owner's groups; write tools need an explicit write grant; plugin tool calls in chat ask for approval.
- **Audit**: admin overrides, disables, grant changes and served plugin sets are recorded.
- **Secrets**: git credentials for private repositories are stored in the server vault, never in the URL or the registry, and redacted from error messages.

## Available on

| Surface | What is available |
|---|---|
| Web | Library, Plugins / Marketplace page, item pages, Builder, upload, ratings, admin marketplace registry, submissions queue, skill quality findings, design system and content system browsing (the Systems tab of Artifacts) |
| CLI | `agnes library`, `agnes marketplace`, `agnes my-stack`, `agnes store` (publish, upload, status, update), `agnes content-system`, `agnes design-system`, `agnes global enable`; admin marketplace, store backup and restore |
| MCP | `library_*`, `marketplace_*`, `stack_*`, `store_*` (publish, status, rate, read and edit Markdown), `skills`, `chat_skills`, `content_system_*`, `design_system_*`, admin skill contribution |
| REST API | Library, Store entities and review status, marketplace registry, personal marketplace feed |
| Claude Code | One personal, filtered plugin marketplace, refreshed at session start |
| Codex and other agents | The stack enabled per folder with `agnes global enable` |
| Web chat | Skills and plugins from the stack, `/` menu |

## Deployment notes

- Skills, plugins, the Library and the Store are available on every instance; curated marketplaces need an admin to register a repository and grant its plugins.
- The model-based security review needs an AI provider configured; without one, items for everyone wait for admin approval.
- Optional per-instance features an admin enables: organization verification of Store items, the Moderation and Trust page, and the paste-a-skill contribution page.
- Design systems, and choosing content systems for artifacts, are available where Artifacts are enabled; content systems can also be read and checked from the CLI and MCP.
- In preview: a separate Plugins destination in navigation, automatic delivery of Everyone-granted plugins to all agents, reading marketplace manifests from a repository subfolder, and reading full skill instructions over MCP.
- Some newer marketplace settings (such as token expiry and manifest subfolders) require the Postgres app-state backend.
- Same code on the managed cloud and on customer infrastructure; curated marketplaces work with any git host the instance can reach.
