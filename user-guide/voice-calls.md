# Calling an agent

Talk to an agent out loud, in the browser or by dialling its phone number, and find the transcript among your conversations afterwards.

## What it is

You can talk to an agent the way you would call a colleague, by dialling the
phone number the agent's owner gave it. In the browser you talk to
Agnes in voice mode (below). The agent picks up, says that it is an AI
assistant, and holds a spoken conversation in Czech or English. When you hang
up, the transcript and a short summary appear among your conversations, and you can
carry on in text from there.

In a call the agent speaks with the same instructions it follows in chat, but
it cannot look anything up. To ask about data, artifacts, people or access
out loud, use voice mode in a conversation (below), when your admin has turned it on.
When its instructions describe a person, for example a
manager's working manual, the agent answers the way that person most likely
would, as a sparring partner. It never claims to be them and never decides or
approves anything on their behalf. When you say goodbye, the agent says
goodbye too and hangs up.

The call knows where it runs: on a phone-width screen, in an app without
Agnes's pages, or in the car, the voice describes where things are in
words instead of opening pages. While you drive it makes no change that needs
your yes. Ask for one anyway and it offers to prepare it; say yes and the agent
prepares it, and the voice tells you the approval waits in your Inbox, to
approve later on your phone.

This feature is **experimental** and needs a Postgres-backed Agnes
instance. An admin turns it on and sets it up; an agent's owner then decides
whether that agent takes calls.

## Talking to Agnes (voice mode)

When an admin has turned voice mode on, the menu on the left shows **Talk to
Agnes** (a sound-wave icon) right under **Ask or search**. On a phone the
same sound-wave button sits in the header at the top. ⇧⌘Space
(Shift+Ctrl+Space on Windows and Linux) starts it too, and so does the small
sound-wave button **Talk to Agnes** in every message box: the chat, a
conversation on Agents, Agnes beside the page and the workflow
designer. Voice mode always talks to Agnes, your default agent, even when
you start it from another agent's conversation. The call keeps its own topic,
**Call with Agnes**, among Agnes's topics, so it never writes into the
conversation you are typing in: you can keep writing to another agent while you
talk.

1. Choose **Talk to Agnes**. The call bubble appears at once and says
   **Connecting…**; the first time, your browser asks for the microphone and the
   bubble says **Waiting for microphone permission…** until you allow it. If the
   microphone is blocked, Agnes says so: allow the microphone for this
   site in your browser's settings and try again. Clicking again or pressing ⇧⌘Space while
   the call connects opens that call; it never starts a second one, and you
   can be on only one call at a time. The bubble sits just above the page's
   message box, lined up with it (beside the menu on a page
   without one, a bar across the bottom on a phone) and says **Listening…** once connected; the
   agent does not greet you, just start talking. Agnes beside the page
   stays as it was.
2. Ask out loud. The bubble shows the live caption on one line: what you say
   after **You**, and what the voice says after **Agnes**; rest the
   pointer on it to read a long line in full. A dot at the start of the bubble shows who has
   the floor: green while you speak or it listens, blue while Agnes
   speaks, amber while the agent works (**Agnes is looking it up…**) and
   red while a card waits for you. Everything said in the call, your words
   and the voice's replies, is saved in the **Call with Agnes** topic.
   The voice only passes on what the agent says. It never asks you anything
   for the agent, never refuses a request on its own and never makes up a
   next step: when the agent asks you a question, the voice asks it word for
   word.
3. When the chat needs your confirmation or an answer, for example to create
   an artifact, the voice reads you the card's own question and its options
   as they are written and can answer it for you once you say which. The
   bubble says **Agnes needs your answer** and opens the call's
   transcript with the card and its buttons.
4. The bubble holds the call's controls: the arrow, **Mute** (the microphone
   turns red while muted), **End**, **⋯** and **Minimize**. The arrow opens the call's
   transcript above the bubble, the **Call with Agnes** conversation with
   your words, the answers and any card that waits for you with its buttons;
   **Open in Agents** opens the same topic on Agents. This browser remembers
   whether the transcript was open. **⋯** holds:
   - **Hide live captions** or **Show live captions**: hidden, the bubble shows
     only the state. This browser remembers your choice.
   - **Open in Agents**: the call's topic on Agents.
   - **Sound settings**: the microphone, with a live level meter, the speaker
     and Agnes's volume. A call starts on your system's default
     microphone and speaker until you pick others; your pick switches the
     call at once and this browser remembers it. Browsers that cannot switch
     the sound output, such as Safari, show no speaker choice. The panel opens
     above the bubble; Esc, **‹** or a click elsewhere closes it.
   **Minimize** tucks the bubble into **Talk to Agnes** in the menu,
   which then reads **Call with Agnes** with the call's time (or
   *speaking* while Agnes talks) and a pulsing dot; click it to bring the
   bubble back to where it was, or use the red **End call** button beside it to hang
   up straight away (with the menu folded it shows when you point at the item). On a phone the bubble shrinks to a small round button beside
   the message box instead, with its own **End call** button. The call keeps running and is not muted while
   minimized, and the tab remembers the choice until the call ends.
   To move the bubble, drag it by its dot or its caption: it settles in the
   nearest corner or at the middle of the top or bottom edge, and this browser
   remembers the place for screens of that size. With the dot focused, the
   arrow keys move it in small steps; double-click the dot or the caption to
   put it back. On a phone it does not move.
   While voice mode is on, **Talk to Agnes** in the menu reads **Stop
   voice mode** and ends the call, as ⇧⌘Space does. The sound-wave button in a
   message box shows as pressed and opens the call's transcript; it never
   starts a second call.

If the microphone in use is disconnected during the call, the call moves to
the system default. When no microphone is left, connect one and the call
picks it up, or choose another under **Sound settings**.

Voice mode uses the chat's own tools, permissions and approval level, the
same as when you type. In a conversation with an agent, each call asks its
questions in a side conversation of its own that starts from the end of your
conversation, which keeps spoken answers quick and cheap. Each answer is
posted back into your conversation with the question it answers, so you find it
there and the agent knows about it when you next type. No separate transcript
is written.

### Voice mode on any page

- Voice mode follows you from page to page: moving to another page does not
  end the call.
- Each question carries what you are looking at, for example the artifact you
  have open, so "what matters most here?" works. The question shows it as
  **About** in the conversation. The question still goes to the call's own
  topic, never to the page's topic.
- The bubble is on every page, Settings and Admin included, and stays out of
  the way: it sits just above the page's message box, lined up with it, never
  over a list of conversations, and moves up above a message box or a save
  bar it would cover, wherever you put it. When the call ends, the bubble goes away.
  Reloading or closing the browser tab ends the call.
- While the agent works on a longer question, the voice tells you the steps
  it takes on your data, for example that it is looking in your artifacts,
  and then the answer.
- Ask to see something ("open the Weekly CFO brief") and the page opens on
  your screen while the voice answers. Only pages of this app open this way.

### Turning voice mode on (admins)

Voice mode is off by default. It needs voice calls set up first: the
`voice_calls` switch (an instance setting) and the Gemini key. Then turn on the
`voice_mode` switch (**Voice mode in chat**, an instance setting) in the Voice area of
Instance settings, where the Gemini key is set and tested too.
The change applies at once, without a restart. With the switch off, nobody
sees **Talk to Agnes** in the menu, the shortcut does nothing, and the voice API refuses to start a session. An admin can also
have spoken questions answered with a faster model (an instance setting, for
example `sonnet`) and set how long a question may take (an instance setting,
90 seconds).

### Controlling the screen by voice

In voice mode you can also operate the screen directly, without waiting for the
agent:

- "Go to workflows", "open the inbox": the page opens at once.
- "What's on the screen?": the voice tells you the page and what you can click.
  It also reads the page's text and the last messages of the open
  conversation, including a question waiting for your answer.
- "What does this chart show?": when text is not enough, the voice takes a
  picture of your screen and describes it. The picture goes to the speech
  model only and is not stored. Password and secret fields and the voice bar
  are left out of it, and so are pages from other sites shown inside this one.
- "Click New agent", "open the Runs tab", "go back", "scroll down".
- "Type 'quarterly report' into the search": the words go into the field.
- "Choose Don't remember": a radio option, a checkbox or a switch is found by
  its visible label, and the whole option is highlighted.
- "How many rows are in the absence table?": the table you name is matched
  against the catalog even when you say it loosely. The voice says which table
  it read, or, when two names fit, asks which one you mean.
- "Make a workflow that e-mails the report to Jan": an e-mail address you
  dictate is spelled back letter by letter before it is used; you can say your
  own address or name a colleague from the directory instead. When the
  workflow is saved, the voice tells you what was saved and whether it is on,
  as the app recorded it.

The screen is for showing and moving around. Every change the voice makes
(deleting, switching a workflow on, sharing, adding a group member) goes
through the app directly, as you: during the call it acts with your own
identity and your own permissions, marked as a voice call in the audit log,
and that credential stops working the moment the call ends. Before anything
you did not order yourself, or that cannot be undone, or that approves, sends,
publishes, shares or deletes, the voice tells you what will happen and waits
for your "yes". Changes that cannot be undone, that reach other people or
that only a person may make (deleting or trashing, switching a workflow on or
off, handing over, lending a connection, adding a group member, sharing,
transfers) always wait for your "yes", even when you asked for them yourself.

The voice can also decide what waits for you: an approval card in the
conversation, a workflow approval or a workflow task. It first reads it to
you (what it is, which workflow asked, what it will do) and decides only after
your answer once it has finished reading: "Ano" approves, "Zamítni" rejects,
and "počkej" or "přečti to znovu" decides nothing. If you were
an admin with your admin rights paused when the call started, the call acts
without them, as the web chat does. The call bubble and its buttons are never
clicked by voice. In the car the voice changes and decides nothing and offers
to leave it for later in your Inbox.
Saving a new workflow as a draft, switched off, needs no "yes"; switching it
on does. Saying goodbye never counts as a "yes".

When the agent takes longer, the voice tells you within about 20 seconds that
it does not have the answer yet, and again about every 30 seconds. When you
name a table you cannot read, it tells you which data package holds it and
whether you can add it yourself or need an admin to grant it. Asked where a
setting is, it opens the page and outlines the setting itself, not the menu
entry that leads there.

## Calling from the browser

In the browser a call always goes to Agnes, in voice mode (above): choose
**Talk to Agnes** in the menu or the sound-wave button in any message box.
Other agents are reached by phone.

## Calling by phone

Dial the agent's phone number (ask its owner for it). Agnes recognises
you by the number you call from, so there is nothing to type, which makes it
work hands-free, for example from a car. Before your first phone call,
register your number (below). A call from a number nobody has registered
hears how to register and then ends.

When a phone call ends, its transcript is in your main conversation with the
agent on Agents.

## Calling through the switchboard

Your admin may set up one switchboard number that reaches every agent taking
calls. Every such agent has a four-digit **agent extension** that never
changes. Dial the switchboard; as soon as the line is answered it asks for the
code, and you can type the extension on the keypad right away, even while the
request is still being spoken. If you type nothing, you are asked once more;
if you still type nothing, the call ends.

A code that does not lead to an agent you may call is answered "not found",
whether the agent does not exist, does not take calls, or is not yours. After three wrong codes the call ends, and too many wrong codes in an
hour from your number stop the switchboard answering you for a while.

**Save it as a contact.** An agent's owner sees a dial string such as
`+420 228 000 000,,1234` and an **Add to contacts** button in the agent's
settings. The two commas make your phone wait a few seconds after the call is
answered and then type the extension for you, so calling the agent is one tap.
If your phone does not understand the commas, save the switchboard number and
type the extension yourself after the call is answered.

## Agents that ask for a PIN

An agent's owner can require a personal **phone PIN** from everyone who phones
that agent. Calling it, through the switchboard or its own number, you are
asked to enter your PIN followed by **#** before the agent picks up. Browser
calls never ask for it, because you are already signed in.

Set your PIN on your notification settings under **Phone numbers**, in
**Phone PIN**: four to six digits, then **Set PIN**. **Change PIN** replaces
it and **Remove PIN** deletes it; Agnes stores only a scrambled form of
it, never the digits.

- Without a PIN, a PIN-protected agent tells you to set one and hangs up.
- Three wrong PINs in one call end the call.
- Ten wrong PINs in a day lock your phone access to every PIN-protected agent.
  Set a new PIN on your profile to unlock it.

You can add the PIN to a saved contact after the extension, for example
`+420 228 000 000,,1234,,4826#`. Anyone who can use your phone can then use
it too, so only do this on a phone that is yours alone.

## Registering your phone number

1. Open your notification settings and find **Phone numbers**.
2. Enter your number in international format, starting with `+` and the
   country code, and choose **Verify by call**.
3. Agnes calls that number and, after a short pause, reads a six-digit
   code slowly in your preferred language (English if you have not chosen
   one), digit by digit, three times. Type the code into
   **Verification code** and choose **Confirm** within 10 minutes.

A few rules keep this safe:

- Five wrong codes cancel the verification; request a new call.
- You can request at most three verification calls a day.
- A number belongs to one person. If someone else has already registered it,
  you are told so.
- **Remove** next to a number stops calls from it reaching agents as you at
  once.

## Choosing your language

On the Notifications settings page, the **Language** setting in the
**Phone numbers** section sets the language you want to hear: **Czech**, **English**, or **Not set**.
It is used for the verification call and for calls with agents.

In a call with an agent, the language is chosen in this order:

1. The language the agent's owner set for the agent, if it is not automatic.
2. Your preferred language.
3. Your browser's language for a browser call, or Czech for a call from a
   `+420` number. Otherwise English.

## After the call

The transcript and, a little later, a summary of up to five lines are written
into a conversation with the agent you called: the conversation or topic you
started the call from, or otherwise your main conversation with that agent on
Agents. Send a message there to continue with the agent in text.

## Limits

Your admin sets how long a call may last and how many minutes a day you and
each agent may use. When a call nears its end, the agent says so and then
says goodbye. When too many calls are running, you are told the line is busy;
try again later. When your minutes for today, or the agent's minutes for this
month, are used up, voice mode in the browser says which; a phone call hears
that the line is busy.

Calls also count toward your daily AI budget, the same one your chats use.
Once today's budget is used up, a new call is refused (a phone call hears
why), and a call already running says goodbye after its current answer.
The budget resets at midnight UTC, or earlier if an admin adds a top-up.

## Privacy

- **A call is yours alone.** Only you see that you are on a call, and only
  you get the transcript and the summary. The agent's owner sees how many
  calls the agent had and how many minutes they took, never who called or
  what was said.
- **No audio recording.** Agnes keeps the text of what was said, not
  the sound.
- **Where the audio goes.** Your voice is sent to the speech model your
  instance uses; a phone call also passes through the telephone carrier. In
  voice mode, the text of each answer is sent to the speech model as well, so
  that it can say it.
- **What is logged.** Like other actions, a call leaves an audit record: who
  called which agent, when, how long, and for a phone call the number it came
  from. Each question in voice mode leaves a record too: that it happened and
  how long it took. The content is not in either.

See [Privacy and your data](privacy-and-your-data.md) for how
chats are kept in general.

## A call you did not make

Because a phone call is recognised by its calling number, a call can be made
to look as if it came from your number. Your notification settings lists
**Recent phone calls** from your numbers. If one of them was not you, choose
**I did not make this call**: its transcript and summary are removed from the
conversation they were written to, the rest of that conversation stays, and the
report is recorded for your admin.

## Instructions from an artifact

An agent can follow an artifact instead of its typed instructions, in calls
too. See [Instructions from an artifact](agents.md#instructions-from-an-artifact).

## For agent owners

In the agent's settings, **Voice calls** turns calls on or off for that
agent, picks its voice and language, and sets the phone number that reaches
it. The number has to be one your admin has set up with the telephone
carrier, and one number reaches one agent. The same place shows how many
calls the agent had this month and how many minutes they used.

Once calls are turned on, the same place shows the agent's extension and,
when your admin has set up a switchboard, the dial string with **Copy dial
string** and **Add to contacts**. Share them with the people who should call
the agent. **Ask phone callers for their personal PIN** makes every phone call
to the agent ask for the caller's phone PIN.

From the Agnes CLI, the same settings are:

```bash
agnes agent voice-settings <slug>                        # settings and this month's usage
agnes agent voice-settings <slug> --enabled --language cs --twilio-number +15555550100
agnes agent voice-settings <slug> --disabled
agnes agent voice-settings <slug> --require-pin          # ask phone callers for their PIN
```

## Calls a workflow places

When your admin has turned on workflow phone calls, a workflow can have an agent ring a
person and ask a few questions, after someone approves the exact call. The agent opens by saying it is an AI assistant
calling on behalf of the workflow's owner; it does not record the audio. The
owner finds the transcript in their main conversation with the calling agent, and the call's result links to it. The agent lets the person speak first: it
listens for a few seconds, and if nobody says anything it asks whether they can hear it, then gives its opening, which
ends by asking whether now is a good time. It waits for the answer, and if the person declines it apologises and ends
the call without asking its questions. In Czech it uses the grammatical gender of its voice (for example "asistentka"
for a female voice). The agent needs voice calls turned on in its
settings and a number to ring from: its own phone number, or the number your admin set for phone verification.

## Tips

- Say what you want in the first sentence, as you would on a real call.
- On a speakerphone or a laptop's speakers, use headphones if the agent
  keeps stopping: it may be hearing itself.
- To pick up where a call left off, open its conversation and type.
