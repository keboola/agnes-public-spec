# Calling an agent

Talk to an agent out loud, in the browser or by dialling its phone number, and find the transcript among your conversations afterwards.

## What it is

You can talk to an agent the way you would call a colleague, by dialling the
phone number the agent's owner gave it. In the browser you talk to
Agnes by voice control (a separate feature, below). The agent picks up, says that it is an AI
assistant, and holds a spoken conversation in Czech or English. When you hang
up, the transcript and a short summary appear among your conversations, and you can
carry on in text from there.

In a call the agent speaks with the same instructions it follows in chat, but
it cannot look anything up. To ask about data, artifacts, people or access
out loud, use voice control, when your admin has turned it on.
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

## Voice control is separate

Talking to Agnes in the browser and having it work the screen for you is
voice control, a separate feature with its own
switch. Calls (this page) are calls to and from agents, from the browser and
by phone.

## Calling from the browser

In the browser you talk to Agnes with voice control: choose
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
month, are used up, the browser says which; a phone call hears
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
  voice control, the text of each answer is sent to the speech model as well, so
  that it can say it.
- **What is logged.** Like other actions, a call leaves an audit record: who
  called which agent, when, how long, and for a phone call the number it came
  from. Each question in voice control leaves a record too: that it happened and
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
