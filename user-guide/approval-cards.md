# Approval cards

When an agent asks for your OK, the card says in one plain sentence what will happen.

When an action needs your OK, the agent shows an approval card in the chat. Not every action
needs one: some, such as creating an agent you asked for, run at once. The card starts with
one plain sentence that says what will happen, for example:

- "Send a Slack message to #sales: “Q3 numbers are in…”"
- "Delete the folder /data/scratch and everything in it"
- "List the files in the reports folder" (for a command, the agent's own description of it)
- "Create the agent “Pipeline Watch”"

A tool from a service your organization connected runs without a card when your admin has marked
it read-only. That also holds when
nobody is watching, such as a scheduled run. A call that would share with everyone or publicly
still asks.

Every tool gets a sentence, including tools from services your organization connected. Each of
the agent's own tools has a sentence written for it, such as "Read your conversation with “Sales
bot”": an agent is named by its name when you can use it, and an internal id is never shown in
the sentence. A tool from a connected service is described by what it does and to what, for
example "Run the job “Nightly load” in Keboola". Its other values are listed under the sentence by name
(To, Subject, State), and a long text it sends, such as an email body or an issue description, shows
right under them as formatted text, so you read what will be sent without opening anything. For a command, the
card shows the agent's description of it; without one, a plain summary of a simple command, or
"Run a shell script in your workspace" for anything more complex. Long values are cut short on
the card, and arguments named like passwords, tokens or keys are not quoted.

The exact command or call the agent wants to make is folded under **Details** on the card; for a tool from a connected service it is under **Technical details**, exactly as sent. Credential headers are
hidden there; other values are shown as the agent sent them, and a very long call is shortened.
A command is shown on the card itself, without opening anything, when it deletes something, when
it holds more than one command, or when the card's title is the agent's own description of it:
read the command, not only the title, before you allow it.

Google asks a person to confirm some actions in Gmail, Calendar and its other Workspace services,
such as sending an email, moving one to the trash or reading items that came from outside your
organization. For those the approval card is that confirmation: it shows what Google asks, and when
you choose **Allow**, Agnes confirms that one call to Google. Such a card always waits for a
person. In **YOLO mode** Agnes answers Google's question for you. In **Auto mode** it does so when the
action is not critical, such as reading a Gmail thread that holds a reply from outside your
organization, or when you asked for exactly that action: the chat, and a schedule or a routine that waits for a reply, go on without a card.
At **Always ask**, when Google asks to confirm an action that ran without a card, the action does
not happen, and the agent's next try asks for your OK on a card. When Google asks to confirm a read,
such as opening one spreadsheet, only that same read asks on a card from then on, not every read of
the tool.

A card for a Slack message also offers **Always allow for this Slack channel**, or **Always allow for this
person on Slack** when it is a direct message, and a card for a message to a Google Chat space offers
**Always allow for this Google Chat space**. It sends this message, and from then on your messages to that
same place go out without a card, in a chat, a schedule or a routine, at any approval level, also in its
threads and with a different text. On the card of a run nobody watched the button is **Always allow and
send**. The command line offers it only for a schedule's other actions, so choose a place in the web app. A message to any other place still asks, and so does one from a run that outside text started, one
from a suggested step built on something the agent read, and one for another person. The agent can still read
other content in the same run, such as an email, before it writes: allow only places where a wrong message
would do little harm, and be careful with channels shared with another company. It covers only messages sent
with your own sign-in: an agent that signs in to Google Chat with its own account does not offer it and always
asks. A conversation with an artifact's assistant always asks before a Slack message, and so does the agent
while you drive. **Settings › Access** lists these places under **Slack and Google Chat destinations that
never ask**, with how many there are and, past six, a search across all of them; the remove button (×) beside
one, shown when you point at it, makes your messages there ask first again.

The same Google question reaches you outside Agnes too, when Claude Code or another MCP app
calls Google through Agnes's MCP server. An app that can ask you shows Google's question with
**Allow once** and **Don't allow**: **Allow once** lets only that one call through, and **Don't
allow** keeps Google from running it. On the Agnes page, a message to a Google Chat space also
offers **Always allow for this Google Chat space**, the same as on a card. Through `agnes mcp`, and in an app that cannot ask you, you get a
link to a Agnes page that shows the question, the exact call and the app that asked, with the
same two buttons. An app that can open links for Agnes, such as Claude Code, shows that link as a
button that opens the page; continue in the app after **Allow once** there, and the call runs. If you
continue before answering the page, the app shows the link again. Whichever app asked, the same question also waits in your Inbox, and you can
answer it there: the item names the tool ("Allow Gmail.send_message?") and its preview line starts with
the call's subject or summary, then who it goes to, so two calls of one tool read apart. After **Allow once** on the page or in the Inbox, pick **Allow once** or **I
answered in the browser** in the app if it still asks, or ask the agent to try the same call again;
that try goes through once within 15 minutes. Closing the question in the app without an answer is not **Don't allow**: Google does not run the call, and the question keeps waiting in your Inbox. The question waits 15 minutes, only for the person whose Google
account the call uses, and never allows more than that one call: trying the same call again while it
waits brings back the same question. A service account has no person to answer it: an admin can
let Agnes answer it for that account instead (see
Service accounts).

Under its sentence the card says in one line why it asks:

- "Asking because the approval level for … is Always ask": the agent's Asks before, or your own
  approval level, asks before every change.
- "Asking because Auto mode runs on its own only what you ask for yourself, and it could not confirm
  this step came from a message you just sent": a step from a schedule, a trigger or another agent
  asks in Auto mode.
- "Asking because this conversation started from content from outside" or "…came from a suggested
  step built on content from outside": see [How much agents may do without asking](agent-approvals.md).
- "Auto mode would have allowed this, but its OK did not reach the agent in time": Auto mode
  allowed the step, but its answer was late, so the card asks you instead. Choose **Allow** to go on.
- "Auto mode stopped here to ask you: …": the action does not match what you asked for, or it looks
  dangerous. The sentence says what does not fit. See
  [How Auto mode decides](agent-approvals.md#how-auto-mode-decides).
- "Critical actions need your OK, unless Auto mode is sure you asked for exactly this, or you use YOLO
  mode": the action is one of the critical ones, such as sending an email or sharing with everyone.
- "Google asks a person to confirm this, so it needs your OK": the action is
  not critical, but Google asked a person to confirm it, for example a Gmail search that reads mail
  from people outside your organization. It shows at **Always ask**; in Auto mode and YOLO mode
  Agnes answers such a question for you. Your Google Workspace admin decides which actions
  Google asks to confirm.

Choose **Allow** to let the agent go ahead, or **Deny** to stop it. Nothing happens until you
answer. Where your admin lets people choose how much agents may do without asking, a card can also
offer **Allow and switch to Auto mode**; see [How much agents may do without asking](agent-approvals.md).

A command or call longer than 2,000 characters does not fit on the card. The card then shows only
its beginning, on the card itself, with a warning that says so. Such a command is never titled
with the agent's own description of it: the card reads "Run a shell script in your workspace", or
"Delete files?" when the part shown deletes something, and it does not offer to allow the command
for the rest of the chat. Allowing it runs all of it, including the part you cannot see. When you
cannot tell what the rest does, choose **Deny** and ask the agent to do the work in shorter
steps.

## When your chat wants to change something as an admin

If you are an admin and your conversation has admin tools on, its admin tools that only read (lists, the access picture, settings) run without a card. If your instance lets your chat make admin changes, a change that needs your OK shows a different card. It says what will happen, the category, and why it asks, and it has two buttons: **Run it** and **Don't run**. In a web conversation it waits until you answer it, like any other card; elsewhere it expires after five minutes. Details are in [Admin guide: people, groups and access](admin-access.md#what-your-chat-may-do-with-your-admin-rights).
