# Topics with an agent

Keep several topics with one agent, each with its own history, and let the agent post a result into the right one.

## What a topic is

Next to your main conversation with an agent you can keep **topics**: a client, a project, a recurring question. Each topic has its own title, its own history and its own unread mark, and the agent keeps the topics apart. A title is plain text of up to 120 characters: line breaks, control characters and invisible formatting marks such as right-to-left overrides are refused, emoji are fine. A topic is private to you in the same way the main conversation is: the agent's owner cannot read it.

Every new conversation with an agent starts as a topic. You open a topic yourself, or the agent opens one when you ask it to or when it meets a new matter while it works on its own, for example in a schedule. You can have a limited number of open topics with one agent; your administrator sets it, 20 by default. A new topic you have not written in yet does not count for its first 24 hours, so opening one never archives another while you are within the limit. Once you have written in more topics than that, the next one you start archives your least recently active open topic with the agent first; you can restore it. The first time you open Agnes after this change, your earlier chats in the web become topics of the agent they were with, or of Agnes when there was none: chats with a message in the last 14 days stay open, at most five per agent and within the limit, and the rest are archived topics you can restore and continue. Archived chats become archived topics you can restore; pinned chats stay pinned, and old links to them keep working.

The agent knows your other open threads with it. When you mention in your main conversation something you worked out in a topic, or the other way round, it can read and search that thread and carry on from it. Whenever another thread changed since it last looked (a new message, a new title, a topic opened or archived), it gets a short overview of your threads with your next message. It only reads your own threads with that agent, and an archived topic only when it knows which one you mean.

A topic of your own can be made a Collaborative Session, and it can show you [questions colleagues asked](corporate-memory.md#questions-colleagues-asked) that nobody has answered yet.

A topic uses [automatic model choice](chats.md#automatic-model-choice)
unless its agent has an explicitly chosen model, which takes precedence, or
your administrator set one model for all conversations to a model from a named
provider, in which case the topic uses that model. The topic keeps its history across reconnects and runtime changes.

Where enabled, a topic can keep
[background work](background-runs.md) running while you continue
talking. The result returns to the originating topic, and its run details
keep the delivery state of task changes.

## Archiving and restoring

When a matter is resolved, archive its topic. An archived topic leaves your list and the agent never posts into it, but its history is kept and you can find it again and restore it. A topic cannot be archived while the agent is answering in it; try again when the answer is done. You cannot write to an archived topic until you restore it. Restoring at the limit of open topics makes room the same way a new topic does: an open topic that is not answering and has no open task is archived first, one with no messages before one with messages, and a short note says which, for example “Archived ‘Q3 close’ to make room”. If every open topic is busy, you are told to archive one first.

## In the web

Topics stay out of the way until you start one. On Agents, **+** on the agent's row, **New topic** in the **⋯** menu on the agent's row or in the conversation's **⋯** menu starts one. The **Agents** entry in the left menu starts one with Agnes each time you open it; to have it continue your latest conversation instead, choose **Continue my last conversation** under the gear above the Agents list. It opens the topic at once, with the message box ready, so you can start typing straight away: there is no title to type. Pressing **+** again before you write anything does not add another topic to your list; a new topic you open in another browser tab or on another device is its own conversation. When you are over the limit of open topics, starting one archives the least recently active one that is not answering and has no open task to make room, and a short note says which, for example “Archived ‘Q3 close’ to make room”. The topic is called *New topic* until its first answer, then it is named from what you asked, the same way chats are named. **Rename topic…** in the topic's **⋯** changes the name, and a name you give is never replaced. If every open topic is busy, you are told to archive one first.

Your open topics with an agent show indented under it in the Agents list (an agent with open topics has an arrow beside its row that hides or shows them, and the list remembers your choice), and in the conversation history menu (the clock button in the conversation's header), which lists only open topics. The **Display** button (the sliders above the list) chooses what the list shows: the **Last message** line under each agent and each topic, and whether agents are ordered by **Last activity** or by **Name**; **Reset to default** brings back the usual view. Selecting a topic opens it next to the agent's panel and marks it read. A topic's row in the list has its own **⋯** with **Mark as unread** (for an open topic you have read), **Rename…**, **Archive topic** and **Delete topic…**, which asks first; the same menu, without **Mark as unread**, sits beside each topic in the Agnes window's topic list. Archiving, deleting or marking unread the topic you have open takes you back to the main conversation, so a topic marked unread stays unread until you open it again. Each topic's row shows its title on one line and, while **Last message** is shown, a second line with when it last changed and its latest message; rest the pointer on a cut title to read it whole. A topic you have not read is bold with a dot. Inside a topic, the conversation's **⋯** menu has **Back to main conversation**, and the conversation history menu lists the main conversation under that name.

In a topic, the **⋯** menu offers **New topic**, **Rename topic…**, **Archive** and **Delete topic…**. Archiving shows the toast **Topic archived** with **Undo**, and is refused while the agent is still answering, so try again when the answer is done.

Archived topics stay out of the Agents list, so archiving clears it. The search box over an agent's topics still finds its archived topics: after the open matches, an **Archived** label and then the matching archived ones. All of them, with every agent, are in one list, with a search box and the most recently archived first. **Show** beside **Archived** at the bottom of the list on Agents unfolds the ten most recently archived topics and your earlier conversations right in the list, and **Show all** under them opens that list, as does **Archived topics** in the conversation history menu (the clock button in the conversation's header). **Archived topics** in an agent's **⋯** menu, there for an agent that has some, opens it searched for that agent. Opening one shows it read-only with **This topic is archived** and a **Restore** button, and you cannot write until you restore it. A row's **⋯** menu there, and the topic's own **⋯** menu, have **Restore topic** and **Delete topic…**. When you archive a topic, the message that confirms it says where to find it, with **Undo**. Archiving also cancels the topic's open agent tasks; the message then says so and offers **Restore topic** instead of **Undo**, because restoring the topic does not restart them. If an archived topic is the one you wrote in from another tab, the same notice appears.

Where the navigation has an **Agents** section, your topics with each agent also sit indented under its row there. Use the arrow on the row to show or hide them.

## Continuing from an answer

To follow a side question without derailing the conversation, choose **Continue from here (new topic)** under a finished answer (among the answer's buttons, or in its **⋯** menu in the new look). A new topic opens with the conversation up to and including that answer, followed by a line **Continued from …** with **View** to go back. The agent knows that context from its first reply. The original conversation does not change. It works from your main conversation and from any topic, also an archived one, as long as the answer has finished. A conversation held back as sensitive cannot be continued this way.

The copied messages cost nothing: they carry no tokens or spend, and they are not read again by the analysis that learns from your corrections.

## Deleting a topic

**Delete topic…** in a topic's **⋯** asks first, then deletes the topic and its messages for good, together with the files you uploaded in it: they leave **From another conversation** and cannot be attached again. A file you also added to another conversation stays there, and a copy already saved to your Library stays in the Library. To keep the history, archive the topic instead. A topic that an agent task delivers its results into cannot be deleted; archive it.

## From the command line

*(Technical example omitted from the public copy.)*

`--about <kind>:<id>` opens your topic about one thing (an artifact, a workflow,
an app, a person or an Inbox item) and reuses it while it is open, the same topic
Agnes beside that thing's page talks in; on `agnes chat topics` it lists only
the topics about that thing.

`agnes chat conversations --archived` lists your archived topics with every
agent, most recently archived first. `agnes chat topic done`, `close`, `undone`
and `reopen` and the flags `--done` and `--closed` still work as other names.
`agnes chat sessions rename` and `agnes chat sessions delete` also take a topic
id: deleting archives the topic, and `--permanent` deletes it for good.

## From an AI assistant over MCP

An assistant connected to Agnes over MCP can do the same for you:
`agent_conversations_list` and `agent_topics_list` list your conversations and
topics, `agent_topic_messages_list` reads one, `agent_topic_create` starts a
topic (with `about_object` and `about_id`, it opens your topic about one thing), `agent_topic_update` renames it, archives it or restores it, and
`agent_topic_delete` deletes it for good. `agent_topic_read` marks a topic read,
`agent_topic_unread` marks it unread again, and `agent_topic_continue` starts a topic from one answer of a conversation. An
assistant's question to an agent (`agent_ask`) starts a conversation listed under
the agent's From Slack, Teams and API; with a topic's id it is asked inside that
topic, or inside your main conversation with the agent, as `agnes agent ask
<agent> "<question>" --topic <topic id>` does. An archived topic is restored first.

`agnes chat topics` marks topics with something you have not read with a `*`.
`agnes chat topic read <topic id> --seq N` marks one topic read up to the
agent's post number `N`, and leaves your main conversation and other topics as
they are. `agnes chat topic unread <topic id>` marks it unread again. `agnes chat conversations` shows every agent with its open topics in
one list.

## The agent writes to you

An agent can post a message to you without you typing to it: when a schedule it runs finishes, when a trigger fires, or when you ask it in a chat to put something into another topic. The message goes to your main conversation or to the topic it names, and a new matter can get a new topic of its own. It never goes into an archived topic. A run answering directly in a conversation does not also post a second copy of that answer; separately accepted background work can return its result while you continue another answer. Posting is limited per run, so one run cannot flood you.

The next time you write in that conversation or topic, the agent is shown what it posted since your last message, up to the ten most recent and with long posts shortened, so you can answer a post without repeating it. Say again anything that matters if you suspect it was cut.

### Sources

When an agent reports something it found in your data, it can list where the facts came from. The message then ends with a **Sources** list, one reference or link per line, so you can check the result without asking the agent how it got there.

### A Slack message when something needs you

A message an agent posts on its own stays here in Agnes. You get a Slack direct message from the Agnes bot only for an alert: when an agent asks you a question, a task fails, or anything else waits on you and should not wait, such as a workflow approval. The message names the area and what it waits for (such as "Agents · Needs your answer"), who sent it, the alert's title and why you got it, with a button to open it (**Answer**, **Review** or **Open in Agnes**) and one to turn that kind of Slack message off (**Turn off agent notifications** or **Turn off other notifications**; on a question you can answer in Slack it sits in a small menu at the end of the buttons). A question you can answer in Slack is shown there in full, only to you (see below). Otherwise nothing an agent wrote is copied into Slack, and neither is what a Google confirmation is about. Each alert sends one message, within about a minute, and none if you already handled or read it in Agnes. When the same agent sends another alert while an earlier one from it is still open, its earlier Slack message is edited instead, for example to say "2 things need you" with a button to see all of them in your Inbox, so you are not pinged again. Alerts that come from no agent are grouped by their kind the same way. A request asked again after the earlier one expired unanswered, such as a Google confirmation an agent retries, edits the same message for six hours and says how many earlier requests expired, instead of sending a new message each time.

#### Answer in Slack

These questions arrive as their own message, with the whole question and buttons to answer it:

- **A question from an agent**: what it asks and what it already tried. **Answer** opens a small window for your text, and says when the answer is shared with the agent's owner.
- **A workflow step for you**: its task, with one button per choice when the answer is a choice, or **Answer** with a window for text, numbers, dates and yes or no. When the workflow suggests an answer with a note, the note goes with that answer only; another answer is sent without it unless you change it.
- **Several questions from one workflow step**: one more message that lists them, with **Do all as suggested**. It says what it will answer before it does. Each question also has its own message, so you can answer some of them differently first.
- **A question from memory** you may know the answer to: **Answer**, **Not me** or **Dismiss**, which closes it for everyone and says so before you confirm.
- **A report waiting for your reply**: the last message from support. **Reply** opens a window for your text.

You can also just reply in the message's thread. When the question takes one text, Agnes asks what your reply is: **Send as answer** sends it, **Discuss with Agnes** starts a conversation about the question instead. Nothing is sent as your answer until you choose. In that conversation Agnes never answers for you.

Only you can answer, and only what the message shows. When the question is answered, here or in Slack, expires or changes, the message shrinks to the question's sentence, the result and a link to open it, and its buttons go. A question that is too long for Slack, an answer with a more complex shape and a support message with a file or a picture come with **Open in Agnes** only. So does a restricted report, and its text stays out of Slack. An administrator can turn answering from Slack off.

**Turn off agent notifications** and **Turn off other notifications** ask first, then stop that group of Slack messages: agent notifications come when your agents or chats ask you something, wait for your OK, fail, raise an alert, draft a decision for you or need you to confirm an action in Google; other notifications are everything else (questions from colleagues, workflow steps waiting for you, decisions sent to you, reports, and artifacts, access requests and messages colleagues send you). They still reach your Inbox here, and the message keeps its button to open it. Both switches are in your notification settings under **Channels**, **Slack**, where turning a switch on brings them back; from a script, the REST API with `{"agents": false}` or `{"other": false}` does the same.

This needs Slack to be set up on your instance and your Slack account linked to Agnes (send `/agnes link` in Slack). For an agent's question or a failed task, if Slack is not set up or not linked, or Slack refuses the message, the conversation gets a short note from Agnes saying so, and the alert stays here in Agnes either way. Agnes tries a failed send once more before it adds the note. In the rare case that Slack's answer is lost on the way, you may get the direct message twice, or a note that it may not have arrived.
