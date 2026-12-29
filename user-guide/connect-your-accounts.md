# Connecting your accounts

Connect your own Gmail, calendar, GitHub and other accounts so Agnes can help you with them, using your own account.

Settings › Connections lists the connections your administrator
offers you, such as Gmail, Google Calendar, GitHub, Linear, Slack or Keboola.
When you connect one, Agnes works in that service as you: it sees what
your own account sees there, and nothing more.

## Reports kept ready with your sign-in

A report where each reader sees their own numbers can keep yours ready when you
ask it to (*Keep my numbers ready*, see the Artifacts guide). Agnes then
uses your sign-in each working-day morning to compute them. The list of those
reports is on Reports kept ready with this sign-in, with
**Stop keeping ready** for one and **Stop for all reports**. Disconnecting a connection switches off
every report that uses it and deletes the numbers kept for you.

## Find a connection

Each connection is a card with its logo, its category and a sentence about
what it gives you. Search by name, filter by category, or switch between
**All**, **Connected** and **Needs you**. Cards are sorted by how many people
use them, the most used first; **Display** sorts them by name instead.

**Used by N colleagues** counts the people on this Agnes who have the
connection set up, with a bar comparing it to the others. Names are never
shown. When fewer than three people use a connection, the card says **Be one
of the first to try it** instead of a number, so nobody can be picked out. The
three most used connections carry a **Popular** badge.

A card also says **View only** or **Can make changes**. View only means
Agnes can read but not change anything in that service. Can make changes
means it may also create or update things there when you ask. Both follow
what your administrator enabled.

## Connect

Most connections use your own sign-in: **Connect** on the card sends you to
the service's sign-in page for one click of approval and brings you back.

A connection that needs a pasted token shows **Set up** instead. It opens the
connection's details, where you paste a token you create in that service;
the details list the steps. Your token is encrypted and used only for your
own requests. Admins cannot see it.

Click any card to open its details. They tell you:

- **What Agnes can do** with the connection, based on what your
  administrator enabled, and what it cannot do when the access is view only.
- An example question to try.
- Under **Accounts**, each sign-in you have with its state, with a menu to
  name, test, reconnect or disconnect it, and **Connect** or **Add another
  account**.
- Under **Technical details**, the sign-in method and the connection's
  internal name.

Once connected, **Try it** asks Agnes the example question, in your main
conversation on the Agents page, or in the window beside the page where there is one.

Keboola appears as one card, **Keboola projects**, even when your company uses
several Keboola regions. The card says how many projects you have connected,
and its details list each region, so you connect the ones where you have
projects.

### Use more than one account

Open a connected MCP card and choose **Add another account**. Give the
account a name you can remember, such as `Work` or `Personal`, then sign in
or enter its token. The name is shown exactly as you type it, accents and
capitals included. Two names that differ only in accents, capitals or spaces
(`Osobní` and `osobni`) count as the same name, and Agnes tells you when
one is taken. Your existing account stays connected. When it has no name yet,
Agnes names it after its address, which the dialog shows as, for example, **Gmail is
connected as …**. A Google sign-in records its address from the time you
connect it. For a sign-in made before that, Agnes does not know the
address: choose **Reconnect** in the account's menu first to record it, or name
the account you connected first in the dialog.

You can also ask an agent in a chat, for example “connect my work Gmail”. It
shows a card with the name already filled in; change it if you like, then sign
in from the card. When the sign-in you already have has no name yet, the card
says which address you are signed in with and names that account after it, or,
when the address is not known, asks you to name it, as Settings does. An account added from an agent's
chat is one that agent may use. When you come back from signing in, the chat
tells the agent, so you don't have to. The agent carries on with what it was
doing, and when nothing is left, or the conversation has moved on in the
meantime, it says what it can do for you with the new account.

For OAuth sign-ins, check that you have selected the intended account at the
provider. When reconnecting, Agnes asks you to confirm because the
provider may not supply a verified account identity.

Every connection with an account is listed the same way, by name, with its
address when the provider shares it. A sign-in from before accounts existed
appears as **Your <tool> account**; **Name it** in its menu gives it a name
without signing in again. From the menu of an account you can rename it, test
the connection, reconnect it or replace its token, or disconnect it. An
account whose sign-in expired says **Sign-in expired** and offers
**Reconnect**. When only some of a tool's accounts expired, the tool still
works with the others: Settings › Connections and Plugins list it with a count
such as **1 of 2 accounts expired** and **Reconnect**, not as a tool that
stopped working. Disconnecting one account
leaves the others connected. The tools your administrator enabled apply to the
entire connector.

With one account, Agnes uses it. With several, no account is the
default: the agent picks one by its name on every call, so mention it in chat,
for example “find this message in my work Slack account.” When it is unclear
which one you mean, the agent asks you. Which of your accounts an agent may use
is set under **Works with** in the agent's panel. Multiple accounts are
available on PostgreSQL-backed instances.

### Stripe

Choose **Connect** and sign in to Stripe. On Stripe's consent page, select
the accounts or sandboxes you want to make available and their permissions.
For testing, select only a sandbox. The connection uses your own Stripe
account and the tools your administrator enabled in Agnes.

You can ask about customers, subscriptions, invoices and payments. Some
analytics tools need additional Stripe access. If your administrator offers
a token connection instead, it requires a Stripe **Agent API key**; this is
a separate alternative to signing in with OAuth.

To withdraw Stripe's authorization as well as disconnecting in Agnes,
revoke the connection under **OAuth sessions** in your Stripe user settings.

### Intercom

Your administrator must have the connection's callback URL approved by
Intercom before you can sign in. Choose **Intercom (US)** for a US workspace
or **Intercom (EU)** for an EU workspace. These catalog choices connect to
the corresponding regional server. AU workspaces are not supported.

Choose **Connect** and check that the consent page names the application you
expect and returns to your Agnes instance. Intercom then asks you to
authorize its MCP server. The tools can read conversations, contacts,
companies and articles. With write access, they can add internal notes and
create or update articles. Adding a note can reopen a snoozed conversation.

Fin Operator is a separate capability: sending it messages consumes Operator
credits. Its availability depends on your Intercom workspace and permissions.

### Slack

Paste a Slack message link into chat and ask what the message says. You can
also ask to find a message by keywords. A personal Slack connection uses your
account and workspace permissions. If your administrator has enabled
Slack replies, ask Agnes to reply in the thread. Check the destination and
message on the approval card and confirm each reply before Agnes sends it.

If Slack rejects your sign-in, open the Slack connection and reconnect or
replace your token. If Slack says the connection lacks a permission, ask your
administrator to check which Slack permissions the connection has.

## Sign-in states

A connection is in one of three states:

- **Connected:** Agnes can use it. The card carries a green
  **Connected** mark and no button; click it to open its details.
- **Sign in needed:** you have not connected it yet. The card carries no mark;
  its **Connect** or **Set up** button is the way in.
- **Sign-in expired:** your connection expired or was withdrawn. The card is
  marked and listed under **Needs you**; click **Reconnect**.

**Needs you** lists only connections waiting on you, which are those with an
expired sign-in.

## Notes on a card

Two notes can appear on a card. Neither is something you can fix yourself, so
they are not listed under **Needs you**:

- **Setup incomplete:** you are connected, but your administrator has not
  enabled anything Agnes may do with the connection yet. Ask your
  administrator.
- **No longer available to you:** you still have a connection, but it is no
  longer offered to you. You can remove it from its details.

## When a service limits its calls

A service can limit how many calls it accepts, for example a daily quota.
When it answers that it is limiting calls, a tool says the source "is
rate-limiting calls". If the service said when to try again, the tool names
that time, and until then Agnes answers from that limit without calling
the service. If it gave no time, the tool says so: the limit may be a daily
quota shared by everyone on your instance, and trying again may not help until
it resets. Agnes then waits a minute before it calls the service again,
which doesn't mean the limit is over by then. The wait applies to the sign-in
that hit the limit: on a connection with your own sign-in, other people are not
held back; on a connection everyone shares, everyone waits. If it keeps
happening, ask your administrator to check the service's usage limits.

## Disconnect

Open the connection's details. A connection that uses your own sign-in shows
**Disconnect**; a connection with a pasted token shows **Remove**.
Agnes stops using it and deletes it. To withdraw access completely, also
remove it in the service itself, for example in your Google or GitHub account
settings.
