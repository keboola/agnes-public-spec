# Talking to an agent in one conversation

Every conversation belongs to an agent. You have one lasting main conversation with each agent that keeps its full history, and topics next to it.

## One conversation per agent

An agent is not a topic. You have one **main conversation** with each of your own agents.
It is created the first time you
talk to the agent and from then on every time you come back you continue the
same one, with everything said so far still there.

Every conversation belongs to an agent; there is no chat outside one and no New
chat. Your main conversation with Agnes, your default agent, is your
**home conversation**: Agents opens it, and a question you ask on
Home, in **Ask or search** or in the command palette goes into it. A new
conversation starts as a topic of an agent, see
[Topics with an agent](agent-topics.md).

Conversations from before every chat belonged to an agent are topics of
Agnes, archived, with their whole history. Archived topics are hidden from
your lists: on Agents, **Show** beside **Archived** at the bottom of the
list unfolds the latest of them and your earlier conversations, and **Show all** opens
all of them in one list with a search box.

The conversation is yours alone. The agent's own
credentials cannot read it. You cannot rename, archive or delete it, and you cannot invite another
person into it. If the agent stops being available to you, the conversation
stops answering until it is again.

## From the command line

`agnes chat <agent>` resumes your main conversation with that agent and shows
its most recent messages. It behaves the same in the interactive prompt,
with `--once`, with piped input and with `--jsonl`, and it is never deleted
when you leave. Use `--new` to start a new topic with the agent instead; it is
kept, and `agnes chat topics <agent>` lists it, together with your conversations
with that agent from Slack, Teams and the API. With `--once`, piped input,
`--jsonl` or an agent token, `--new` opens a new API conversation instead, listed
under the agent's From Slack, Teams and API. When
you already have the most open topics allowed with that agent, your least
recently active topic that is not answering and has no open task is archived
first, and you can restore it:

```bash
agnes chat revenue-analyst
agnes chat revenue-analyst --new
```

`agnes chat conversations` lists your main conversation with Agnes and with
each of your agents, with its open topics under it, and marks with a `*` what
has something you have not read. Your earlier chats are archived topics of
Agnes or of the agent they were with. `agnes chat conversations <agent>`
lists your main conversation and open topics with that one agent, then your
conversations with it from Slack, Teams and the API; `--done` lists the done
topics. Each line starts with the id `agnes chat conversation-runs --session`
and `agnes chat transcript` take. `agnes chat sessions` lists only your main
conversation with Agnes and your Slack, Teams and API conversations, never
topics. `agnes chat conversation read <agent> --seq N` marks the conversation read
up to the agent's post number `N`; it never marks a topic. A program that shows
your conversation takes `N` from `agent_post_seq` in what it displayed, for
example in `agnes chat transcript <id> --json`, so nothing you have not seen is
marked read. `agnes chat conversation unread <agent>`
marks it unread again, as **Mark as unread** on the Agents page does. Add `--json` to any of these commands for the raw data.

You can keep several topics with an agent next to the main conversation, see [Topics with an agent](agent-topics.md).

## Long conversations

A conversation can run for months. The sandbox the agent works in is renewed
between turns once it has run for its time limit or used its token allowance;
the next message simply continues on a fresh one, with the recent messages
restored. Your daily and monthly allowances are not reset by this, and the
agent's notes about you carry over.

A long conversation is also summarized to fit what the agent can hold at once,
and the summary drops details. When you refer to something earlier that the
agent no longer sees in full, a number, a name or what one of you said, the
agent looks it up in the conversation itself and reads the whole message
before it answers. It finds everything since the conversation was last
cleared.

The sandbox is also renewed when what the agent works with changes while its
conversation is open: a connection, a plugin or a memory domain attached or
removed in **Works with**, by `agnes agent update`, or from the chat. Your next
message in that conversation in the web starts on a fresh sandbox that has the
new set, for example the tools of a connection you just attached, with the
recent messages restored the same way.

## In the web

Your agents with a main conversation appear in the **Agents** section of the navigation, with Agnes pinned at the top. Each agent has one row with its avatar, and the section lists only agents: team channels have their own **Channels** section below it, which also ends the list on Agents. Under each agent you find its main conversation, your topics with it and a group **From Slack, Teams and API** with the conversations you had with it in those places, each labelled with where it came from; conversations from those places that were not with a particular agent show under Agnes. The agent's conversations pane on Agents lists the same. If a conversation of yours is shown by no agent and cannot become a topic, **Earlier conversations** lists it below the agents and at the end of the list on Agents: an archived conversation from Slack, Teams or the API with another of your agents, a conversation about an artifact or an app that its page no longer opens, and an earlier chat that is still being turned into a topic. When there is nothing like that, the section is not shown. A bold name with a dot means the agent has written something you have not read yet; opening the row marks it read. On a narrow screen the same rows are at the top of the expanded navigation, and a dot on the menu control tells you something is unread while the navigation is closed. **View all** at the top of the section opens Agents, which lists every agent you can use, including those you have not talked to yet; while you are on that page, it says how many there are.

A conversation from Slack, Teams or the API opens in the web read only: it has no message box, and a line under it says where it was started ("Started through the API · read only"). Reply where it started, or press **Open main conversation** to go on in your main conversation with that agent in the web.

Earlier chats in the web that were not part of an agent's conversation became topics of the agent they were with, or of Agnes; the most recent stay open and the rest are archived, so you can restore any of them.

You can reach a conversation from:

- the Agents section in the navigation;
- the **Chat** button on an agent in Agents, which opens your main conversation with that agent;
- a link of the form `/agents?open=<agent id>`, or `/agents?home=1` for your home conversation with Agnes; an older `/chat` link still leads to the same conversation;
- **Artifact updates** on Settings › Notifications, or the command palette, when Artifact updates are on for you; both open its conversation. Its settings stay at Artifact updates, which also has an **Open conversation** button; the conversation's menu item **Agent settings** opens the agent panel, where it is turned on, which links on to that page. When the agent panel is off, **Agent settings** opens that settings page directly.

When you open a long conversation you see its latest messages first; scroll up to load earlier ones.

## Where did chat go?

Every chat you had is still there; nothing was deleted. Your earlier web chats became topics of the agent they were
with, or of Agnes when they were with no agent. Conversations that no agent shows any more became archived topics
of Agnes as well: the conversations of an agent of yours that was deleted (also an unused **New agent** removed
overnight), archived Slack, Teams and API conversations with Agnes, and a conversation about an artifact, an app
or a workflow whose page is gone. Each of them says where it came from under its title, for example
**Earlier · Weekend failures** or **Earlier · API**. **Archived** at the bottom of the list on Agents finds
them, and press **Restore** to continue one with Agnes. A conversation with a colleague's agent that was once
shared with you stays closed.

## Artifact updates reach you here

If you use Artifact updates, what your agent has to tell you arrives as a
message in your main conversation with it, instead of as an entry in your
inbox. A message about a mention or a share, and the daily digest, are posted
there and read as they stand: the digest lists the artifacts it is about as
links, a share names who shared what with you, and a mention shows the start of
the comment with a link straight to it. These messages are checked against what
you can read when they are posted and stay in the conversation afterwards. Nothing is posted twice: for each
mention or share you get either your agent's message or the standard
notification, never both. Messages the agent marks important still reach you
on Slack or Telegram when you have linked them, and the link in that message
opens this conversation.

The next time you write to the agent, it is shown what it posted since your
last message, so you can answer a post without repeating it. When the agent
finishes a reply while you are not looking at the conversation, the
conversation counts as unread.

## Questions asked from an app

When you ask an app's agent a question in the app's Ask panel, that chat is
listed among the agent's earlier conversations, labelled "asked in" followed by
the app's name. You can open it to read it. The agent's menu (Edit
agent, Duplicate, Delete) works from the moment the agent exists, before
anyone has chatted with it.
