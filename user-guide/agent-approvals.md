# How much agents may do without asking

Choose whether your agents ask before every action, only when something does not match what you asked for, or never.

Before an agent changes something, sends a message or runs a command, it normally asks for
your OK with an approval card. You choose how often that happens.

Open **Settings → Access** and find **Agent approvals**. There are three choices:

- **Always ask.** An agent asks before it changes, sends or shares something. It does not ask
  to look things up, to work on files and run the commands the safety check allows in its own
  workspace, or to create or update a private artifact only you can see.
- **Auto mode.** The agent works without cards, both when you ask for something in a chat and in its
  scheduled, task and delegated runs. That includes critical actions you asked for, such as "send it to
  Jana". It asks when an action does not match what you asked for or looks dangerous, see
  [How Auto mode decides](#how-auto-mode-decides). This is the default until you choose a level.
- **YOLO mode.** The agent does everything without a card, the critical actions below included:
  it sends messages and emails, shares with everyone, deletes, and changes its own settings and
  schedules at once, both in a chat and in the runs nobody is watching. Choose it only for an agent
  whose work you do not need to check first: a sent message cannot be taken back.

Your admin sets the highest of these that people may choose on your instance. By default it is
**Auto mode**, so **YOLO mode** is offered only where the admin allows it. Settings
shows only the choices your admin allows. If you chose a level that is now above the limit, the limit
applies instead, and your choice comes back if the admin raises the limit again. If the admin allows
only **Always ask**, everyone who never chose a level is on **Always ask** too, and a card that waits
for that reason says so.

Critical actions always ask at **Always ask**, ask in **Auto mode** unless you asked for them, and run without a card in **YOLO mode**:

- deleting an agent,
- sharing something with everyone, or making it public,
- moving a file into a collection everyone can read, from one they cannot,
- removing the password from a public link,
- sending or scheduling a Slack message through a Slack connection,
- sending, forwarding or replying to an email, or creating a filter (a filter can forward mail on
  its own), through a Gmail connection,
- sending an invitation or creating a calendar event, through any connection,
- changing which agents may use a data app,
- loosening an agent's own approvals or limits: a looser approval level or more tools for its
  unattended runs, or removing every limit on its allowed actions. In **Auto mode** this one asks
  even when you asked for it.

## How Auto mode decides

Before a critical action, a command the safety check would stop for, or a change in a connected app,
Agnes has a small AI model compare the action with what you wrote. The model sees your
messages, the agent's instructions, the schedule's task, the agent's earlier steps and the exact action. It does
not see what the agent read in emails, pages or documents, so text hidden there cannot talk it into a yes.

The action runs without a card when you asked for it, in your own words or as part of a larger task,
or when you said yes to what the agent offered. You get a card when:

- nobody asked for it, for example you wanted a draft and the agent is about to send it,
- the recipient, the channel, the audience or the amount is not what you asked for,
- you said to wait or not to do it, or you denied the same step before,
- it follows an instruction the agent found in an email, a page or a document,
- it would send passwords, or your or your company's data, to an address or website you did not name,
- it is dangerous: it deletes or changes much more than the task needs, runs an unknown script from the internet
  or weakens a security setting.

When you ask for something regular, such as "every Monday send me a summary on Slack", the agent saves it as a
schedule with its own task. Agnes compares that task with your words once, when it is saved, and saves it without
a card when they match. Each run then sends what the task says, where it says, without asking.

A schedule the agent saved without your confirmation before this check existed, or in **YOLO mode**, still asks before
it sends or shares something with anybody but you. Change its task yourself or choose **Always allow** on its card to
stop that.

The card says in one sentence what does not fit. In a run nobody is watching the action waits in the
agent's conversation, as every other one that needs you.

When the model cannot be reached, fixed rules decide: every critical action asks and ordinary actions
run. An admin can switch the check off for the whole instance; the same rules then apply.

A few things ask in **YOLO mode** too, because the request is not yours or the card is the point:

- a plan the agent wants you to read before it starts,
- adding or changing a trigger, whose address and secret are shown only in your browser,
- pausing the agent you are talking to, which stops the conversation,
- runs started by text from outside, such as a webhook, and requests from another person's agent,
- conversations with an artifact's own assistant,
- in **Auto mode**, a critical action after you only reacted to a message. A 👍, ✅ or 🚀 on what the agent offered counts
  as your yes and needs no card. After any other reaction the action asks, and it also asks when the
  agent read something outside Agnes, such as an email, for the answer you agreed to, or the answer
  repeats a name or a number from there.

A suggested next step can also make an agent ask. When an answer read content from outside
Agnes, such as an email, a web page or a connected app, whoever wrote that content may have
put its next steps there. That counts only for a step that names something from that content you
never wrote in the conversation yourself: a number, a code, a name, an address or a web address,
such as "Remove the DHL delivery 4711" after reading an email about it. A step that names nothing
like that, such as "Try opening the shop again", works at your usual level. Clicking a step that
names something from outside still sends it, and the agent still looks things up without asking,
but anything it would change, send or share waits for a card first, whatever level you chose and
even for tools you pre-approved. A change to the agent's own settings or schedules
becomes a proposal you confirm, and creating an agent or saving a standing instruction from that click is
refused. Write the request in your own words to work at your usual level.

Only a person answers a card. An agent, or a script it runs, cannot answer its own cards: the card
waits for you.

Agnes checks sharing with everyone, moving a file into a collection everyone can read and making
something public on the server too. If an agent tries it from a script, without your OK for that step (on a
card, or because **Auto mode** found you asked for it) and without **YOLO mode**, Agnes refuses it and
the agent has to ask you. Your own sharing in the web app is not affected.

The server also checks Slack sends and scheduled messages. Below **YOLO mode** each one needs an OK for the
exact text and destination, from you on a card or from **Auto mode** when you asked for that message, and a saved tool approval cannot
replace that decision. The exception is a channel or a person you always allow: your messages there go out
without a card, whatever their text, from chats and schedules (see
[Approval cards](approval-cards.md)). In a run nobody is watching, a message that has neither OK waits for
your tap. Agnes sends using your own Slack connection. If the full text
and destination do not fit on the card, shorten the message and try again.

Spending more than an agent's wallet budget is refused by the wallet itself. Raise the budget
first if you want the purchase to go through.

## Runs nobody is watching

A scheduled run, a task or a run another agent started follows the level of the person it runs for.
A run never fails because it needs your OK. It does everything it can, and each action that
needs you waits in the agent's conversation, on the run's card, with its exact content:

- **Send** (for a message, an email or an invitation) or **Do it** carries the action out with
  one tap. The run's own conversation picks it up and does exactly that action, nothing else.
- **Edit** opens a message to the agent about the run, so you can ask for a change first.
- **Dismiss** drops it.

You get a notification when a run finishes with something waiting, and also when a message one
of your agents sent to another agent could not be delivered, so the work it asked for was not
done. An agent set to **Tools only** cannot leave an action waiting: it skips the action, and the
run is marked as needing your attention. If another agent asked for that work, you get a notification too. In the iPhone and Android
apps the action is under **Agents** in **Needs you**, with the same choices except **Edit** (see
[the iPhone app guide](iphone-app.md)). At **Always ask**, an action
from a scheduled run also offers **Always allow and send** (or **Always allow and do it**): it does the
action now, and later runs of that schedule do it without a card. A message to people (an email, for example) can ask in **Auto mode** too, and its card offers the same there, bound to its recipients and settings: the card lists the recipients, later runs send to exactly those people without a card as long as only the subject, text or attachments change, and a message to anyone else, a reply into another thread or any other changed setting waits again. A Slack message, or a message to a Google Chat space, works by destination instead: **Always allow and send** lets your later messages to that Slack channel, that person on Slack or that space go out without a card, from every chat and schedule of yours (see [Approval cards](approval-cards.md)). Any other message that your own Google sign-in confirms each time, such as an email, never offers it and waits for your tap. Other critical actions never offer it either. The schedule's row under **When it runs** in the
agent panel lists what it always allows as **Always allowed**; the × beside an item takes it
back, and the next run asks again.

Your admin decides whose runs follow a level: by default runs of an agent's owner do. Runs started
by outside text, such as a webhook, never follow a level.

A new schedule runs only at its times. Its card offers **Run now** if you want to see a run
first; nothing starts until you press it.

## Change it from a chat

The chat box has a hand button beside the send button; it opens the levels, with a check next to
your current choice, and its tooltip names it, for example **Agent approvals: Auto mode**. Pick another
level there. In a chat with Agnes it changes your default; in a chat with one of your agents it
changes your choice for that agent only, and **Use my default** goes back to your default.

While you are on **Always ask**, an approval card in a chat also offers **Allow and switch to Auto mode**. It allows that action and switches you to **Auto mode** in one click (for
that agent only, in a chat with an agent). Cards for critical actions do not offer it.

The work you started continues as yours after you answer a card: once you are on **Auto mode**, the rest of that answer runs without further cards, except for what [Auto mode stops](#how-auto-mode-decides).

## A different choice for one agent

Open the agent and pick a level under **Asks before** in its panel, or with the hand button in a
chat with it. **Use my default from Settings** goes back to your choice in Settings.

Your choice applies only to you.

## Pre-approved tools

The owner of an agent can pre-approve single tools for it: ask the agent in its chat, or use
`agnes agent approvals`. Those tools then run
without a card in the agent's unattended runs and in the owner's own chats with the agent. They
never apply to other people who use the agent, for example in a channel.

When an unattended run stopped because a tool was not pre-approved, the run shows as **Needs
you** with **Allow** and the tool's name on the agent's conversation, together with what the tool
does and what allowing it changes. One click pre-approves exactly that tool, as it would in this
section.

A tool that sends something to other people (it sends, forwards or replies to a message, invites
someone, shares something or creates a calendar event) asks at **Always ask**, and in **Auto mode** when you did not ask for it,
from any connection, and so do the other actions in the list above. These tools are not offered for pre-approval, and approving a
whole connection does not cover them.

A schedule you set up with the agent in chat follows your level too: nobody lists its tools in
advance (see [Creating agents from chat](creating-agents-from-chat.md)).

## Only you can change it

Your choice can be changed only by you: signed in to Agnes, in the Agnes iPhone or Android
app (after Face ID, a fingerprint or the screen lock when you raise it), or, where your admin allows
it, with your own full-surface personal token (below). An agent cannot raise it, and neither can
Claude or the token `agnes auth login` stores.

Where your admin turned it on, you can also see your choice from a terminal with
`agnes agent approval-level show` (`--agent <name>` for one agent), and change it with
`agnes agent approval-level set <level>`. From the terminal you can only lower it, with your own
full-surface personal token; raising it needs you signed in to Agnes. The token `agnes auth login`
stores can only read it. Claude can tell you your choice, but not change it.
