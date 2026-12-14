# Ask Agnes beside the page

Ask about what you are looking at from any page, without leaving it, in one topic per kind of page.

## Where it is

It replaces the separate chat page: your conversations with Agnes are in Agents, and this window is the same Agnes on every other page. See [Where did chat go?](getting-started.md#where-did-chat-go).

It is on Workflows, Artifacts, Apps, the Library (tables, metrics, documents, collections), People, the Inbox and the admin pages. It is not on the Agents page, where the conversation is the page.

Closed, Agnes is always the message box at the bottom of the page, centred under what you are reading (on a page with a list beside an open record, under the record), the same box you type into when the window is open and in the same place. Click it and type; Enter sends your message and opens the window with the answer. What you typed stays in the box when the window opens or closes. The small Agnes button at the right end of the box opens the window without typing, and on a record with an **Agnes** button in its header, that button shows whether the window is open and closes it on a second click.

Where the window opens is one choice for every page, made in its **⋯** menu:

| ⋯ item | Open |
| --- | --- |
| **Move to right side** (the default) | a panel on the right; the page narrows so nothing is covered, and the message box moves into the panel |
| **Move to bottom** | a panel under the page, on the same background as the menu like the right side, which the page makes room for (the page always keeps a usable height); the message box stays where it was and the conversation grows above it; drag its top edge to make it taller or shorter |
| **Float** | a window you move and resize freely |

The right side needs the page to keep enough room beside it; on a smaller window it opens floating instead.

## The window

The header says Agnes, with the topic under it. On the right are:

- **+** starts a new topic.
- **⋯** holds the three placements (the current one checked), **Open in Agents**, which opens the same topic full size on the Agents page, and **Reset position and size** while the floating window has been moved or resized.
- **Minimize** (–) folds the window back into the message box at the bottom; nothing is lost, and Esc does the same.

On the right side the page keeps its own scrollbar at its right edge, left of the panel. It stays out of sight until you scroll the page or point at that edge, and fades again a moment later. The floating window opens at its default size over the message box. Drag the header to move it and its corner to resize it; the size stays until you change it, and **Reset position and size** in **⋯** (or a double-click on the header) puts it back. An open window, floating or docked, opens again when you reload. On a phone-sized screen (under 768px wide) Agnes is always the round button when closed and opens as a sheet along the bottom, about two thirds of the screen tall; drag its top edge (or use the arrow keys on it) to make it taller or shorter, between about a third and most of the screen, and it stays that height. There **⋯** holds only **Open in Agents**, and the choice you made on a larger screen stays as it was.

While Agnes answers with the window closed, the Agnes button at the right end of the message box gets a pulsing dot and the word **Answering** (its tooltip says "Agnes is answering · Open"), so the box keeps its height and the page does not move; on a narrower window only the dot shows, and on a phone and on the Dashboard the dot is on the round button. It stays after you reload the page; once the answer is in, the dot stays and the button says **Replied** until you open the window.

An answer follows you. If you move to another kind of page while Agnes is answering, the window there says so on a line under its header ("Agnes is answering in Artifacts", then "Agnes replied in Artifacts"), and **Open** switches the window to that topic. The button beside the closed message box (or the round button) on every page says **Answering** while that answer is coming and **Replied** once it is in and unread, wherever you asked, with where in its tooltip ("Agnes is answering in Artifacts · Open"), and opens on that topic; there the box says "Reply in this Artifacts topic…". A long message stays at six lines in the box and scrolls inside it. You can send your next message while Agnes is answering: with text in the box, Enter or Send sends it and it waits under the answer as **Queued · answered next**; with the box empty, the button stops the answer.

⌘J (Ctrl+J on Windows and Linux) opens and closes it from anywhere on the page. Esc closes it wherever you are on the page, unless a menu or dialog is open; with a half-typed message the first Esc only leaves the box.

## The message box

The box you write in is the same one as on the Agents page, and it gains whatever that one gains. While Agnes answers, Send queues your next message, and **Stop** works as on the Agents page: it stops the answer and puts a queued message that had not started back into the box with its files and passage, with the cursor at its end and a short line saying so; see [the chat](chats.md). A topic is named by its first question once you send it; one whose first question was taken back by Stop reads "New topic" again. **+** adds files, a file from another conversation, an artifact, a spreadsheet to query, a skill, agent or plugin and a connection; see [Attaching files](chats.md#attaching-files). You can paste a screenshot or a file straight into the box (⌘V, Ctrl+V on Windows and Linux) or drop files anywhere on the window (onto the box itself while the window is closed); each shows as a chip above your text and goes with your next message. A message can be files alone. Attaching a file or picking a connection in a topic you have not written in yet creates the topic, so it has somewhere to go. A message you have not sent stays with its topic: switch to another topic and your text, files and artifacts wait there, back in the box when you return, and the topic stays in your list of topics while they wait. The same goes for a message you sent while its file was still uploading, if you switch topics before the upload ends: it is not sent to the topic you switched to, and a toast says it waits in the topic you wrote it in. The text is also there when you open the topic on the Agents page (**⋯** → **Open in Agents**); files you have not sent do not follow you there, and they leave the box when you move to another kind of page or the window turns to another agent. `@` points at a table, an artifact or an agent (and, for an admin, a person), `/` picks a skill, and under the text are the approval level and, where your organization offers a choice, the model. Where voice is available, the microphone is left of Send. Closed at the bottom of the page, the box is one line: **+**, your text, the microphone and Send; the approval level and the model show once the window is open. On an artifact you can edit, the Editor's closed box is the same line, microphone included.

## Which conversation it is

It is always your own Agnes, your default agent. Each kind of page has one [topic](agent-topics.md) that all its pages share: all artifacts talk in the topic "Artifacts", all workflows in "Workflows", and the same for Apps, Library, People, Inbox and Admin. The Dashboard talks in your main conversation. Once you have talked in a conversation, it stays in the window as you move to other pages: a question asked on Inbox is still there on Artifacts, and the page you are on only changes what your next message is about (the box says "Reply about this artifact…"). **+** starts a fresh conversation; it shows once the current one has messages. The Dashboard always opens in your main conversation.

Every message you send carries the page you sent it from: what kind of thing it is, which one, its title and the tab you have open. The window and the Agents page show it as a small line above your message that links to the page ("About Weekly CFO brief", "About your artifacts", "About Home"). So "this" means the thing in front of you, and you can move from one artifact to the next and keep talking.

- A topic is shown by its page and its subject: "Artifacts · Margin check in the CFO brief". On the Agents page its row shows the subject with "Artifacts · 03:28" under it, and the open conversation shows the subject with a small "Artifacts" label before it. **+** starts a new one, shown as "Artifacts · New topic" until your first question names it; nothing is created until you send a message or attach a file.
- An empty topic says what it is about ("Ask Agnes about this artifact.") and suggests a few questions for that kind of page.
- The topic under Agnes in the header opens **Recent conversations**: your main conversation first, then a conversation being answered, then this page's topics, then your other recent topics from every page and from the Agents page, newest first, each its subject with where it started and when under it ("Library · Today 10:14", "Artifacts · Yesterday 23:17", or "Answering…"); the one you are in is checked. Pick one to go back to it, or **All conversations in Agents** at the bottom to see them all. Each topic has **⋯**, the same as its row on the Agents page: **Rename…**, **Mark done** and **Delete topic…** (it asks first, since the topic and its messages are deleted for good). Your main conversation has none. When you mark done or delete the topic you are in, the window goes back to your main conversation. A new topic is started only with **+**. On the Agents page a topic's row shows the time short: "04:57" today, the weekday this week, the date before. A topic named only after its kind shows its first question; one nobody wrote in yet is "New topic". The topic you used last on a page is where the window opens there next time, wherever that topic started; if it is done or deleted, your main conversation opens instead.
- When you mark the topic you are in done, the window goes to your main conversation; **+** starts a new topic for the page.

Topics are private: a colleague who asks about the same shared artifact talks in their own topic. The usual [limit of open topics](agent-topics.md#marking-done-and-reopening) applies; a new topic makes room the same way as anywhere else.

Without the permission to use Agnes, the bar shows that it is not enabled for your account and who can grant it.

## Asks on the page open the window

Every other way to ask Agnes on a page asks here too, without leaving the page: a suggested or example question (on a table or a data package), **Ask Agnes** or **Help me** on a meeting or an issue on the Dashboard, a question about a number that moved, **Ask Agnes to track** a number, **Tell someone**, the asks on a Brain decision, definition, memory item or topic, **Ask now** in the Library, **Try it** on a connection, **New report** on Artifacts, and the question you type in **Ask or search** (Ctrl+K, Ctrl+Shift+O; Cmd+K, Shift+Cmd+O on a Mac). The window opens beside the page and sends the question, about the thing it came from. A prompt from the Artifacts examples opens in the window unsent, so you can fill in its blanks first. Where the window is not on the page (the Agents page, a page without a kind, such as Settings), the same ask opens your conversation with Agnes as before. In **Ask or search** a conversation you find opens where it is kept: on the Agents page under its agent, or on its own page when that agent was deleted; **Open in Agnes** opens the window with what you typed, ready to send.

## Agnes opens a page for you

Ask Agnes in the window to show, open or go to something ("show me the workflow Morning brief", "open the Library", "go to People") and it finds it and opens that page for you. The page changes behind the window, the window stays open in the same topic, and your next question is about the page now in front of you. Agnes opens a page only when you ask, and only pages of Agnes itself, never another site. While it works the window says "Opening …", and its answer names the page as a link. Ask the same in your conversation with Agnes on the Agents page and it opens the page, with this window beside it on the same conversation, so you just carry on there; another agent on the Agents page gives you the link to click instead. A link you click in the window's answer works the same way: the page opens and the window keeps its conversation. A link to the Agents page opens that same conversation there.

How readily Agnes opens a page depends on how you asked. Typed in the window, it opens a page only when you ask to see, open or find something; otherwise its answer ends with an **Open … →** button that opens the page the same way. Spoken (voice), it opens the page an answer is about by itself and says what it opened. From Slack, Teams, the CLI, MCP or the API it gives a link. Whatever you asked, while the page has unsaved changes (an edit in the workflow designer, for example) Agnes asks before it opens another page.

## Agnes points at things on the page

Ask about something on the page you are looking at ("show me step 3", "where is Alba Moreau", "which workflows failed?") and Agnes scrolls the page to it and outlines it for a few seconds, while the window stays open. It can point at several things at once. It points only at what the page offers it: the workflows in the Workflows list (with how their last run went), the steps of a workflow on its Design tab, the items listed in the Library, and the people and agents on People (the list, the team chart and the whole tree). Something in a folded section, a closed branch or another tab is not on the page yet; Agnes says so, and can open the page that shows it first.

## On a workflow and under an app

A workflow's own page also has the workflow designer, which can propose changes to the workflow and apply them. There is still one window: its header switches between **Agnes** (the sparkle) and **Designer** (the workflow mark), the window keeps its place, size and shape, and only its content changes, while the other assistant keeps its conversation. If the Agnes window is open when you arrive (for example because Agnes opened the workflow for you), it stays open on the same conversation; otherwise the designer opens as before. Your browser remembers which one you picked last on a workflow page. There is one window and one place for it (right, bottom or floating): moving it while one assistant is shown moves it for the other too, on every page. ⌘J (Ctrl+J) and Esc belong to the one shown. An app keeps its own Ask under the app, and there the bar steps aside so there is one conversation, not two.

An artifact's own page works the same way: the header switches between **Agnes** and **This artifact**, Agnes focused on the document in front of you. This artifact answers about the page and version you are reading, takes text you select in the document ("Ask Agnes" on a selection), and, if you can edit, proposes changes you publish when ready; if you can only read, it offers to leave a comment instead. The toolbar's Agnes button opens the window on This artifact. Your browser remembers which one you picked last on an artifact page.

## On the Dashboard

The Dashboard has no bar: its own "Ask Agnes anything" box is the way in. The round button shows there only while Agnes is answering or has an unread reply, also one started on another page, with its dot and the page it is on ("Agnes is answering in Library · Open"); Open takes you to it. Asking there opens the same window beside the page, in your main conversation, without leaving the Dashboard. Closing the window (or Esc) leaves nothing behind and puts you back in the box; the next question from the box opens the window again, and **Continue conversation** right under the box (or ⌘J, Ctrl+J) opens it as it was; it is there from the moment the page loads once you have a main conversation, so the cards under it do not move. While the window is open the box is dimmed and sends you to the window, and the window opens below the question cards so they stay whole.

## Agnes knows its other topics

Your main conversation and your topics with Agnes are aware of each other. A new topic starts with a short overview of the others: their titles, where each stands and when it was last active. Agnes can read any of them and search across them when you refer to something discussed elsewhere, and it can leave a note in another topic, which you see there and it reads when that topic continues. It only ever reads your own topics with it.
