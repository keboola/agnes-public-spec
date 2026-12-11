# Getting started with Agnes

What Agnes is, what to do in your first ten minutes, and where everything lives.

## What Agnes is

Agnes is an AI analyst that works over your organization's own data,
documents and knowledge. You ask a question in plain language; Agnes
looks up the tables, metric definitions and documents you have access to,
runs the queries, and answers with the figures, tables or charts you asked
for. It also tells you where each answer came from.

A few things make it different from a general-purpose chatbot:

- **Governed data.** Agnes reads the data your organization has
  connected and shared with you, not the open internet. What you can see is
  decided per person by your admins, so two colleagues may get different
  answers to the same question if they have access to different data.
- **Shared definitions.** Your organization can record the official
  definition of a metric ("active customer", "monthly revenue") once, and
  Agnes uses that definition instead of inventing its own.
- **Knowledge, not just tables.** Documents, shared files and your
  organization's collected knowledge are available too, alongside skills
  and tools your team has added.
- **Everywhere you work.** Besides Agnes in the browser, you can use the same
  knowledge from AI tools such as Claude Code, Cursor or VS Code.

## Where did chat go?

If you used Agnes before, the separate chat page and **New chat** are
gone. Nothing was lost:

- **Your conversations are in Agents.** You talk with Agnes, your default
  agent, on the Agents page. Your main conversation is there,
  and every chat you had before is one of its
  [topics](agent-topics.md), marked done, with its whole history.
  Done topics are hidden by default: on Agents, open **Display** and under
  **Show** tick **Done topics**. A new conversation is a new topic.
- **Agnes is beside every page.** A round Agnes button, or a bar
  if you chose that placement, is on Workflows, Artifacts, Apps, the Library,
  People, the Inbox and the admin pages; on the Dashboard the ask box opens
  it. Ask about what you are looking at without leaving the page. ⌘J (Ctrl+J on Windows and Linux) opens and closes it. See
  [Ask Agnes beside the page](agnes-beside-the-page.md).
- **Agnes opens pages for you.** Ask it to show or open something, such as
  "show me the workflow Morning brief", and the page opens while the
  conversation stays with you.

The first time you come back after the change, a short guide points at each of
these. To see it again, choose **Replay what changed** from the
**Help** menu.

## Your first ten minutes

### 1. Sign in

Open your organization's Agnes address and sign in with the method
your organization set up — for example your work Google, Microsoft or Okta
account, or a link sent to your email. The sign-in page shows the main ways
in first and the others under **or**; when your organization signs people in
only with email and password, or only with an email link, it opens that page
straight away. If you are not sure which to use,
ask whoever invited you, or the administrator the page names under **Need
access?**. An emailed link opens a page that shows your address; choose
**Sign In** there to finish.

Depending on how your instance is configured, your first sign-in lands you
either in your conversation with Agnes in Agents or on Home, which walks you through the setup. You
can always go straight to your conversation with Agnes.

### 2. Follow the Getting started checklist

While you have steps left, the navigation shows a **Getting started** row
with the number of steps to go. Open it to see them. Each
step links to the place where you do it, and it ticks itself off when you
actually do the thing — you do not need to tick boxes by hand:

| Step | What it means |
|---|---|
| Ask your first question | Ask it in your home conversation. |
| Add knowledge to your agents | Add something from the Library so Agnes can use it. |
| Take Agnes to your tools | Connect an AI tool you already use — see Use Agnes in your AI tool. |

The row disappears once every step is done, so many people never see it after
their first days. **Hide getting started** inside the checklist puts it away
for this browser without marking anything done. To see it again either way,
choose **Restart getting started** from the **Help** menu. Your admin can turn
the checklist off for the whole instance, in which case you will not see it
at all.

If you are an admin and your instance is not fully set up yet, the row reads
**Finish setup** instead, with the number of setup steps left. Open it to see
the steps — connect a source, choose tables, invite people and so on — each
leading to the admin page where you do it; the panel's **Open setup on
Admin** link takes you to the full setup checklist. Getting started takes its place
once setup is complete. **Hide setup steps** in the panel puts the row away
for this browser without changing anything about the instance; **Show setup
steps** in the **Help** menu brings it back.

### 3. Ask a first question

Open your home conversation with Agnes. Under the message box you will usually see a few
suggested starter questions based on what you have access to — click one to
try it, or type your own. Good first questions are ones you already know the
answer to, so you can check Agnes against it:

- "What data do I have access to?"
- "How many new customers did we sign last month?"
- "What is our official definition of churn?"

Press **Enter** to send and **Shift+Enter** for a new line. When the answer
arrives, look under it for the **Sources** row: it lists the tables, metric
definitions and documents the answer used. See
[Asking good questions](asking-good-questions.md) for how to get
the most out of this.

## The main places

Navigation looks a little different from one instance to another, but the
destinations are the same. Every page below can also be opened directly by
its address.

| Place | What it is for |
|---|---|
| Home | Ask a question, pick up recent work and see what needs you today. Available when your instance has Home turned on. |
| Your home conversation | Your conversation with Agnes, pinned first among your conversations. When Home is on, **Ask or search** in the navigation asks Agnes there. |
| Inbox | Everything waiting for you: requests for your approval, finished agent runs and other notifications. |
| Agents | Every conversation: Agnes first, then the agents you built, each with its main conversation and topics. Build named, focused assistants over the data and knowledge you have. |
| Artifacts | Pages, dashboards and documents published from Agnes at a stable link you can share. Only shown when your instance has artifacts turned on. |
| Library | Everything you can use or already use — data packages, documents and files, knowledge, skills and plugins, and what others have shared with you — and the place to add more. **Definitions**, your organization's official metric definitions and glossary, opens from here. |

**How Agnes works** (this page) and What's new are in the
**Help** menu.

You can shrink the navigation to a column of icons with the **Collapse
navigation** button, or `Ctrl+\` (`Cmd+\` on a Mac), and bring it back the same
way. Collapsed, it stays narrow, and pointing at an icon shows its name and its
keyboard shortcut. On a phone or tablet the navigation is a bar with
Search and a menu button; the menu opens over the page and
holds everything else, Help and your account included. When your instance has
Home turned on, Search is the **Ask or search** button there.

Your conversations are listed in the navigation too, grouped by agent, with
Agnes pinned at the top. Under each agent you find its main conversation,
your topics with it and, in a group **From Slack, Teams and API**, the
conversations you had with it in those places, each labelled with where it came
from. Conversations from Slack, Teams or the API that were not with a particular
agent show under Agnes. Every conversation belongs
to an agent, and a new one starts as a topic of that agent with **New topic**
in the **⋯** menu of its row on Agents or of its conversation. See [Topics with an agent](agent-topics.md).

When your instance has Home turned on, `Ctrl+Shift+O` (`Shift+Cmd+O` on a Mac)
opens **Ask or search** on any page, even while you are typing. **Keyboard
shortcuts** in the Help menu lists every shortcut.

When two side panels are open over the page, **Escape** closes the top panel
even while its button tooltip is visible.

### Search

Choose **Search** in the navigation, or press **Ctrl+K** (**Cmd+K** on a
Mac) anywhere, to find a page, a conversation, an artifact, an agent,
something in your Library, or a table, metric or document. Use the arrow keys
to pick a result and **Enter** to open it. The top row always offers to ask
Agnes what you typed, in your home conversation; **Enter** picks it when what you type
reads like a question and nothing matches it by name. On a page where Agnes
is beside the page, the question goes to that window instead and you stay on the page. Before you
type anything, it suggests a few questions to ask Agnes about the page you
are on, such as how agents work when you are on Agents. Choosing one opens your
home conversation with the question filled in, ready to send.

When your instance has Home turned on, **Ask or search** replaces
**Search**, and opens the same box
with **Ctrl+K** or **Ctrl+Shift+O** (**Cmd+K** or **Shift+Cmd+O** on a Mac). It
looks like the chat composer: type a question and press **Enter**, or choose
the send button, and Agnes sends it to your home conversation straight away.
**Shift+Enter** adds a new line. The **+** button attaches data, a file, an
artifact, a skill or an earlier upload, the same as on Home. Choosing a
suggested question sends it right away too. Admin pages keep the plain search.

When your instance has quick search turned on, **Ctrl+K** (**Cmd+K** on a
Mac) and **Search** in the navigation open quick search instead, on every page,
admin pages too. Before you type, it offers a few questions to ask Agnes
about the page you are on, your five most recent conversations and **Go to**,
the main pages you can open. As you type, it finds pages (including the
Library's sections), the agents you can use by name or role and your
conversations with them by the agent (and by their last message where the
agents list shows it). From two characters it also finds **Artifacts**,
**Library** items, and tables, metrics, terms and documents under **Data and
knowledge**, and
words from your earlier conversations: your conversations and topics with your
agents and your Slack, Teams and API conversations, under **Messages**. The
last row is **Ask Agnes: …** with what you typed. Use the arrow keys to
move through all of them and **Enter** to open one, or on the last row to ask
your question in your home conversation. The dialog is called **Ask or
search** when you can chat. Each group shows only what you may open, and when
one group can't be searched it says so under its name, with **Try again**,
while the others still show. Messages are not searched when you chose
**Don't remember** in your memory settings or personal memory is off on your
instance; quick search then says so under **Messages**.

Where the new Brain menu is on, quick search also finds what the Brain holds
under **Brain**: matching topics first, then decisions, metrics, terms and
memory, up to three of each, each row named by its kind, and Brain pages. It
searches only what you may read, the same as the search on Brain › Overview,
and a result opens its Brain page. **Data and knowledge** then keeps to tables
and documents.

Admins also find every admin page here, so you can jump straight to, say,
**Tokens** without opening the admin menu first.

### Admin

If you are an admin, the **Admin** row in the navigation, or **Admin** at the
top of your account menu, switches the
navigation to the admin pages: an overview of what needs your attention, then
people, data, access and the rest of the instance settings. **API docs**
opens the API guide and reference in a new tab. **Exit admin** at the top
returns you to the page you came from. On a computer the admin navigation
always stays at full width so every section and page keeps its name; if you
collapsed the navigation, it is collapsed again when you exit admin. A number
beside an admin page, such as **Submissions** or
**Issue reports**, counts the items
waiting for an admin's decision there, and a closed section shows the total of
its pages.

### The Help menu

The **Help** button (**?**) beside your account opens a menu with everything for getting
unstuck. Press `?` anywhere to open it (except while you
are typing):

- **Report a problem** and My reports, if your instance has issue
  reporting turned on — see
  [Reporting a problem](reporting-a-problem.md).
- **How Agnes works** — this getting-started guide.
- Documentation — the rest of the user guide. Type in the
  search box at the top of that page to find a page; results appear as you
  type. When your instance has Agnes features turned on,
  Help shows **Agnes features** in its place, and the user guide is
  linked at the foot of the Agnes features overview.
- **Take Agnes to your tools** — the steps for connecting an AI tool
  you already use, on Use Agnes in your AI tool.
- **What's new** — what changed in the version your instance runs — and
  **News** if your instance has news turned on. When your instance has
  Agnes features turned on, **Agnes features** and **What's new**
  explain in plain language what Agnes can do and what is new.
- **Keyboard shortcuts** — the shortcuts for Search, collapsing
  the navigation and opening Help.
- **Restart getting started** — or, for an admin whose instance is not set up
  yet, **Show setup steps**.

### The account menu

Your account menu (your name or picture) holds your personal pages:

- Settings — one place for everything personal: your
  profile (details and your display name, the name other people see next to
  your work, also editable from the terminal with `agnes auth set-name "Your
  Name"`; use plain text with at least one visible character and at most 120
  characters. Your email address stays the same, and signing in again does not
  undo the change), notifications, connections (see
  [Connecting your accounts](connect-your-accounts.md)), what
  Agnes remembers,
  the groups you belong to and your effective access, and the access tokens
  for connecting other tools.
- Your activity — your recent sessions, usage and data
  access. A model Agnes has no price for (for example a Codex model) shows
  its cost as "unknown (no price table)", and a total that includes one reads
  "$X + unknown" — never as $0. A model with a higher rate for very long
  prompts is charged that rate only for the single requests that went over
  the limit, never for a whole day or session added up.
- **Sign out**.

Your password is changed from **Change password** on Settings › Profile,
shown only for an account that signs in with a password. A password needs
at least 8 characters, not counting spaces at its start or end. Your artifact
watches are on Settings › Notifications (**Manage watches**).
My reports, your issue reports and the ones shared with you, is
in the Help menu.

The menu also has a **Theme** switch: light, dark, or the system setting.
Until you pick one, Agnes follows your operating system, so a computer
set to dark mode gets the dark theme. The exception is an instance your
admin has set to dark: it starts dark whatever your operating system says.
Your choice is remembered in this browser.

## Tips for your first week

- **Start with a question you can check.** Trust grows fastest when you have
  seen Agnes get something right that you already knew.
- **Look at the sources.** Every answer with a number should say which table
  or definition it came from. If it does not, ask.
- **Can't find something?** Access is per person. If a table or document you
  expect is missing, it may not have been shared with you yet — check the
  Library first, then ask your admin.
- **Come back to old work.** Every conversation is saved under its agent in the
  navigation. Keep one topic per matter you return to.
- **Save what matters.** Files Agnes produces for you can be
  downloaded or saved to your Library so they outlive the conversation.

## Where to go next

- [Asking good questions](asking-good-questions.md) — how to
  phrase questions and check the answers.
- [Conversations, files and sharing](chats.md) — managing conversations,
  attaching files, and getting results out.
- [Finding and adding data](finding-data.md) — using the Library.
- [Metrics, definitions and the glossary](metrics-and-definitions.md)
  — how official definitions keep answers consistent.
- [Knowledge and memory](corporate-memory.md) — the knowledge
  Agnes draws on beyond tables.
- [Connecting your AI tools](connect-your-tools.md) and
  [The Agnes CLI and Claude Code](cli-and-claude-code.md) —
  using Agnes outside the browser.
- [Agents](agents.md) and
  [Skills and plugins](skills-and-plugins.md) — building on top
  of Agnes.
- [Privacy and your data](privacy-and-your-data.md) and
  [Troubleshooting and getting help](troubleshooting.md).
