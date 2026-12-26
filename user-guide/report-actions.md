# Report actions: define your own action

Let a report open a ready-made request to one of your agents, with your task and the reader's own numbers already written in.

Audience: administrators.

## What it is

A **report action** is a button in a published report that opens the
reader's topic with Agnes about that report. Its message box is already
filled with a request to an agent you choose, carrying a task you wrote, with
the reader's own numbers from the report put in. For example: "Ask Tracker
(agent id ...) to do this and bring its answer back here: File a task about
this drop in revenue: ..." for an agent that has your tracker connected. The
agent id makes sure the task reaches the agent the report chose, even when
another of the reader's agents has a similar name. When the report chose
Agnes itself, the message box holds just the task.

Nothing is sent on its own. The reader sees who proposed the task, reads it,
changes it if they want, and presses Send. Agnes then passes the task to
the agent, which does it with its own instructions and connections and the
reader's own permissions, and its answer comes back to the same topic. The
agent works in its own topic under Agents: anything it wants to
change in a connected system asks for the reader's approval there, not in the
topic about the report.

## Before you start

- An administrator has turned on **Report actions** in server settings. While
  it is off, declaring actions and every action page answer that the feature
  is disabled.
- The instance runs on the Postgres app-state backend.
- You pin one of your own agents. An agent is used only by its owner, so
  another reader who opens the action is told the agent is not available to
  them.

## Step 1: Create the agent

Open Agents and create an agent for this job. Give it narrow
instructions, for example "File one task from the details you are given, then
tell me what you filed." Under **Capabilities**, attach the connection it
needs.

## Step 2: Declare the action in a report

When you publish a report version, declare the action: its label, the agent
from step 1, and the task, written in your words with placeholders for the
numbers from the report's queries. See [Artifacts](artifacts.md),
section *Actions in a report*.

## What the reader sees

1. **Prepare.** The reader selects the action. The page shows the task as the
   author wrote it, with the reader's own numbers filled in, how many rows each
   input has, whether it was cut short and when the numbers were computed. It
   also names the agent that will receive it.
2. **Open in chat.** The reader's open topic with Agnes about the report
   opens, or a new one when none is open (one marked done is never reused).
   The request to the agent is in the message box, with a line saying the task
   was proposed by the report author. The reader can edit it. Nothing is sent
   until they press Send.
3. **Send.** Agnes asks the agent to do the task and brings its answer
   back to the topic. To approve what the agent wants to change, open its topic
   under Agents.

A prepared task is private to the reader and valid for ten minutes. If the
report is republished, the reader loses access to the numbers, or the agent is
no longer available to them, opening the chat is refused and the reader
prepares the action again.

## Tips

- Write the task so that it reads well as a message from a colleague: say what
  to do and what to leave alone.
- The numbers arrive as plain text in the task. The reader can check and
  correct them before sending.
- Test the action yourself on a draft report before sharing it.
