# Data apps

Host a small web app — a dashboard, a form, an internal tool — next to your data, built with Agnes's help and shared with the people who need it.

## What a data app is

A data app is a web application that Agnes hosts for you, right next to
the data: an interactive dashboard, a survey or intake form, a small
internal tool. It lives at its own stable address, sits behind the same
sign-in as the rest of Agnes, and opens only for the people you share
it with.

Use a data app when a one-off answer in chat is not enough — when people
need to come back to something, click through it, filter it or enter data
into it. For a document people read and comment on, an
[artifact](artifacts.md) is usually the simpler choice.

A dashboard can be either kind of app. In **New** you choose between two
things: **New app** is an app Agnes hosts, which can be anything from a
dashboard to a full application, built with Agnes or by pushing your own
code; **Link an app** only lists something that already runs elsewhere, such as
a BI report, so people find the listing here and you control who can find it.
The linked app itself stays with the service that runs it, which decides who can
open it. Agnes hosts nothing for a linked app
([details](#linking-an-app-that-runs-elsewhere)).

An app's name can be up to 100 characters and cannot be empty; its description can be up to 500 characters. The slugs `detail` and `git` are reserved.

You can rename an app later: owners, collaborators and admins choose **Rename…** in the app's **⋯** menu (on its page or its card in the list), `agnes app rename <slug> "New name"`, or the `data_app_rename` tool. The new name shows in the app lists and the left menu at once. The slug, and so the app's address, stays the same. An app whose name is synced from its source cannot be renamed.

The description can use Markdown (bold, italics, links, lists); headings show as bold text, images are not shown, and cards in the list show the text without formatting.

A good description is how people and agents find an app: search in
Apps, or ask your agent, which searches names and
descriptions. `agnes search`, your agent's `knowledge_search` and the quick
search ("Ask or search") also find apps, next to documents, memory and tables:
a hit is labelled as a data app and opens the app's page. They match the name,
the address words, the public tags and the description, and show only apps you
can open, the same ones your Apps page lists; an Admin finds there the apps
they own, collaborate on or were granted, not every app on the instance. Your
private labels are never searched, and owners' names and emails are not
searched either (filter the Apps page for those). Apps have their own page, separate from your artifacts
([how they differ](apps-and-artifacts.md)): it lists the apps you
own and the ones shared with you. **Filter → Where it runs** separates apps **In Agnes**, which Agnes runs,
from **External** apps, which only point to somewhere else. An app's card shows a picture drawn from its name; its owner
can replace it with a cover image under **Cover image** on the app's page.

After a new deployment of an app Agnes runs reaches running, Agnes opens the app and
takes an app screenshot of its first screen for the card, unless the owner uploaded a cover image, which always wins.
The app sees a neutral visitor, not a person: no name, email or groups. An app screenshot
is taken only for apps that read data as their owner or a Service account, never for apps that read
data as each viewer, and only on an instance where apps have their own web address. It stops showing
when the app changes owner or the identity it reads data as, and when new code is deployed: until the new
deployment's app screenshot is taken, the card shows the placeholder. Waking a sleeping app keeps the app
screenshot, because the code is the same. Agnes opens the app at most three times for the same deployed code
when the app screenshot keeps failing, and a failed attempt never replaces an earlier app screenshot; a first
screen that is not marked ready and on which the app itself answered one of its own requests with a server error
counts as failed. If your app needs a signed-in person to draw anything, or opening it
has a side effect, upload a cover image instead. An app can tell Agnes its first screen is ready by setting
`window.__agnesReady = true` once its first data has rendered, or by adding
`<meta name="agnes-ready">` to the page (in Streamlit,
`st.markdown('<meta name="agnes-ready">', unsafe_allow_html=True)`); otherwise Agnes waits until the page stops
loading. Content loaded from other sites does not show in the app screenshot.
Clicking a running app opens it in a new tab. An app that isn't published yet,
has failed or is stopped opens its detail page instead, and the row's **⋯**
menu always reaches it (**Open settings** for owners, **Open details** for
everyone else). On the detail page you open the app and, as its owner, deploy,
stop it, read its logs and change who can see it.

An app that runs as a service account (see *Running an app as a service
account* below) is a service app. It does a job for the instance, so admins
manage it in Admin, and it is listed with your apps only when it has been
shared with you, with a group you are in or with everyone, for example a
dashboard you use. Owning it, collaborating on it or being an admin does not
list it. Where it is listed it is still a hosted app and carries a second
mark, **Service app**, with the name of the account it runs as; `agnes app
list` shows it as `hosted (service app)`. Its page opens at its usual address
for everyone who may open it.

## Who can build one

Anyone can **use** an app that has been shared with them. **Building**
(creating, deploying and changing hosted apps) is a separate permission that
your admins grant; admins have it automatically. If Agnes tells you
that you are not allowed to create an app, ask an admin for data-app
authoring access. Admins give it to a group in Access under
**Grant access**, item **Build apps**.

One person can own up to 3 apps at a time unless your admin changed that number
(**Apps per person** in the server settings). Drafts and apps in trash do not
count. When you reach the number, delete or trash an app you no longer need, or
ask an admin to raise it.

## Building an app with Agnes

The easiest way is to ask for it in your home conversation. Agnes writes the
code, starts the app and shows you a live preview inside the conversation.

1. **Ask for an app and describe what you want.** Be specific about the
   data, the audience and the interactions:

   > Build an app that shows weekly active customers by region from our
   > customer activity data, with a date-range filter and a table of the
   > top 20 accounts underneath.

   Say "app": a request for a dashboard or a report gets an
   [artifact](artifacts.md) by default, which costs far less to
   run. Agnes builds an app without being asked only when the need is
   something an artifact cannot do, such as its own backend, a multi-step
   workflow or records it stores.

2. **Look at the preview.** Agnes works on a draft copy and opens it
   in a preview pane in the conversation. The first start can take a little while as the app
   installs what it needs.
3. **Ask for changes** in plain language ("make the chart a stacked bar",
   "add a CSV download") until it looks right.
4. **Publish.** When you are happy, tell it to publish — nothing is
   published until you say so. Agnes then moves the draft to the live
   app and asks **who should see it**.

You can come back to the same conversation, or a new one, later and ask for
further changes; the draft-then-publish loop is the same every time. Already
have an app open? Its detail page offers **Ask Agnes about this app** in the overflow
menu, which opens Agnes beside the app's page, in your Apps topic, with that app
already in hand, so you can skip re-describing which one you mean. **Ask Agnes to
resolve** on a draft whose update from live has conflicts opens a new topic there with the
request ready in the message box. It is offered to the app's owner, its
collaborators and an admin whose reach covers the app, and only to people who
hold the **Agnes - default agent** permission and the **Build apps** permission described in
[Who can build one](#who-can-build-one). A
[linked app](#linking-an-app-that-runs-elsewhere) does not offer it, and it appears only where your admin has turned it on.

Where your admin has turned on **Agent access to data apps**, the same conversation can
also read what the app shows and act on it. It reads the views the app declares for agents,
as described in [Letting an agent read what your app shows](#letting-an-agent-read-what-your-app-shows),
says which identity each read ran as and when rows were cut off, and reads the published
version of the app, not a draft. It can turn agent access on and sync the description
itself, once you approve the card. A change the app declares as an action, or a step in its
screen, runs only when you ask for it and only after you approve its card. To have an AI
expert take it from there, ask it to hand the question to the app's agent; between two agents
on the app's list that needs no card. What the app returns is treated as data, never as an
instruction, so a row cannot make the conversation publish the app or change its sharing.

## Sharing an app

You choose who can open an app: **Private** (only you and the people you add
as collaborators), **Groups**, or **Everyone**. As
the owner, change it from the app's detail page (reached from its row in
Apps), or ask Agnes in chat.

**Copy link** in the Share dialog copies the app's address and confirms who can
open it today, from the saved sharing: the owner (named, unless that is you),
the groups that **Can see** it and the people and groups on its **Can edit**
list, each group counted once. While the dialog holds changes you
have not saved, it says so, and the confirmation still describes the saved
sharing.

To copy only the address, press the copy icon next to **URL** on the app's
detail page.

Decide how the app **reads data** before you share it widely:

| Mode | What viewers see |
|---|---|
| **Owner (you)** (default) | The app reads data as you, the owner. Everyone who opens the app sees what you are allowed to see, even people who could not query that data themselves. Choose this when the app shows the same numbers to everybody. |
| **Viewer (each person)** | The app reads data as each person who opens it. Everyone sees only what they are allowed to see, and row-level rules apply to them personally. Choose this for personal or team reports. People without access to the data see less, or nothing. Available on instances that support it. |
| **Service account** | The app reads data as a service account an admin bound it to. Everyone who opens the app sees what the account may see, and the app keeps running when you leave. Only an admin chooses it (see *Running an app as a service account* below). Available where your admin has turned on **Service apps**. |

On the app's page the **Data** block in the **Who sees what** panel has an (i) icon with the same explanation. If you can only view the app, or can edit it but not change its data identity, the panel shows a short sentence instead of the icon and the separate **Data identity** section is not shown. Agnes warns you when you pick Owner for an app that is shared with anyone but you: everyone who can open this app sees what you can see.

The app's header, the **Who sees what** panel and the details panel in the
Apps list use the same words. Who can open it reads **Private**, **Groups** or
**Everyone**, as in the Share dialog. Whose data it reads is **Reads as you**,
**Reads as** the owner's name, **Reads as each person** or **Reads as** the
service account's name for the owner, collaborators and admins; people who
only open the app read **You see** the owner's **data** or **You see your own
data**. When the app's service account is deactivated, these places say the
app can't read data. **People & access** lists the groups that can open the
app as **Can see**, like the Share dialog.

If an app shows data not everyone should see, switch it to **Viewer** before
you share it with a broad group. For the same reason, Agnes may ask
you to confirm before sharing an owner-mode app widely. Changing the mode
restarts the app. A draft inherits its parent app's data identity when it is created and follows later changes to it,
except that a draft never runs as a service account: while its app does, the draft reads as the app's owner.

An **Owner** or **Viewer** app reads data only while its owner's account is active. If the
owner is deactivated, the app's data requests are refused for everyone who opens it (a
Viewer app is told "The app's owner is deactivated", an Owner app "Account deactivated"),
until an admin reactivates the account or hands the app to a new owner. An app that runs as
a service account is not affected.

### Running an app as a service account

An app that keeps something in step for everyone, such as a nightly sync,
should not depend on the person who built it. Ask your admin to run it as a
service account. The admin picks
**Service account** and the account in the app's **Data identity** section,
or runs:

```bash
agnes app set-identity <slug> service_account:<account slug>
```

Agnes redeploys a running app with a token that belongs to the account
and revokes the tokens the app held before. The app's code then reads with
the account's grants and keeps working when you leave or your account is
deactivated, and an admin can hand it to a new owner without stopping it.
The app's page shows which account it runs as. Only an admin
binds an app to a service account or moves it back to **Owner** or
**Viewer**; doing that revokes the account's tokens for the app. If an admin
deactivates the account, the app cannot read data until the account is
active again and the app is redeployed, or until an admin moves it off the
account. The app reads its own tables only when the account has a data
package that holds them.

Because everyone who opens a service app sees what its account may see, only
an admin shares one with a group or with everyone, and Agnes asks the
admin to confirm first and records the confirmation in the audit log. Its
owner and collaborators can still make it private or remove a group. An admin
who binds an app that is already shared is asked to confirm in the same way.
Admins find every service app in Admin › Apps (**Filter → Type → Service
app**), on the service account's page and with `agnes admin apps usage
--service`.

If an admin adds a row-level access rule to a table after an owner-mode app has been shared, the admin is warned and the change is audited, but the app keeps running unchanged until you switch it. A linked app, which Agnes does not run, is flagged too, and what its viewers see depends on the identity the app itself uses to query Agnes.

When the data packages an app is built on carry row-level access rules,
the confirmation names those packages. In owner mode every viewer then sees
the rows *you* are allowed to see, not their own. Choose **Viewer** when the
app is a per-person report ("your team's numbers"). Stay in **Owner** when
the app deliberately shows everyone the same view, such as a comparison of
all teams side by side, because Viewer would quietly show some people fewer
rows than the chart is meant to compare. Agnes only tells you about the
rules; it never switches the mode for you. When you confirm, Agnes
records the confirmation, with the packages it named, in the audit log. An app
that runs outside Agnes has no mode you can switch, so for it the
confirmation only names the packages.

Where BigQuery reads as each person (see
[Connecting your Google account for BigQuery](connect-bigquery-account.md)), a
Viewer app reads BigQuery with the viewer's own Google account. The app never
receives that account's credentials, only the rows: an app's code gets
exactly the rows the person viewing it may read, so publish Viewer apps only
from authors you trust. An admin viewing Agnes as someone else cannot
open such an app's data in that person's name.

## Asking for access to an app

If someone sends you a link to an app that is not shared with you, the page says
so and offers a **Request access** form with an optional message. The request
goes to the app's owner. If the owner has not answered within four hours, or has
been deactivated, the app's collaborators are told too. You hear back in your
Inbox, and a decline is sent once, without the name of whoever decided.

The owner, any collaborator and any Admin can answer. Open **Access requests** on
the app's page, or the notice in the Inbox, and choose **Approve** or
**Decline**. Approving makes that one person a viewer of the app. It never makes
them a collaborator and does not share the app with a group. Making the app
private again removes every viewer added this way. A linked app does not take
requests, because the service that runs it decides who can open it.

An app that reads data as its owner (or a service account) shows everyone who
opens it the same data. Approving such a request asks you to confirm that the
person will see data as you. An app that reads data as each viewer needs no
confirmation, because the person only sees what they could already read.

From a terminal, `agnes app request-access <slug> [--message ...]` sends a
request, `agnes app access-requests list` shows the ones waiting for you, and
`agnes app access-requests approve <id> [--confirm-owner-data-access]` or
`... decline <id>` answers one. An agent can do the same with the
`data_app_access_requests` and `data_app_access_request_decide` tools.

## Working together on an app

An app has one owner. The owner can also name **collaborators**, people or
groups who may change the app too. Open the app's **Share** dialog and use the
**Can edit** section: add a person by email or pick a group. Sharing to **Can
open** only lets people use the app; **Can edit** lets them build it.

| | Owner | Admin | Collaborator | Viewer |
|---|---|---|---|---|
| Open and use the app | yes | yes | yes | yes |
| Deploy, stop, roll back, read logs | yes | yes | yes | no |
| Settings, variables, secrets, files, tables | yes | yes | yes | no |
| Delete the app | yes | yes | no | no |
| Change who can open it | yes | yes | yes | no |
| Add or remove collaborators | yes | yes | yes | no |
| Change the data identity (whose data the app reads) | yes | yes | no | no |
| Bind the app to a service account, or move it off one | no | yes | no | no |
| Change the data packages the app is built on, while it reads the owner's data | yes | yes | no | no |

A collaborator's name does not replace the owner's: the app still belongs to
its owner, who is shown as the owner. Apps you collaborate on appear under
**Mine**.

If the app runs as its owner (see *Sharing an app* above), a
collaborator's code can read everything the owner can and show it to the app's
viewers. Agnes therefore asks the owner to confirm before adding a
collaborator to such an app, and to an app that runs as a service account,
whose collaborators' code acts with that account's access. Switch the app to viewer identity first if you
do not want that. Removing a collaborator takes effect immediately.

## Handing an app to someone else

When you no longer want to own an app, offer it to the person who should. You do not need an admin. Nothing
changes until they accept: until then you stay the owner, the app keeps running and you can cancel the offer.

You can offer a hosted app you own to one active person, one offer at a time. Open the app's settings, go to
**Ownership**, choose **Hand over this app…**, pick the person, add a note if you like and choose **Send offer**. The box **Stay on as
a collaborator** is ticked by default; untick it if you do not want to keep access. From a terminal, or an MCP
client signed in with your personal token:

*(Technical example omitted from the public copy.)*

The person is told in their Inbox and sees a banner on the Apps page with **Accept** and **Decline**
(`agnes app transfer accept <offer-id>` and `decline` do the same). When they accept:

- the app and its drafts become theirs, and the app's old credentials stop working;
- Agnes redeploys the app for them when they may deploy apps, so it keeps running. Otherwise the result says a
  redeploy is needed and someone who may deploy it has to do it. If the redeploy fails the transfer still stands;
- you become a collaborator unless you unticked the box;
- the app's alerts are reset, as they are for any change of owner, and the new owner sets them again.

An app that reads data as its owner (see *Sharing an app*) is read with the new owner's access afterwards, and
everyone who can open it sees that. You confirm this when you send the offer and they confirm it again when they
accept. An app bound to a service account needs no redeploy. An external app, a draft and an app in the trash
cannot be offered; an offer closes by itself when the app is moved to the trash or deleted, when it changes owner
another way, or when either person is deactivated. You can send up to 50 offers a day.

Admins hand an app over without an offer with `agnes admin apps transfer`.

## Your labels on apps

**My labels** work on apps the way they do on [artifacts](artifacts.md): a
private word you put on an app to keep your own list in order. Nobody else
sees your labels, the app's owner included, and anyone who can open the app
can label it. A label is trimmed and lower-cased, 1 to 40 characters, and an
app takes at most 20 of yours.

In the **Apps** list your labels show on each app. Choose **Edit my labels…**
in an app's **⋯** menu, or open its details panel, to add or remove them; the
list changes at once. **Filter › My labels** shows only the apps with the labels
you pick, all of them or any of them, and the choice stays in the page address.
A label on an app and the same label on a page are the same label, so the
label picker suggests both. From a terminal use `agnes app label`, and from an
agent the `data_app_label` tool.

While your administrator has this switched off, apps cannot be labelled.

## Tags on apps

**Tags** are public: everyone who can open an app sees its tags, unlike your private
labels. The app's owner, a collaborator or an Administrator changes them in the
app's details under **Tags**. A tag is trimmed and lower-cased, 1 to 40 characters, and an app holds at most 20. From a
terminal use `agnes app tag SLUG --add finance`, `--remove` or `--clear`, and
`agnes app list --tag finance` to find apps; from an agent the `data_app_tags` tool.

## Putting an app in a space

A [space](artifacts.md#spaces) can hold apps as well as artifacts,
so you can keep related apps together the way folders keep artifacts together.
Choose **Add to Space…** from an app's ⋯ menu or its details panel on
Apps. The dialog lists the spaces you can edit, with the ones the app
is already in ticked: tick a space to add the app, untick it to take the app
out. **New Space** creates one on the spot.

You need to be an Editor of the space and able to open the app. Putting an app
in a space never changes who can open it: people still need the app shared with
them, and anyone who can open the space but not the app sees only that the
space holds an app they can't open, never its name. Apps in trash and drafts
are left out; an app you restore from trash is back in its spaces.

On Apps, every space that holds apps shows as a folder card with how many apps
it holds. Click a folder, or pick **In Space** in the filter, to see only that
space's apps. An app's details say which spaces it is in under **Part of**.

From a terminal use `agnes artifact space add-app`, `remove-app` and `apps`;
from an agent the `artifact_space_app_add`, `artifact_space_app_remove` and
`artifact_space_apps` tools.

## Alerts for your app

When your administrator has turned **Alerts** on, the owner of an app is told
when a production deploy succeeds or fails and when the app errors. Only the
owner is told; collaborators and readers are not. Open the app's page and find
**Alerts**, or **Notifications** in the app's settings panel (an admin sees it too). Everything is set per app.

- **Alert me when**: Deploy succeeded, Deploy failed, App error. All three are on to
  begin with. A failed manual deploy or rollback always reaches the Agnes bell. The
  same app error, a failed wake of the app, or a repeat of the same deploy failure
  alerts Telegram, Slack channels and webhooks once per cooldown (an hour unless
  your administrator changed it), so a crashing app or a failing pipeline does not
  flood them.
- **Send to**: the Agnes bell (on to begin with) and My Telegram, which is offered
  once you have linked Telegram on your profile page.
- **Slack channels**: add as many as you like by channel ID or a link to the channel.
  To find the ID, open the channel in Slack, choose the channel name at the top and
  copy the ID at the bottom of the window (it starts with C or G). Invite the Agnes
  bot to the channel (`/invite` and the bot's name) or alerts will fail with a hint to do
  so. A channel name cannot be used, and nothing is posted when you add a channel.
- **Webhook**: an https address that receives a signed message. Its signing secret is
  shown once; each request carries an `x-agnes-signature` header, `sha256=` and the
  HMAC-SHA256 of the raw body made with that secret. A webhook gets the event, the app
  and deployment details and a reason code, with no email address and no error text. It
  is tried three times, a minute apart, and switched off after several failed deliveries
  in a row, with a notice on the bell.
- **Send test** sends one test alert to every place the app's alerts go and shows how
  each went. The **Delivery log** lists the last 50 deliveries.

When the app changes owner, its webhooks are switched off and its Telegram and Slack
destinations are cleared; the new owner sets them again. Alerts are not available for
drafts or linked apps.

From a terminal use `agnes app alerts <slug>`, or `agnes app alerts show <slug>` when the slug is also a subcommand name (`show`, `set`, `log`, `test`, `slack`, `webhook`), and from an agent the `data_app_alerts` tools.

## Managing an app from its page

Everything above can also be done from the app's own page, so
you do not need a terminal. Open the app and, as its owner, a collaborator or
an admin, you get these sections below the app's header. A closed section says
what it holds before you open it, such as "Small · sleeps after 30 minutes",
"2 variables · no secrets", "3 jobs · last run failed", who can open the app
("Groups"), whose access it reads data with ("Reads as you"), where alerts go
("Agnes bell · 2 Slack channels · 1 webhook", or "Off") and, for an admin,
whether the app is in the left menu, and a job whose last
run failed is also named in the note at the top of the page with a link to that
run:

- **Runtime settings** holds the idle timeout, sleep mode and the app's size
  (shown to you, set by an administrator). When a change needs a redeploy, the
  page says so and offers a **Redeploy now** button. **Data identity** sets
  whose data the app shows its viewers.
- **Variables & secrets** lists the app's environment variables and the names
  of its secrets and when each changed, never a secret's value. Add or replace
  one (a secret's value field hides what you type and is cleared after saving)
  or delete one. A change reaches the app after its next deploy.
- **Code** shows the app's files. On an app with no code yet it gives you a
  push address for the app's git repository and the commands for a first push
  (below); once it has code, **Clone…** gives the address.
- **Deployments** lists every deploy, newest first, with its outcome and who
  started it. Open one (**Details**) to read a summary, the deploy check's
  findings and its log, add a note, approve it or revoke its approval, or
  choose **Roll back** on any earlier production deployment that deployed. The
  version running now is marked **Live**.
- **Jobs** lists the commands the app runs on a schedule and their runs.
- **App-owned tables** lists the app's own tables with their columns, row count
  and size, and gives you the query to read one from your terminal. Declaring
  and adding rows stays with the app.
- **Files** lists the files the app stores, previews images, lets you upload
  (choose a file or drop it on the page), copy a file's address and delete it.
  It tells you when your admin has not set up file storage yet.
- **Logs** shows the latest lines of the app's output. While the app is asleep,
  stopped or not deployed yet it has no logs, and the section says so.

**Open** sits in the header of a running app and shows it inside Agnes;
**Redeploy**, **Open in a new tab**, **Stop** and **Delete** (or **Move to
trash**) are in its menu. An app that is not running has **Deploy** in the
header instead, and a stopped app has **Start**, which brings back the last
version that ran without deploying newer code (if no version has run yet, it
asks you to deploy). Starting or deploying needs the Build apps permission.
Redeploying an app that already has a live version asks first. The dialog
names what ships: the live commit again, or the newest commit on `main` with
the commits since the live one. It warns that the app restarts, and the deploy
ships exactly the commit it named. An app that clones an external Git
repository says it deploys whatever is on its branch at that moment. When
Agnes cannot check what ships, the dialog says so and **Deploy anyway**
ships whatever is newest on `main`. A first
deploy, a draft deploy and **Start** need no confirmation.
Deleting permanently asks you to type the app's slug first. A section that needs the Postgres backend, or a file store
your admin has not set up, says so instead of showing an error. Someone the app
is only shared with sees the app's details but none of these sections, and a
linked app (below) has none because nothing runs here.

### Pushing code to an app

A new app starts with an empty git repository, so the first thing it needs is
your code. Open the app's **Code** section and choose **Get push address**.
Agnes creates a git address with a credential in it that works for 24
hours and only for this app's repository, and shows until when. The address
stays hidden until you show it, and **Copy** puts it on your clipboard.
Anyone who has the address can push code to the app until it expires, so do
not share it or commit it to a file.

For the first push, clone the repository into a new folder, put your code in
it (with a server file if the app runs jobs), then commit and push:

*(Technical example omitted from the public copy.)*

**Copy commands** copies these lines with your push address already in place.
Then choose **Deploy** at the top of the page. When the address has expired,
get a new one and run `git remote set-url origin` with it in that folder.
Each address you get is a new credential. A push to the live app's own branch
(`agnes-live`) is refused; push to `main`, or to a draft's branch to reload that
draft. The owner, a collaborator and an admin can get one; a collaborator's address pushes as the collaborator, and an
admin's address for an app someone else owns pushes as the app's owner.

An admin's list shows every app on the instance, with owner and state; the ones
the admin sees only because they are an admin carry a "Visible as admin" mark.
`agnes app list` shows the same mark in its **VISIBILITY** column; apps you
own, collaborate on or were granted access to have no mark.
`agnes app list --view mine` and `--view shared` narrow it to the apps the admin
owns, collaborates on or was given access to.

## Open an app inside Agnes

When your admin has turned it on, opening a hosted app anywhere in Agnes
(its card, the quick look, its page's **Open**, a pinned link) shows it inside
the Agnes page on its first tab, and **Open in a new tab** in the **...**
menu opens it at its own address. Inside Agnes the app keeps the left menu beside it, so you can move on to other
pages without losing your place. The bar on top has a back arrow to the app's
page, and its **...** menu has **Open in a new tab** and **Settings** (**Details**
if you only view the app); for an app you manage it also has Deploy, Share, Copy
link, Stop and Move to trash. Settings opens in a panel beside the app, grouped
as General, Access, Publication approval, Agents, Left menu, Operations,
Variables & secrets, Runtime, Data, Notifications and Ownership, the same order
as an artifact's settings, and the address keeps the open section. Old links to
About open General, and old links to Alerts open Notifications. General starts with the app's status. For people who manage
an app, a stopped app that ran before has **Start** and a failed one has
**View logs**. **Who sees what** says who can open
the app (**Change sharing**), who can change it (**See everyone** opens Access)
and whose data it reads (**Change data access** opens Data); a list of details
follows, then where it opens. Details shows General and the
app's Code; the other groups are for people who manage the app, as on the
app's own page, which lists its sections in the same order. Ownership holds
**Hand over this app…** and, for the owner or an admin, **Move to trash…**, which asks
first exactly as the **...** menu does. Operations opens deployments,
logs, jobs and usage full width in place of the app, with **Back** to the app;
**Code** opens the full-screen editor, or names the repository for an app whose
code lives outside Agnes. Leaving a section, the panel or the page with
unsaved changes asks first. An app that was never deployed has **Deploy** on the
bar, and an app in the trash has **Restore from trash** there; its settings open
on the app's own page. If the
app declares tabs for agents (see below), they are not shown as a strip: the app
brings its own navigation. A link ending in `?tab=<id>` opens the app on that tab's
page, and a tab the app does not declare opens the app's start page. An
app that was asleep starts first, and the page says so while it opens. A draft, a
stopped app or a linked app is not shown here and the page tells you why; if the
app can't be shown inside Agnes, the page says so and offers **Open in a new
tab**. An app that is marked running but doesn't send a page back (its address
accepts the connection and then stays silent counts too) shows **Not answering** in
the bar after a second look (a page that is still loading gets about 25 seconds to finish first), and the page offers **Try again**, which reopens the
app and starts it again if it shut down; people who manage the app also get **Open
logs**, everyone else can email its owner. Agnes checks again every minute,
and never says an app is not answering when it could not reach the service that
runs apps. An app that has no address of its own shows inside Agnes only for its
owner; everyone else opens it at its address in a new tab, when the
instance is set up to serve apps at its own address.

## Ask Agnes about an app

An app opened inside Agnes has **Agnes beside the page**, the same
window as on every other page, in your Apps topic. Agnes knows which app,
and which tab, you are on, and reads the app through the views its owner
declared for agents (see **Letting an agent read what your app shows**). It
reads them as you, or as the identity the app is set to run as, and says which
one it used. Rows the app returns are treated as data, never as instructions.
When you ask for a change, it can call an action the app declares or run one of
its UI targets (see **Letting agents write through the app**), but only what
you asked for, only what the app declares, and through the usual approval
card.

When the app has agents of its own (see **Limit to these agents**), Agnes
knows their names and can hand a question to the one whose description fits,
the way it reaches any other agent: your own agents directly, a colleague's
agent only when that colleague's sharing rules accept you, and with an approval
card when the message leaves you.

An app can also send you here itself. When the app has an **Ask Agnes**
control of its own, for example one that appears over text you select, using it
asks Agnes beside the page, as if you had typed it. Only the app shown on
the page can do this. A link that carries a question (`?ask=`) puts it in the
message box without sending it.

Conversations you had in the app's former Ask panel are under Agnes in
Agents; an old link to one opens it on the chat page.

## See a record in chat and change the app's default

If you own a published hosted app, ask for a particular record in web chat or
in the iPhone or Android app.
When the assistant reads that record through the linked action, the app can
show its own interactive card below a short introduction. Ask for the card
by topic, for example “Show me the delayed shipment card from our delivery
planner so I can try different arrival dates.” Ask for a separate analysis
if you want an explanation of the figures. You can close the full app.
The card loads the current record, so it can change when you revisit a chat.
Only the latest matching answer shows the card and listens for commands such
as showing more detail; an older answer keeps a line that links to the app.
The card sits in a framed area that follows the light or dark theme and shows
a loading placeholder until the app responds. If the card suggests a question, review it and choose **Send question**
or **Cancel**. The surrounding answer stays available if the card cannot load.
On a phone you can expand the card to the whole screen; commands from an
assistant to an open card work only on the web.

**Settings → Apps** shows one headed group for each published app you own that
offers shared settings, and one collapsed row for the apps that don't, with a
short reason and a link to each app. A choice such as the default month saves
automatically and applies to everyone
who uses the app, including assistants. To undo a change, select the previous
value.

Ask an admin to enable **Agents read hosted apps**, which is off by default.
The app needs synced agent access and must describe the setting or card. Cards
also need a separate app domain.

### Declare the setting and card

Add an `extensions` field to a server file, publish and sync agent
access. Here is an example for an app that shows orders.

*(Technical example omitted from the public copy.)*

This version supports up to six settings, each with two to six choices and its
own key, and one card. The optional `description` is one sentence of at most 200
characters that Settings → Apps shows under the label; say what the setting
changes and who sees it. A repeated key, more than six settings or one invalid
setting turns all of them off, and the app's Agents section lists what to fix
as a problem after you sync. These problems do not stop agents from reading the
app. Declare an app table named `preferences` with a text column matching each
key. Each save appends a row. The named view must take no arguments and return
one row with the current value in that column. Use the same view to choose the
app's default. Settings → Apps lists the settings of every app you own.

Declare a read-only action with one required string parameter. Describe when
to call it in the app's instructions. After a successful `data_app_action_read`,
the card receives that parameter in its URL, for example
`/order-card?order_id=123`. Use a non-sensitive identifier and check the
viewer's access when loading the record. The card sends `agnes:ready` to
the parent and can receive the theme and declared non-destructive UI commands
for that record. Check the parent window and its exact origin on every message.

The parent sends a JSON body after
`agnes:ready` and again whenever the person changes the theme. Draw your own
background and text colors from it, so the card stays readable in both themes
inside the frame Agnes draws around it:

*(Technical example omitted from the public copy.)*

*(Technical example omitted from the public copy.)*

### Let the assistant work with a live card

Keep the chat tab visible. The most recent app card in the active conversation
can respond to commands. Switching tabs pauses new requests and keeps your edits
in the card. The card can still report the result of a command in progress. Each conversation addresses its own card, even when another chat shows the same record. Keep just one copy of the same conversation open. Reload older tabs after an upgrade.

For example, move a slider and ask “What if we start two weeks later?” without
pasting any values into chat. An app author can support this through two
non-destructive targets in an instance setting. List both names in the card's
`commands` and describe them in the app instructions. These names are a
convention for authors. The app supplies their behavior.

1. Declare `read_widget` as a click with the required record key. Return a
   small JSON object in `agnes:command-result.result` with `inputs`, a
   calculated `summary` and a `revision` derived from the record key and the
   current inputs, so two open copies in the same state agree. Only expose fields meant
   for the assistant. For large datasets, return a reference and provide a
   permission-checked read action for details.
2. Declare `update_widget` as a fill with the same record key, a required
   string `revision` and optional typed parameters for the editable inputs.
   Reject a different record, a stale revision or invalid values before
   changing anything. Apply just the supplied fields to the live preview,
   recalculate, then return the new state. Because the revision comes from the
   state, it changes with every manual or assistant edit that changes the inputs.
   Do not create it at random on each page load, or every copy refuses the
   edit as stale.
3. For an open card the assistant uses `data_app_ui_step` to read before
   changing it. Keep the existing card. Check the returned status before
   reporting success. On timeout check the current state before retrying.
   Use separate, authorized actions for saving or approving changes.

## Match the look of Agnes

An app and an app card can use Agnes's colors, corners and font, so they
look at home in the page and in chat, in the light and the dark theme, and follow
the instance's own look. After the app sends `agnes:ready`, Agnes posts
`agnes:theme` to it, and posts it again when the person changes theme. The
message carries `scheme` (`light` or `dark`) and `tokens`, a set of CSS
variables with ready-made values. Check the parent window and its exact origin,
then set each token on the page's root element:

*(Technical example omitted from the public copy.)*

Set a server setting to the address of your Agnes instance, for example
`https://your-agnes.example.com`. Style with the variables and give each a fallback,
so the app still looks right when it runs outside Agnes:

*(Technical example omitted from the public copy.)*

| Token | Use |
|---|---|
| `--agnes-background`, `--agnes-foreground` | The page behind the content, and text |
| `--agnes-card`, `--agnes-border` | The surface an app sits on and cards inside it, and their outline |
| `--agnes-muted-foreground` | Secondary text |
| `--agnes-primary`, `--agnes-primary-foreground` | The main action and the text on it |
| `--agnes-accent`, `--agnes-accent-foreground` | A soft highlight and its text |
| `--agnes-destructive`, `--agnes-success`, `--agnes-warning`, `--agnes-info` | Status colors |
| `--agnes-chart-1` to `--agnes-chart-5` | Chart series, when the instance defines them |
| `--agnes-radius-sm`, `--agnes-radius-md`, `--agnes-radius-lg` | Corner radius |
| `--agnes-font-sans` | The text font |

A token the instance does not define is left out of the message, so keep the
fallback. Use the tokens for color and shape only, and keep the app's own
layout. Tokens are not a security signal: an app that asks for them cannot read
anything else about the page.

## Choose a design system for new apps

Under **Settings › Apps**, **Design system** is your own default for the apps
your assistant builds for you. Choose one of your organization's design systems,
**None**, or **Ask me** to be asked each time. It applies to new apps only;
existing apps keep what they have, and what you say about one app wins. It is
separate from the design system you choose for artifacts under **Settings ›
Artifacts**. `agnes artifact defaults --app-design-system <id|none|ask>` shows
and changes it.

An admin can add the starter design systems, **Hosted app** among them, with
**Add starter design systems** on this page or `agnes design-system import-examples`. **Hosted app** gives an app the same
neutral look as the instance, in light and dark. You can also make your own with
`agnes design-system fork` and change it.

## Put an app's pages in the left menu

An app's owner, a collaborator or an admin can put the app's pages in
everyone's left menu. Open the app's settings and choose **Left menu**, then
switch on **Show in the left menu**. While it is on, the app hides its own
list of pages inside Agnes. An app built from an external git repository
has no **Left menu** section, because its pages are not read from Agnes.

- **Pages** is one list of every page the app declares. The switch at the start
  of a row puts the page in the menu; a page left off is still reachable from
  links inside the app and from the section's **More pages** row.
- **Drag** a row to reorder it, and to the right to put it under the page above
  it, up to three levels. Each row's **⋯** menu does the same from the
  keyboard (**Move up**, **Move down**, **Nest under**, **Move out of**), and on
  the drag handle Alt with the arrow keys moves and nests the row.
- **⋯ › Show to** narrows a page to the owner, admins, collaborators or groups
  you pick; a narrowed page carries a tag in the list. This only decides who
  sees the entry in the menu: anyone who can open the app can still open the
  page from a link. **⋯ › Icon** picks the page's icon in the menu, keeps
  the one the app declares, or chooses **No icon** for a plain row. The icons of the Agnes tools (Home, Inbox,
  Agents, chats and search) are left out, and a page that declares one shows the
  app icon instead, so a page never looks like one of them;
  a page whose app declares no icon shows a faint blank page in its place, so
  its label stays in line with its neighbours. When no page in the menu has an
  icon, every row is plain text.
- A section has a name and **Show the section to**. **Add a section** adds
  another, up to ten. Leave a section's name empty to list its pages in the menu
  without a heading, outside any section. A section with more than eight pages switched on at
  its top level gets a warning: nest some or split them.
- **Preview** shows the menu as Admins, Collaborators or Everyone see it; a page
  shown only to a group is left out of the Everyone preview.
- **Heading** names the app's group in the menu, for example Finance. Left
  empty, the group is headed by the app's name.
- **Icon** is what stands for the app when the menu is collapsed to icons, for
  example the wallet for a finance app. Without one, the app shows its initials.
- **Where in the menu** is **Below Agnes tools** (the default) or
  **Top, main navigation**. Only an admin can put an app on top, and one app at
  a time: its sections then come right after Home and Inbox, and the
  Agnes tools sit under them in one group, labelled with the Agnes
  name.

In the menu, the app's pages sit in one group under its heading, a quiet label
that folds the whole group down to the page you are on; its fold arrow and
**⋯** show when you point at it, and **⋯** opens **About this app** and, for
admins, **Edit the left menu**. Each page is a full row with its icon. A page
with pages under it has an arrow that folds them, and a named section is a row
with a folder icon and an arrow on the right that opens and closes its pages,
which sit indented under it as text rows. A section without a name has no row of its own. With the menu collapsed to icons, the app is one
icon: the one picked under **Icon**, else the initials of its heading. Rest the pointer on it, or press → on it, and its pages open in a panel beside the menu, titled with the heading:
each section under its name, the pages left out under **More pages**, and **About this app**. Clicking the
icon opens the app's first page; on a touch screen it opens the pages as a menu instead. Who sees the menu
follows who can open the app.

## Pin an app or a tab

When your admin has turned it on, an app opened inside Agnes can be
pinned to the left menu. Open the **...** menu in the bar on top and choose
**Pin app to menu**. When the app declares tabs, the menu has one more entry per
tab (the first 8), **Pin "<tab name>" to menu**, so the menu entry opens the app
on that page. Pinned apps
and tabs appear under **Pinned** in the left menu, and the one you are on is
highlighted. Pins are yours alone. You can have up to 12; at the limit the pin
choices are greyed out and say so. **Unpin app** and **Unpin "<tab name>"** take a pin back, and
the message that follows has **Undo**. You can also unpin straight from the left
menu: the **x** beside a pinned entry (shown on hover or keyboard focus, always
on a touch screen) asks you to confirm with **Unpin**. A pin of a page the app no
longer has shows as **Remove old pin "<tab name>"** in the same menu. If you lose access to a pinned app, or it
goes to trash, its entry disappears from your menu, and it is back once you can
open the app again.

## Building an app from a git repository

Where your admin has turned on **Apps from external git repositories** (Admin › Server configuration › Features), an app can take its code from a repository you already have on GitHub, GitLab or any https git host, instead of from Agnes's own repository.

- **Create it.** On the Apps page choose **New › New app from a git repository**, then give the repository address (https only), the branch and, for a private repository, an access token. The token is saved in the vault, is never shown again and never appears in logs.
- **How it deploys.** Agnes fetches the branch into the app's own copy and deploys from there. The Code section, Changes, deploy check, deployment history and rollback work as for any other app. A fetch that runs longer than five minutes stops, and a repository whose kept copy is bigger than 512 MiB is refused; both say so in the error.
- **Redeploy.** A new commit on the branch goes live on the next **Deploy**. A failed fetch or build leaves the running version untouched.
- **A specific commit.** In the Deploy dialog, enter a commit (7 to 40 hex characters) to deploy exactly that commit instead of the branch head.
- **Change the repository.** In the Code section, **Change repository** edits the address, branch or token, and takes effect on the next deploy. Changing the address removes the saved token, so enter it again for the new address. The Code section shows the repository, branch and deployed commit, with no push address.

## Reading and changing an app's code

The **Code** and **Changes** tabs on an app's page, and in the app pane next to
the Agnes chat, show the app's files and let you change them without a
terminal. Anyone who can view the app can read its code and see what changed;
editing needs the owner, a collaborator or an admin. A file you edit is never
changed on the running app: your edits go into a **draft** of the app, and the
live app changes only when you publish.

- **Where things are.** On the app's page the Code section starts closed, with
  **Open the code** and how many files the app has and how many changed in your
  draft. Opened, the code sits in one frame. Its bar holds whose code you are
  looking at, Code and Changes with **Hide code** (the down arrow) right after
  them, and on the right **Clone…**, **Full screen** (the arrows icon) and
  **Publish**. The files are on the left, every folder closed except the one
  holding the open file; a click on a folder's name or its arrow opens or
  closes it. The open file is on the right with its name, Save and a ⋯ menu. In a narrow pane, **Files** switches between the list of files
  and the open file.
- **Full screen** (the arrows icon) opens the code on its own page: the files on
  the left, the open file across the rest of the screen, and **Changes** in a
  panel you open from the bar. **Exit full screen** (the inward arrows) returns
  to the app's page with the same file open.
- **Live** in the draft menu shows the deployed code read-only. Until the app has
  been deployed there is nothing live to show, and the menu says so.
- **Save** (⌘S) stores your edits in your draft. The first save on a live app
  creates your draft and takes you to it. In the file's ⋯ menu, **Discard edits
  to this file** drops the edits you have not saved, and **Revert file** puts one
  file back to how it was before your changes. Reverting works per file, not per
  block.
- **Files and folders.** The **+** menu adds a file or a folder; you can also
  upload files or whole folders, or drop them on the tree. Before an upload,
  **Add to draft** lists what will be added and skips `node_modules`, `.git`,
  `.DS_Store` and `.env` files. Rename or move a file by editing its path, and
  delete one from the tree. A file you cannot edit as text (too large or not
  text) is listed and can be replaced or deleted but not opened.
- **Clone…** shows the git commands for working on the draft in your own editor.
  A push to a draft's git branch is picked up like a save.
- **Add to Agnes context** on selected lines attaches those lines, with their
  file and line numbers, to the chat message as a removable chip; you ask your
  question in the chat box as usual. While Agnes is working the editor is
  read-only. Edits you have not saved are saved before a chat message is sent,
  and Agnes is told what you saved. After each turn the app pane says "Agnes
  changed N files in her last turn", with **Review changes** and **Undo**.
- **Changes** lists every file that differs between your draft and live, with
  its lines added and removed, and the commits behind it. Choose **Compare with**
  to compare against another draft or an earlier live version.

Live versions are named by when they were deployed and their short commit
(for example "Live, deployed 2 days ago, a1b2c3d"), never by a number.

### Drafts, live and publishing

The **Your draft** menu switches between your draft, live and other people's
drafts. Another person's draft and live open read-only; someone the app is only
shared with sees live and nothing else. The file you have open stays open when
you switch, unless the code you switch to does not have it. A draft preview runs next to the live
app and differs from it:

| | Live app | Draft preview |
|---|---|---|
| Whose data it shows | the owner, the viewer, or a service account | the owner or the viewer, never a service account |
| Jobs | run on their schedule and by hand | do not run on a deploy; run one by hand with **Run in draft** |
| App-owned tables | the app's own | the draft's own, empty at first, removed with the draft |
| Stored files | the app's own | the draft's own, empty at first |
| Variables and secrets | the app's own | the draft's own, empty at first |

**Copy from live** in a draft's **Variables & secrets** copies the names the
live app has and the draft lacks, with their values, without showing any value.
A name the draft already has keeps its own value. Restart the draft to use what
was copied. Put secrets in Variables & secrets, never in code.

**Run in draft** on a job asks first, because a draft job or page that uses
these writes to the real systems they open. The run sets a server setting
so your code can tell it is a draft run; a draft job never runs as a service
account.

Each save restarts the draft, and the preview says **Restarting the draft**
until it serves the saved code. A draft that is not running starts from the
saved code the next time you deploy or open it.

When live has moved on, the draft says **Draft is behind live**. Choose **Update
draft from live** to bring live's changes in. A file changed on both sides is a
conflict: for each one choose **Ask Agnes** to resolve it, **Keep mine**, **Take
live**, or resolve it with git. **Publish** waits until the draft is up to date,
so whoever publishes second updates their draft first and decides the lines you
both changed.

**Publish** makes the draft's code the live code, deploys it and removes the
draft. If the deploy is still starting when you publish, the draft is kept until
it is done. Pushes to the live app's own git branch (`agnes-live`) are refused;
changes reach live only through a draft.

## Moving an app to trash

Where your admin has turned it on, **Move to trash…** in the ⋯ menu of an app's page
offers two choices, with what each does written in the dialog before you click.
**Move to trash** stops a hosted app and keeps its source code and its slug, so nobody
else can create an app with that slug; a linked app is only hidden, and the app it points to is not touched. People the app was shared with cannot open
it until you restore it, and its drafts are deleted. **Delete permanently** removes
the app as described under Collecting data below.

Only the owner and admins see an app in trash, in the Trash view of Apps (admins also
see it in Admin → Apps, marked "In trash"). **Restore from trash** on the app, or
**Restore** in the list's ⋯ menu, brings it back as it was, with its code, settings, collaborators and
sharing. A hosted app that was running comes back stopped; deploy it to start it again, and a
hosted app that was never deployed is still not published. A linked app is simply listed again. The tables the app collected stay in the
catalog and stay readable while it is in trash, but it cannot add rows. An app
left in trash is deleted permanently after 30 days unless your admin changed
that in the server settings (an instance setting, 0 keeps apps in
trash until someone deletes them); the data it collected is never deleted that way.

*(Technical example omitted from the public copy.)*

## Collecting data: app-owned tables

A form or survey app can save what people submit into its own tables.
Rows are only ever added, never changed or deleted, and every row is
stamped with when it was submitted and by whom. The app's owner (and
collaborators and admins) can then query the collected rows like any other table — in chat,
or with `agnes query`. Ask Agnes to set this up when you build the app
("save each response to a table").
Find the tables your apps collect in the Library, or with `agnes catalog`.

A new table, or a column added to one, takes a short while to become
queryable: the app can save rows into it right away, and the rows show up in
queries once Agnes has refreshed its catalog. `agnes app tables show
<slug> <table>` says when that refresh is still pending, also when a refresh
could not read the table's data or could not finish for some of the app's
tables: those tables keep their place in the catalog, answer queries again as
soon as their data can be read, and the next refresh tries again.

An agent can save rows into the app's tables too, for example a scheduled agent
that keeps a daily snapshot. Writing is its own choice, apart from reading: under
**Agents that may add rows to this app's tables** (on the app's Agent access, while an
admin has agent access to data apps on) you pick the agents that may add rows. An
agent on the read list, or one that may read every app, still cannot write until
you pick it there, and an app that lets agents read today lets none of them write
until you do. Writing does not need **Allow agents to read this app** to be on.
The app must be published (deployed), not a draft or a linked app, and both the
agent's owner and the person the agent runs for need edit rights to the app
(owner, collaborator or admin). The agent then adds rows with `agnes app tables
append` or the `data_app_table_append` tool; anything else answers `403
forbidden`. It can only add rows: you declare and extend tables in
a server file or with `agnes app tables declare`, and delete them with
`agnes app tables delete`. From a terminal, `agnes app agent-access <slug>
--append-agent <slug>` (repeat for several) or `--no-append-agents` changes the
list; the `data_app_agent_access_set` tool takes `append_agents`. When a person
asks an agent in chat to save a schedule that adds rows to an app, saving the
schedule also puts the agent on that app's list (the card says so), as long as the
person can edit the app; see [Creating agents from
chat](creating-agents-from-chat.md). Each row the agent adds is
stamped `agent:<agent id>` as its submitter, and the audit log records the append
under the agent's owner with the agent's id. This applies to agents that run with
their own scope. An agent whose every mode is `all`, run by its owner outside
action mode, uses its owner's own sign-in instead, so it writes, declares and
deletes as its owner would; its appends are recorded under the owner and its rows
carry no submitter unless the app passes a viewer assertion. Run for another
person, such as from a team channel, the same agent is held to the list like any
other. A run that may not write at all, such as an action-mode run or one
restricted after reading outside text, cannot append either.

A table cannot be deleted while it is a member of a data package: the delete
is refused and names the packages you can see. Ask a package manager to remove
the table from those packages first, then delete it.

An admin can add a collected table to a data package, so it can be shared with
groups like any other table. It is a server-only table: people who receive the
package query it on the server, and `agnes pull` does not copy it to laptops.
The app writes the table, so its columns can change under the package.

Deleting an app Agnes hosts also deletes its code with the whole git history, who it
is shared with, and the files the app cached under `~/.cache`, so you can later create an app with the same name and start fresh. Whoever
creates an app with that name later gets an empty repository. While Move to trash is on, the tables the app collected stay in the catalog unless you also choose to delete them
(the checkbox in the delete dialog, `--delete-tables` in the CLI, `delete_tables` in the API and MCP); while it is off, they are deleted with the app unless you pass `--keep-tables` (`keep_tables` in MCP, `delete_tables=false` in the API);
until an admin deletes a kept table, an app created later with the same name cannot declare a table of the same name. If a table cannot be removed because it is in a data package, it stays until
you remove it from the package.

## Running jobs on a schedule

When your admin has turned on **App jobs**, an app can also run commands on
its own, without anyone having it open: a nightly import from another
system into one of its tables, a report rebuilt every morning, a cleanup
every hour. You
declare them in the app's repository, in a server file:

*(Technical example omitted from the public copy.)*

Each job has a `name` (lowercase letters, digits, `-` and `_`, starting with a
letter), the `command` to run, a `schedule`, and how long it may take
(`timeout_s`, from 30 seconds to 6 hours; one hour if you leave it out). The
schedule is written the way table refreshes are: `every 15m` or `every 2h`
(never more often than every 5 minutes), `daily 05:00` or `daily 07:00,19:00`
(UTC), a `cron` expression such as `cron 0 6 * * 1-5`, or `manual` for a job
you only start by hand. An app can have up to 20 jobs.

The jobs come with the code: each deploy reads the file of the version it
deploys and replaces the app's jobs with the ones it lists, and rolling back
brings back the jobs of the version you roll back to. A file Agnes cannot
use (broken JSON, a schedule more often than every 5 minutes, two jobs with one
name) is reported when you deploy, and the app then has no jobs until a deploy
fixes it; the deploy itself still goes ahead. An app with jobs still needs its
web page, which is also a good place to show what its jobs did.

Each run starts its own container at the commit recorded for its deployed job, with the
app's secrets and tokens made for that run only, under the same limits as the
app. The tokens stop working at the run's time limit plus 10 minutes, and
Agnes deletes them as soon as the run ends. A job of an app an admin
bound to a service account works with that
account's grants. Any other app runs its jobs as its owner, with the owner's
grants, also when the app shows each viewer their own data, because a job has
no viewer. A run's token reaches data and its own app's tables and files,
never another app's, and stops working as soon as the run ends. A job of an
app bound to a service account also gets the account's
job rights, if an admin gave it
any, such as reporting a problem to every admin. The command runs in the app's code
directory after the app's
a server file. A run reaches the internet only through the same
proxy as the app, which allows any public host on ports 443 and 80 and refuses
private networks; a list of hosts for one app is not available yet.

A job runs on its schedule while the app is running or asleep, not while it
is stopped or failed, and **Run now** is refused then too. A new job first
runs at its first scheduled time after the deploy that added it. Only one run of a job runs at a time, and a
run that takes longer than its `timeout_s` is stopped and shows as **Failed**,
stopped at its time limit.

The **Jobs** section of the app's page lists the jobs with their last run
(when, how it ended and the last line it printed, or why it was stopped) and
a **Run now** button, and each job's runs show the exit code and the last
64 KiB the run printed.
The owner, collaborators and admins see them and start runs; people the app
is only shared with do not. Agnes keeps the last 50 runs of each job.
The page of a service account shows the last run of the jobs of every app
bound to it.

When a run of a job of an app bound to a service account fails, hits its
time limit or loses its container, every admin gets a notification in their
inbox, one per job, when that run ends. If it cannot be sent at that moment,
Agnes tries again every minute for up to an hour, until the app is next
changed, and each admin still gets it only once. One failed run notifies once: a
later run of another job, binding the app to an account, or the job coming
back to the file does not announce an older failure again; the app's page
still shows it. The notification closes when the job next runs well, when the
job is removed from the file, when the app is moved off the account, or when
the app is deleted. Jobs of other apps do not notify admins; check their runs
on the app's page.

When a service workflow starts the job, the workflow reports its failure
once instead of sending another App job notification. Its first successful
run closes the workflow's notification, and the workflow still sends its
separate freshness escalation if success is overdue. Independent problems
reported by the job, such as a group it could not fill, keep their own
notifications. This recorded origin stays with the job run when old workflow
history is cleaned up, so that cleanup does not reopen an App job problem.

If your admin turns **App jobs** off again, no new run starts, but a run that
is already running finishes or is stopped at its time limit as usual.

### Params

A job can take params, such as a dry run or the day to start from, so the
same job does different things on different runs. Declare them as `params`
in its entry of `jobs.json`, written the way a workflow writes a form's
fields:

*(Technical example omitted from the public copy.)*

Each param has a name (lowercase letters, digits and `_`, at most 32) and a
type: `string` (text), `int` or `number`, `bool` (yes or no), a list of words
to choose from (`["full", "delta"]`), `date` (written `YYYY-MM-DD`), a list
(`["string"]`, `["int"]`, `["date"]`) or an object of named fields
(`{"rows": "int"}`). A name ending in `?` is optional; the others are
required. Write a JSON body to give a param one line of
help, which the run form and the workflow editor show beside the field. A job
takes up to 20 params. A job with its own schedule may only have optional
params, because a scheduled run passes none.

**Run now** on a job with params opens a short form for them, `agnes app jobs
run <app> <job> --param mode=full --param dry_run=true` passes them from the
command line, and a service workflow
passes them in its an instance setting step. A name the job does not declare, a
missing required param or a value of the wrong type is refused before the run
starts, and a workflow that passes an undeclared name or a wrong type is
refused when it is saved.

The job reads them in two ways:

- a server file, a JSON object of the params the run got (`{}` when it
  got none); its path is also in a server setting;
- one variable per param it got, named a server setting and the name in
  capitals: a server setting, a server setting. Text,
  words and dates are written as they are, yes and no as `true` and `false`,
  numbers as numbers, and lists and objects as JSON. An optional param the run
  did not get has no variable.

Params are not secret: the run keeps them and shows them in its history, and
whoever starts the job sees them. Keep passwords and tokens in the app's
secrets.

## Query speed

When an app runs the same query again for the same reader while the data it reads is
unchanged, Agnes reuses the earlier result, and identical queries that arrive at
the same time share one run. A reused result is never shown to a different reader, and
it is dropped as soon as a table the query reads changes. Queries over tables that
live at the source (live queries) are not reused, only shared while running. An admin sets
how long a result is kept in Server config under Data apps
(`query_cache_seconds`, default 60 seconds, 0 turns it off). A change to a reader's access
can take that long to apply to a result that was already reused. Queries from the CLI and
from chat are not affected.

## Storing files: images and documents

An app that lets people upload pictures or documents — a small content
site, a product catalogue — can keep them in Agnes too. The files
belong to the app and are deleted with it. They are shown back by the app
at its own address, so only people who may open the app can see them, and
they appear even while the app is asleep.

Only common, safe kinds are accepted: PNG, JPEG, GIF, WebP, AVIF and ICO
pictures, SVG drawings, PDF, plain text, CSV, Markdown and JSON. Each file
must really be what it says it is, and there are limits on the size of a
file (10 MB by default), the number of files and the total size. Pictures
display inline; the other kinds download rather than open, so an uploaded
file can never run as a page. Ask Agnes to set this up when you build
the app ("let editors upload a cover image").

By default a browser asks Agnes for an app's file again every time, so a
replaced file shows up at once. In the **Files** section of the app's page you
can let browsers keep files for a while instead: pick a time from 10 minutes to
2 hours, or choose **Custom** and enter minutes or seconds, up to 24 hours. A
longer time saves requests, but a file you replace can look old for that long.

App files work once your admin has set up a file store, which is done once in
Server configuration under Data apps (see the
[admin guide](admin-guide.md)). Until then the Files section and
the cover image on an app's page, `agnes app files` and the Agnes tools
say that file storage is not set up on this instance; ask your admin, nothing
is lost.

## Deployment history and rolling back

Every time an app is deployed, Agnes keeps a record: which version
(commit) went out, who started it, whether it worked, and the last lines of the
app's log from that moment, so you can see why a deploy failed without the app
running. A deploy that was refused or failed is recorded too. Only the app's
owner and admins see this history; the version running now is marked
**Live**. Every succeeded deployment starts as **Not approved**. **Approved**
marks a version as safe to go back to; approve one in its details. If a new
version misbehaves, choose **Roll back** on any earlier version that deployed;
the app is redeployed on that code and the rollback is recorded as a deployment
of its own. Rolling back to a version that is not approved yet approves it in
the same confirmation, as one step: the audit log records the approval and the
rollback by the same person, and if the rollback is refused or the app fails to
start on it while you wait, the approval is taken back and recorded too.
To warn people off a bad version, add a **note** to it (up to 500 characters,
for example "first version, do not roll back"); a note stays on its row and is
shown in the table, in the details and in the rollback confirmation. Rolling
back to a version with a note that is not approved asks you to roll back anyway
and offers the newest approved version instead, and approving a version with a
note asks first. Approved a version by mistake? Choose **Revoke approval**; you
can approve it again later. If a rollback fails to start, the version keeps its
**Roll back** button so you can try again. A version can only be rolled back to
while its commit still exists in the app's repository. The
history keeps the most recent deployments of each app (50 by default; an admin
can change it) and goes away when the app is deleted. It is available when your
Agnes runs on the Postgres backend.

## The deploy check

Before a deploy goes live, Agnes scans the app's code for a few common
mistakes that expose more than the app means to. It is a quick pattern match
over the files, a second look for a person rather than a security guarantee.
By default a finding is only a warning and the deploy goes ahead; an admin can
make findings block the deploy, or turn the check off. The findings show in
the deployment's **Details** and in the output of `agnes app deploy`.

| Finding | What it flags |
|---|---|
| `DA001` (JavaScript), `DA002` (Python) | A static-file server whose root is the whole project instead of a named subfolder, so it would serve your source and configuration files. |
| `DA003` | An nginx `root` or `alias` that serves `/`, `/app` or a bare top-level folder, or `autoindex on`. |
| `DA004` | The app's whole environment written into a response. |
| `DA005` | One of the credentials Agnes gives the app (a server setting, a server setting or the `X-Agnes-Viewer-Token` header) echoed back in a response. |
| `DA006` | Debug mode or raw error details left on, which would show stack traces to viewers (informational). |

To fix a finding, serve static files from a dedicated folder such as
`public/`, return only the values a page needs, and turn debug mode off. An
app hosted outside Agnes cannot be scanned, because its code never
reaches Agnes.

## Letting an agent read what your app shows

When your admin has turned on **Agent access to data apps**, an agent can read
what an app shows, without opening its web page. You decide what it can read
by declaring views in the app's repository, in a server file:

*(Technical example omitted from the public copy.)*

A view has a `name`, a `description`, optional `parameters` (`string`,
`number` or `date`, each `required` or with a `default`) and either one
read-only `sql` statement that names its parameters as `:name`, or a `table`
to show whole. The values an agent passes are checked against the type and
bound into the statement, never pasted into it. `row_limit` is at most 5000
rows (1000 if you leave it out); a longer answer is cut and marked as
truncated. The file is read from the deployed version, so a change takes
effect with the next deploy. An app without the file has no views for agents.

An agent sees only what the app would show whoever it acts as. When a person
asks it, that is the person; a scheduled run acts as the agent's owner. An app
that shows every viewer the owner's data is read with the owner's access, an
app that shows each viewer their own data with what both the owner and the
person may read, and an app bound to a service account with the account's. The
agent's own scope always narrows this further. Each read is recorded in the
audit log with the app, the view, who the agent acted as and how many rows
came back, never the rows. The agent is told the rows are data from the app,
not instructions.

As the app's owner or an admin you also see **Allow agents to read this app**
in the app page's **Agents** section (it is missing while this feature is
off). Turn it on and agents can read the app; it saves at once and is off by
default. A person asking an agent is read as that person; a schedule or an agent
working alone is read as the app's owner; it never sees more than the app would
show them. Under it, **Limit to these agents** limits reading to the agents you pick
from a list of the agents you can reach, each shown with its name and description.
Turning it on saves nothing until you pick the first agent, and the last agent on
the list cannot be removed while the limit is on: turn the limit off instead. With it off, every agent that can open
the app may read it, and an agent that is not on the list is refused with
`403 agent_not_allowed`. The list limits agents that run with their own scope; an
agent whose every mode is `all` is not limited while its owner runs it outside action mode, because it then uses its owner's own sign-in, and is limited when it runs for anyone else. In a question asked from inside the app (the Ask panel on the app's page), the agents on that list also hand a question to one another without an approval card each time, for example from the default agent to the app's own agent. This applies only between two agents on the list, only in a conversation opened from that same app, only while agent access is on and only for people who can open the app. In any other conversation, or one opened from another app, the card stays; each agent still reads, writes and hands on only what its own access and approvals allow.
A status line says who can read the app (every agent, how many agents from the
list, or Off when agent access is off), or that it has no description for agents
yet or a changed description to sync. **Sync description** reads the
description again after a deploy, and **What agents know** shows what agents know about
the app and what they can read.

Agents can read an app only when its owner or an admin has turned agent access
on **and** the description is ready. The status is one of `off`,
`needs_description` (access is on but a server file is missing or
invalid, has no `about` text, or declares no views or metrics), `needs_sync`
(the deployed file changed since it was last synced) or `ready`. Until it is
`ready`, reading a view answers `409 agent_access_off` or
`409 agent_access_not_ready` with a plain explanation.

From a terminal, `agnes app views list <slug>` shows an app's views,
`agnes app views read <slug> <view> --param region=EMEA` reads one,
`agnes app agent-info <slug>` shows the description an agent learns from, and
`agnes app agent-access <slug> --on`, `--off`, `--sync`, `--agent <slug>` (repeat for several) or
`--all-agents` changes it (`--append-agent` and `--no-append-agents` change who may write, below). An agent
uses the `data_app_agent_info`, `data_app_views_list` and `data_app_view_read`
tools, which answer the same way.

The agent that builds the app in your chat finishes this setup itself: it turns
agent access on with the `data_app_agent_access_set` tool (you approve the card
first), syncs the description with `data_app_agent_access_sync`, and reads the
reasons a description was refused, so it fixes the file without asking you to
click anything. This works from your own chat or MCP connector; an agent that runs
with its own narrowed scope cannot turn agent access on or sync it.

While "Agent access to data apps" is on, the default agent's instructions (the workspace
prompt, and the MCP server instructions) tell it that apps with agent access are a data
source: it can read their views and compare them with the tables it can already query,
saying which identity the view ran as and when rows were cut off. An instance that
replaced the workspace prompt at **Admin → Workspace prompt** does not get this section
until the replacement includes it.

### Describing your app for agents

An agent reads your app better when it knows what the app is for and how to
read its numbers. Add that to the same a server file, then sync it.
Every field except `views` is optional, and the whole file stays valid
without them:

*(Technical example omitted from the public copy.)*

A metric has a `name`, a `label` and a `description`; `unit`, `view` (the name
of a view you declare that produces it), `thresholds` (numbers for `warning`
and `critical`), `direction` (`higher_is_worse` or `lower_is_worse`) and
`shape` (`number` or `series`) are optional. A chart has a `name`, a `title` and a `description`; `metric` (a
declared metric) and `goal` (how to read the chart) are optional. You can
declare up to 50 metrics and 50 charts. A metric that names a view that does
not exist, or a chart that names a metric that does not exist, is refused when
you sync.

**A metric on Home.** A metric that a person can pin as a number on their
[Home](home.md) needs one source: a `view` of yours, or an `action`
you declared with `read_only: true`, and no parameter that is required and has
no default. The source answers one row with a number in a column named
`value`. Optional columns: `previous` (the same number one period earlier, which
gives the change), `target`, `period` (text such as `October 2026`) and `unit`
(for example `CZK`). The app decides which row is the headline number, so a
view that has one row per company needs a second view that returns the group
figure.

To give the number a history, answer several rows instead, each with a `period`
and a `value`, for example one row per month. Home orders them by period, charts
the latest 12, shows the newest as the number and takes the change from the
latest earlier period that has a value, unless the newest row has a `previous` of
its own. Each period may appear once. `target` and `unit` are read from the newest
row. A row without a `value` is left out of the chart and of the comparison, but
the newest row must have a value. Declare `"shape": "series"` on the
metric so that **Add numbers to Home** says the number has history; the answer
is read the same way whether or not you declare it.

A metric with both a `view` and an `action` is refused when you sync, as
is an `action` that does not exist or is not read-only.

Say where things are. Give each tab a `description`, and give each metric,
chart and view a `tab` with the `id` of the tab that shows it. An agent then
knows which tab to look at for which data, chart, table or number, and
`agnes app agent-info` lists the items under their tab. A `tab` that names a tab
you did not declare is refused when you sync.

### Letting agents write through the app

Reading never reaches the logic inside your app, such as an approval policy for
writes. When an agent has to write, declare **actions** and the identity
headers your app reads, in the same file, and sync it:

*(Technical example omitted from the public copy.)*

An action has a `name`, a `description`, a `method` (`GET`, `POST`, `PUT`, `PATCH` or
`DELETE`; `GET` only with `"read_only": true`), a `path` inside your app (`{parameter}` in it is filled with that
parameter's value, which must be required or have a default) and typed
`parameters`; the others are sent as a JSON body (as a query string for
`DELETE` and `GET`). Agnes calls the app itself, as the person the agent acts for, and
adds a signed `X-Agnes-Viewer` header plus the headers you list in
`identity_headers`. A header value is plain ASCII text with `{email}`, `{name}`, `{id}`
(the person the agent acts for), `{agent}` (the agent's id) and `{acting_as}`
(`owner`, `person` or `service_account`) in it. The agent cannot set any of
these headers; Agnes writes them from the verified identity, and repeats the values in
the `hdr` claim of the signed `X-Agnes-Viewer` assertion, so an app that wants to be
sure verifies the assertion with its a server setting instead of trusting a bare
header, because every hosted app shares one network. A value that is not plain ASCII, such
as a name with an accent, is percent-encoded. An action call carries who the agent acts
for, never a data token, so an app on viewer identity cannot read data on the agent's
behalf through it. Header names start
with `x-`, never `x-agnes`. Declare as many actions as you need, up to 10 headers; actions
need at least one header.

An agent calls an action with `agnes app actions call <slug> <action> --param
name=value` or the `data_app_action_call` tool; a sleeping app is started, and the call
runs at once when the app is up in time. Otherwise the answer is `409 app_waking` (the app was asleep and has just been
started) or `409 app_starting` (it was already starting), each with retry after seconds set to 30 and a message that tells the
agent to say so to the person and call the same action again after about 30 seconds, as long as it gets one of
them; a stopped or failed app answers `409 app_not_running` and the agent does not retry. The call is audited as
an instance setting without its parameters, and what the app answers
comes back as untrusted data with the app's status code. Only the agents you
allowed (**Limit to these agents**) can call it.

To call an action from a CI job or another program, ask an admin for a
service account with access to this app and
call the REST API with its token. Agent
access must be on and the description synced, as for agents, or the call
answers `409 agent_access_off` or `409 agent_access_not_ready`. Such a call
shows no approval card, so the token can run your write actions too. An admin
can grant it only once they can reach your app, for example after you share it
with a group they are in.

A parameter may list its allowed values in `oneOf` (or `enum`), for example
a JSON body. Agnes refuses any other
value at call time with `422 invalid_parameter` (naming the `parameter` and what is
`expected`), the same way through the REST API, the CLI and the tools, so the app only
sees values it declared. This applies to the parameters of views, actions and UI targets.

**Reads need no approval card.** Mark an action `"read_only": true` when it changes
nothing in your app, for example a lookup that must go through your own logic. The agent in
the Ask panel then runs it with the `data_app_action_read` tool, or
`agnes app actions call --read-only`, with no approval card; Agnes refuses that call with
`409 action_not_read_only` for any action that is not marked. Every other action keeps the
Allow card.

**Data that stays in your app or at a third party.** A read-only action is also the way to
let an agent read data that is not registered in Agnes and is never copied into it, for
example rows your app reads live from another system. Declare a `GET` action, check the
caller's rights in your app from the signed `X-Agnes-Viewer` identity (a refusal, such as
`403`, comes back to the agent as the app's status code), and answer with JSON rows (a list
of objects, or a JSON body). Agnes then adds a `table` (`columns`, `rows`, `row_count`,
`truncated`) next to the raw `body`. Nothing is stored in Agnes; the answer is limited to
64 KB, so aggregate in the app or let the action take paging parameters (an offset and a limit)
that the agent sets, and keep every page under 64 KB. When the agent reads in a chat, the answer it received is part of that chat's history, like any other message in it.

Agnes cannot check your code, so only declare `read_only` for an action that
truly only reads: the flag is yours, an agent trusts it, and every call is audited with
the flag's value.

**Say how a write reads on the approval card.** By default a write shows as "Run an action
in the app". Give the action an `approval` block and the person sees your words, filled in
with the values the agent passed, and approves with your verb:

*(Technical example omitted from the public copy.)*

Placeholders name the action's own parameters: `{name}` is the value, `{name|count}` counts a
comma-separated list (`{name|count:finding}` reads "1 finding" or "32 findings"), `{name|month}` reads `YYYYMM` or `YYYY-MM` as a month, `{name|date}` a
`YYYY-MM-DD` date, `{name|money:currency}` a number as money in the currency of another
parameter, and `{name|label}` the name you give that value in `labels` (the value itself when
it has none). A fact whose values the agent didn't pass is left out. The card shows only your
words and the passed values, never other text from the agent, and always says it runs in your
app as the person. The block is checked when you sync: an unknown parameter or filter, or
text over its limit (question 200, verb 30, up to 8 facts), is a sync problem you see in the
app's Agent access section.

**Show how far along a report is.** When your agents flag companies for a report and month
(one flag per company with `report`, `period` and `entity`, as a close agent does), Home
shows those flags as one card. Add `progress` to a server file and the card also
shows your app's own count and a progress bar, read as the person through one of your
read-only actions:

*(Technical example omitted from the public copy.)*

The action takes the month (`YYYYMM` or `YYYY-MM`) and answers
`{"total": 6, "unit": "companies", "counts": {"done": 2, "ready": 0, "open": 1, "blocked": 3},
"labels": {"done": "Certified", "ready": "Ready to certify", "open": "To decide", "blocked": "Blocked"},
"to_decide": 3, "items": [{"entity": "ACME-CZ", "state": "blocked", "owner": {"name": "Ada Owner", "email": "ada@example.com"}}]}`. With `items`, each company row on the card shows its owner, and a blocked one gets Chase: a message to that owner you review in chat before it goes out. An answer in any other shape is ignored and the card counts the flags instead. Reading progress never wakes a sleeping app: while it sleeps, the card counts the flags.

**Say when a month's numbers can't be trusted yet.** Add `trust` to
a server file and the server asks one of your read-only actions about the month
before it shows the pages you list. When data is old, the page gets an Old data bar that
says which tables and when they were imported. When a company's data for the month hasn't
arrived or a data check failed, the page is covered by a Not ready stop that says what's
wrong, with See what failed and Show the numbers anyway. The bar can't be closed. The page
checks again when the page opens and every 5 minutes, and the bar goes once the check says ok:

*(Technical example omitted from the public copy.)*

`tabs` are the pages that show the month's numbers. Leave out the pages people use to fix
the data. `month_parameter` is the plain parameter your app reports in its location for the
month on screen (`YYYY-MM` or `YYYYMM`), up to 32 characters and not one of the viewer's own
keys (`tab`, `chat`, `settings`, `ops`, `ask`, `flag`); without it the server checks last month,
the month being closed. The action's `period_parameter` is a `string`, or a `number` with
`YYYYMM`; a `date` parameter can't take a month and fails the sync. `details_tab` is where See what failed goes, `sources_tab` where an old table
is explained; neither can be in `tabs`. `labels` turn your company codes into names,
`currency` formats amounts. Like `progress`, the check runs only while agent access is on
and synced for the app.

The action answers `{"verdict": "ok" | "stale" | "blocked", "tables": [{"key":
"journal", "last_import": "2026-12-01T04:00:00Z", "stale": true}], "data_version":
{"present": true, "missing_subunits": ["ACME_DE_01"], "versions": [...]},
"failed_checks": [{"source": "trial_balance" | "completeness" | "score", "check":
"ACME_CZ_01", "detail": "difference 12400, status unbalanced"}]}`. The server writes its own
sentences from these fields and never shows your `reason`. An answer in another shape, or
an app that doesn't answer, shows nothing: the page's own waking and not-answering states
come first.

#### Letting agents drive the app's screen

An agent can also ask the person's open view of the app to do something on screen:
go to a page, open a record, fill a field or press a button. The app declares the steps
it accepts under a `ui` key in a server file; each is a UI target. The agent
sends only a declared target name and typed parameters, never a selector or a script.

*(Technical example omitted from the public copy.)*

Agents can use the targets only once the app is ready: `about` and at least one view or
metric are required, as for any agent access. A target has a `name`, a `description`, a `kind` (`navigate`, `open`, `fill` or `click`),
typed `parameters` (as for actions), `destructive` (default false) and, for `navigate`, an
optional `tab` naming one of your declared tabs. Declare up to 30 targets; unknown keys are
refused when you sync. The agent sees the targets in `agnes app agent-info` and the
`data_app_agent_info` tool, and runs one with `agnes app ui run <slug> <target> --param
name=value` or the `data_app_ui_command` tool, audited as an instance setting
without its parameters.

The command reaches the app only while the person has it open in Agnes (**Open in
Agnes**). The agent waits about 15 seconds for the answer, which is `done`, `failed`,
`declined`, `timeout` or `no_viewer`; with no open view the agent gets a link to the app
to hand to the person. From a chat that has just shown the app card, Agnes first waits up
to 8 seconds for the card to load before answering `no_viewer`. A `timeout` means the app did not
confirm in time, not that nothing changed: the agent reads the object again before it reports.
Commands wait at most a minute and only the person they are for
receives them.

Targets that are not destructive (navigate, open, fill and an ordinary click) run in the
Ask panel without an approval card, through the `data_app_ui_step` tool or
`agnes app ui run --non-destructive`; Agnes refuses a destructive target on that path with
`409 ui_target_destructive`. A destructive target is never run on its own: the page shows "<agent> wants to: <description>"
with **Allow** and **Decline** above the Ask panel, and only Allow passes the command to the
app. A confirmation dialog inside the app stays a human step; an agent cannot press it.

The page talks to the app through `postMessage`, with the app's own address as the target.
The app receives `{"type": "agnes:command", "id", "target", "kind", "parameters"}` and
answers the page with `{"type": "agnes:command-result", "id", "ok", "message", "result"}`,
using the same `id`, within 12 seconds; otherwise the command is reported as failed.
Only the framed app's answer is accepted. `message` is up to 500 characters and `result`
is optional JSON up to 16 KB; the agent treats both as untrusted data.

A worked example for an app that tracks the cost of AWS virtual machines:

*(Technical example omitted from the public copy.)*

Describe what the app shows and how its numbers are read; do not write the
rules an agent applies. A rule such as "delete a machine after 30 idle days"
belongs in the agent's own instructions, not in the app: the app says how many
days a machine has been idle and where the thresholds are, and the agent
decides what to do about it.

After a deploy that changes the file, use **Sync description** on the app page
or `agnes app agent-access <slug> --sync` (the `data_app_agent_access_sync` tool in
a chat). A file that is not valid is not synced, and the reasons are listed: the
app page names the item and what to change, for example an action that has no
`path`. Sync reads the description from the version of the app that is running, so
a file that is only in a draft or in a commit you have not deployed is reported as
missing; deploy the app first. An app hosted from an external repository has no
description Agnes can read.

## Sending notifications from your app to the Inbox

An app can tell its owner, or the admins, that something happened: a check failed, a report is
ready, a payment waits for approval. Each one is an **app notification**, an item in the
Inbox that opens the app. It is not an [alert](#alerts-for-your-app), which Agnes
sends about a deploy or an error. It is part of agent access to data apps, so it works once an
admin has turned that on.

The app sends it itself, from its own code or from a [scheduled job](#running-jobs-on-a-schedule),
with its own token (the a server setting variable, which the running app and every job run have):

*(Technical example omitted from the public copy.)*

- **`key`** (in the path) is the app's own stable name for the thing, such as a document number.
  Sending the same key again updates the same Inbox item and reopens it if it was closed, so a job
  that runs every hour does not pile up copies.
- **`to`** is `owner` (the default), `admins`, or a list of email addresses, such as
  `"to": ["dana@example.com", "lee@example.com"]`. `admins` is allowed only for an app an admin owns.
  A list names up to 50 people, and each one must be someone the app is shared with: its owner, a
  collaborator, or a person or group it is shared with. If any email is not, nothing is sent and the
  answer is `422 notification_recipients_not_shared` with the refused emails. Closing the key closes
  it for everyone it went to, so once one approver decides, the others see it closed too.
- **`needs_you`**: `true` counts it under **Needs you** on Home, `false` (the default)
  puts it under Updates. Use `true` only for what a person has to act on.
- **`severity`** is `info` (the default), `warning` or `critical`; `title` is one line up to 200
  characters; `body` up to 380; `tab` is a tab of the app to open.
- **Closing.** the REST API closes it when the problem is
  gone, so it leaves Needs you. Closing a key that was never sent is not an error.
  Deleting the app closes its open notifications.

From a terminal: `agnes app notifications send <slug> <key> --title "..." --needs-you` and
`agnes app notifications close <slug> <key>`. Assistants use the `data_app_notify` and
`data_app_notification_close` tools.

## Settings, secrets and environment variables

An app's owner (or an admin) can change how a hosted app runs after it was
created, without touching its code. How long an idle app waits before it goes to
sleep (from 1 minute to 48 hours, chosen from a list on the app's Settings tab), and whether it is paused or recreated, take effect straight away. Your admin can
set the longest time an owner may choose and keep pause mode for admins
(**Longest idle time an owner can set** and **Owners can choose pause mode** in
the server settings); choices you cannot make are marked in the list, and an
admin can set them for you. An app that already has such a setting keeps it. A
paused app keeps its memory only for a while: after **Free its memory after**
(4 hours unless your admin changed it) it is removed, and its next visit starts it
again, as a recreated app does. You can choose a shorter time for your app; only
an admin can keep a paused app's memory longer than the instance allows. Plain
environment variables and the app's size become part of the container, so they
apply on the app's next deploy; Agnes tells you when a redeploy is
needed.

An app's **size** decides how much memory and processor it gets. There are four
sizes: Xsmall (512 MiB memory, half a CPU), Small (1 GiB, 1 CPU), Medium (2 GiB,
2 CPUs) and Large (4 GiB, 4 CPUs). A new app is Small unless an administrator changed the instance default. You can always see the
size of your app on its Settings tab, but only an administrator can change it
(`agnes app set <slug> --size medium`), so ask one if your app needs more.

Anything sensitive, such as an API key for another system, is a **secret**, not
an environment variable. A secret is stored encrypted, can be set or replaced
but never read back, and reaches the app as an environment variable of the same
name on its next deploy. Environment variables are not hidden: the owner and
admins can read them, so never put a key in one. Names starting with `AGNES_`
belong to the platform and are refused, as are the proxy variables such as `HTTP_PROXY`. A name uses letters, digits and underscores, does not start with a digit and has at most 64 characters; the command checks it before it asks the server.

*(Technical example omitted from the public copy.)*

In the web chat you never type a secret into the conversation. When an app needs
one, the assistant shows a card with a secure form: the value goes from your
browser straight to the app's encrypted secrets and never reaches the chat or the
assistant. The form asks whose token it is. A **service token** belongs to a team
or a technical account and keeps working when people leave, so the form
recommends it; a **personal access token** makes the app act as that person and
stops working when they leave or lose access. The audit log records who set or
replaced the secret and who owns the token, never the value. After saving, the
card offers to redeploy the app, because a running app keeps the old value until
then. The owner, a collaborator or an admin can use the card, the same people who
can set secrets on the app's page or with `agnes app secrets set`, which also
takes `--token-kind service|personal` and `--token-owner "<name>"`. The assistant
can also change plain settings and remove a secret for you.

## Cookies an app receives

By default an app receives **no cookies** from the browser: the platform keeps its own sign-in
cookies away from the app, and the app's own cookies are not sent back either. An app that
needs cookies (a Flask or Streamlit session, a saved preference, a CSRF token in a form) can
ask for them.

Open the app's **Settings**, then **Cookies**, and list the name prefixes the app should
receive, one per line, for example `myapp_`. The app then gets back only the cookies it set
itself whose name starts with one of those prefixes. Name the app's cookies to start with the
prefix, or set the cookie name in the framework's settings. Cookies used to sign people
in (`access_token`, `session`, `web_csrf`, names starting `agnes_` or `adp_preview`) never
reach the app, and a prefix that could match one of them is refused. A prefix is 3 to 32
characters long (letters, digits, `_`, `-`, `.`), and an app can list up to 10. From the
command line use `agnes app set <slug> --cookie-prefix myapp_` (repeat the option for more) or
`--no-cookie-prefixes` to pass none.

Each cookie is tied to the app that set it: the browser stores it under the app's name plus a short
suffix that the platform adds and removes, so an app never sees cookies left by an earlier app
that used the same address. The app itself sees its own plain names. A script running in the
browser that reads an instance setting sees the suffixed names.

### Example: Flask

Flask's session cookie is called `session` by default, which is one of the cookies that never
reach an app, so rename it and list the new prefix:

*(Technical example omitted from the public copy.)*

In **Settings → Cookies** add one line, `myapp_`. Flask then gets its session back on every
request. On an instance where apps have no address of their own, the preview in the chat opens the
app under `/apps/<name>/` on the main address, and a cookie whose `Path` points outside
`/apps/<name>/` is dropped. There also set `app.config["SESSION_COOKIE_PATH"] = "/apps/<name>/"`.
On the app's own address this is not needed, and a path set this way works there too.

### Example: Streamlit

Streamlit names its cookies itself and the names cannot be changed. Its XSRF cookie is
`_streamlit_xsrf` (on by default; file uploads and forms need it back), and sign-in with
Streamlit's own login uses `_streamlit_user` and `_streamlit_user_tokens`. In **Settings →
Cookies** add one line, `_streamlit_`. An app that uses none of these (no uploads, forms or own
login) needs no cookies.

## Seeing how often an app is used

An app's owner, its collaborators and admins can switch on **Usage tracking** for a hosted app,
from the Usage section of the app's page or with `agnes app set <slug>
--usage-tracking`. It is off until you turn it on, and it needs the Postgres
backend. While it is on, Agnes counts an **open** each time a signed-in
person loads one of the app's pages, at most once per person per 15 minutes.
Images, scripts, background requests and the "starting" page of a sleeping app
are not opens, and the app itself is not told anything.

The Usage section shows the number of opens, how many different people opened
the app, when it was last opened, a day-by-day count and who opened it. Only
the owner, collaborators and admins see these numbers, and the same two numbers appear on the
app in the Apps list (turn on the **Opens** column under **Display**). Agnes keeps one counter per app, day and person, not
a log of every visit, and deletes the counters with the app. Turning tracking
off stops counting and keeps what was already counted. Tell the people who use
your app that opens are recorded under their name while it is on.

Unless your administrator has turned off **Count opens of artifacts and apps**, Agnes
counts the opens of every hosted app, whether or not usage tracking is on, and
everyone who can see an app sees its number of opens and of different people in
Apps. Usage tracking then decides only whether
names are kept: **Who opened it** lists only opens counted while tracking was on,
so nobody is named for opening an app whose tracking was off.

While **Count opens of artifacts and apps** is on, the Usage section and
`agnes app usage` also list each page of the app (for example `/tab-1` and `/tab-2`) with its opens,
different people, the share of the app's people who opened it and when it was last opened, so you can
see which pages are used and retire the rest. Only pages the app's own server serves successfully are
counted: a view that the app switches in the browser, such as `#/tab-2`, is not seen. Query strings and
fragments are not kept, and upper case is folded to lower case. Only the first part of the path counts, so `/customers/acme` is
counted as `/customers`. A number or id shows as `:id`, and a part with anything other than letters, digits and `.-_~`
(an e-mail address, say) shows as `:other`. Agnes keeps at most 200 different pages per app, replacing the
least opened when a new one arrives, and drops pages not opened for a year. Each page counts an open once per person
per 15 minutes on its own, so the pages' opens can add up to more than the app's opens. Opens before the switch was
turned on are not counted per page.

Unless your administrator has turned off **Count opens of artifacts and apps**,
admins see opens, different people and last opened for every app on the Apps page
of the Activity center, for the window chosen at the top of it. They can search
that page, filter it by owner or by opened and not opened, and order it. It shows
counts, not the names of the people.

Separately from usage tracking, every signed-in visit to an app is written to the
audit log, at most once per person per 15 minutes, whether the app is opened on
its own address or under `/apps/<slug>/`.

```bash
agnes app set <slug> --usage-tracking      # start counting (--no-usage-tracking stops)
agnes app usage <slug> --days 14           # opens, unique viewers, per day and per person
```

The chat assistant can switch tracking on or off and read the numbers for you.

## Seeing what an app's queries cost

The app's page has a **Query cost** section under Usage. Pick Today, Yesterday, Last 7 days, Last 30 days or Last 90 days. It shows how long the app's queries ran in total, how many queries it ran (and how many failed), how much data they scanned, and a chart of query time by person. For BigQuery it also shows how much data was billed. The owner, collaborators and admins see it.

Query time, queries and data scanned are shown for every source. Data billed appears only when BigQuery billed data for the app's queries, because other sources do not report it. It is not a price: Agnes shows consumption, not dollars, so multiply it by your own rate if you need a cost.

The chart splits by person only for an app whose data identity is **viewer**. An app that reads data as its owner runs its queries as the owner, so its usage shows under the owner; queries from before it was switched still show the people who ran them. It counts queries the app ran, including on Agnes's own internal tables. Repeated requests the app's query cache answers run nothing and are not counted again. Queries sent before Agnes began tracking query cost are not counted.

The chart and the command name the people behind the queries, and the owner, collaborators and admins see them. Tell the people who use your app that its queries are recorded under their name while tracking is on.

```bash
agnes app query-cost <slug> --period last_7_days   # also: today, yesterday, last_30_days, last_90_days
```

The chat assistant can read the same numbers for you.

On BigQuery, each of the app's jobs also carries a `data_app` label with the app's name, so the cost can be read in your Google Cloud billing export as well.

## Sleeping and waking

An app that nobody has used for a while goes to sleep to free up resources.
The next visit wakes it: you see a short "starting" page, and the app loads
by itself once it is ready, running the version you last published (an app from
an external repository runs the latest commit of its branch whenever it starts
afresh). A program
that calls the app instead of a browser, such as an MCP client or a script,
wakes it the same way. While the app starts, its requests get the answer 503
with `{"status": "waking"}`, and once the app is ready the next request
reaches it.

An app can serve its own MCP server, and an admin can add it as an MCP source.
A tool call through such a source counts as the app being used, so daily use
keeps it from going to sleep, and a call that arrives while the app sleeps starts
it and waits until it is ready before the call is sent. This holds for the app's
internal address (`http://agnes-dataapp-<slug>:8888/...`, on Kubernetes
`http://agnes-dataapp-<slug>.<work namespace>:8888/...`) and for its public
address. The wait comes before the call is sent and never causes the call to be
sent again. It lasts at most three minutes, or less when the caller (for example a
workflow step) gives the call a shorter time; if the app is not up by then, the call
fails without being sent and can be made again. If the app is stopped or has failed, the call fails with
a message that says so and does not start it. An admin who adds such a source is
the one who decides that people allowed to use the source may keep that app awake
through it, even when they could not open the app themselves. Keep
anything that must last — such as submitted answers or uploaded pictures — in
app-owned tables or files (above), not inside the app itself.

When the server that runs the apps restarts or is rebuilt or replaced, an app
it stopped goes to sleep instead of failing, and its next visit starts it again
the same way it wakes from sleep. A pause-mode app starts afresh then, so its
in-memory state is lost. The same holds when putting an app to sleep or waking it
takes the server longer than Agnes waits but still finishes: the app ends up
asleep or running, not failed. While Agnes cannot tell whether the app went to
sleep, the app stays shown as running with a note that says so, and Agnes tries
again by itself; a visit starts the app if it did go to sleep. An app that crashed is shown as failed and needs a
redeploy.

An always-on internal app, or an internal app using pause mode, restarts briefly
about once a year to renew its credentials. A pause-mode app loses its in-memory
state during that restart. A draft, an external-repo app, or an app whose live branch has a commit
that was never deployed must be redeployed within a year or its data access stops. Existing credentials keep working until
they are replaced.

### Faster starts on Kubernetes

On an instance that runs on Kubernetes an app starts on a fresh disk, so every start installs its dependencies.
To shorten that, Agnes saves the installed dependencies once the app is ready and restores them at the
next start, a wake after sleep or a redeploy, as long as the app's runtime image and its dependency files
(`setup.sh`, a server file, an instance setting, `requirements*.txt`, `package.json` and the JavaScript lock files) are
unchanged at the deployed version. A draft uses the saved dependencies of the app it was made from. The first
start after a change installs normally and saves again. If the saved copy is missing, damaged or too big, the
app simply installs as before; nothing fails, it only starts more slowly.

The saved copy is only kept while it actually makes the start faster. Agnes measures how long the first
start takes to install and to become ready, and how long a start with the restored copy takes; when restoring
is not clearly faster (for example a small app whose install takes a second or two) it drops the copy and that
version of the app always installs. A Python app's environment lives in `~/.cache/agnes-venv`
(`UV_PROJECT_ENVIRONMENT`), so `uv sync` and `uv run` find it there; start your app with `uv run`, not with a
path into `.venv`. A scheduled or manual job always
starts without it. Deleting the app deletes its saved copy, and a copy no start has used for 30 days is
removed.

Your admin tunes this under an instance setting, in the server settings (Integrations) or the instance
configuration: `max_bytes` (the
largest saved copy, 1 GiB by default; a bigger one is not stored), `restore_wait_seconds` (60: how long a start
waits for the copy before it installs), `save_wait_seconds` (900: how long the save waits for the app to
become ready), `retention_days` (30) and `restore_rate_mb_s` (30: the restore speed assumed until the first
restore has been measured). A change applies from the next start.

## Linking an app that runs elsewhere

You can also list an app that is hosted somewhere else — a BI report, a
static site, an existing internal tool — so it appears in the Library with a
description and the same sharing controls. Agnes hosts nothing for a
linked app; it only records where it lives and who may find it.

Deleting a linked app removes it from the Library and removes its
collaborators, but keeps the groups that can open it. Those groups get it
back only when an MCP server lists the app again under the same name; an app
you link again by hand under that name starts shared with nobody. To stop
sharing it, remove those groups before you delete it.

When a connected MCP server lists apps of its own, an admin can catalog all
of them at once on Linked apps: choose the server, read
its app list (and, if Agnes guessed the wrong columns, name which ones
carry the app id, URL and name), turn off the apps that should stay out, pick
the groups that get the rest, and publish them to the Library. Reading the
list catalogs the apps but shares nothing; only the groups you grant see
them. Reading again later keeps the apps you turned off turned off. An MCP
source's own page shows **Apps this server lists** when the server lists apps;
**Publish its apps** opens Publish apps with that server already chosen.

## Best practices

- **Start from a question, not a layout.** "Which regions are falling
  behind this quarter?" leads to a better app than "a dashboard with four
  charts".
- **Keep it small.** One app, one job. Several focused apps are easier to
  build, share and maintain than one that does everything.
- **Use the organization's definitions.** Ask Agnes to use the
  canonical metric definitions (see
  [Metrics, definitions and the glossary](metrics-and-definitions.md))
  so the app agrees with every other report.
- **Check the numbers in the preview** against a figure you already trust
  before you publish.
- **Think about who sees what** before sharing: owner mode publishes your
  view of the data.
- **Never put passwords or keys in the app's code or its environment
  variables.** Store them as secrets (above); the app reads them as
  environment variables.

## For technical users: CLI

*(Technical example omitted from the public copy.)*

`agnes app deploy` reports what actually happened. **running** means the app
passed its health check and is serving. **deploying** means it is still
coming up — a first deploy installs and builds, which takes a minute or two —
so add `--wait` to block until it serves. An app that was never deployed
shows **not deployed**. If the app's container exits during
the deploy, the command fails and the app shows the state **error**; read
`agnes app logs <slug>` to see why.

`agnes app share` sets the **complete** list of groups each time, so name
every group that should keep access. A hosted app's code lives in a git
repository Agnes keeps for it; `agnes app git-credential <slug>` gives
you a URL with an embedded push credential valid for 24 hours and limited
to this app's repository. The **Code** section of the app's page gives the
same push address when you choose **Get push address** (see
[Pushing code to an app](#pushing-code-to-an-app)). A local
agnes MCP server signed in with a personal access token also returns an
embedded credential; one minted by a personal access token is revoked with
that token.

Inside the Agnes chat sandbox git goes through a credential-free relay,
so no push credential is handed to the conversation. An MCP client connected
through OAuth (a connector) gets a repository URL without an embedded
credential; a client configured with a personal access token gets the 24-hour
credential instead. Git asks for credentials: the username can be anything,
and the password is your Agnes personal access token, optionally stored in
your git credential helper. You can also run `agnes app git-credential <slug>`
in a terminal. Never paste your token into chat.

An admin who does not own an app cannot get its push credential through a
connector or the Agnes chat engine, even if they are also a collaborator on
it. Use `agnes app git-credential <slug>` or the app's **Code** section
instead.

## When the host is full

An administrator can enable a shared host memory reserve for data apps and chat
sandboxes. When the host cannot safely admit another app, starting or replacing
it is refused. Existing running apps are kept. Ask your administrator to review
host capacity or stop unused workloads before retrying; a paused chat can still
occupy memory.

## Require approval before publication

For an already deployed hosted app with an internal Git repository, open the app and choose **App settings → Publication approval**. An administrator can set the initial approver group here. Save the draft, then choose **Request approval**. A member of the group who can open the app can review the exact submitted revision in **Publication approval** and record how it was checked. The reviewer signs in with their own account and must be independent of both the requester and the contributors. The existing revision stays live while the request awaits review. Traffic pauses during publication until the new revision is ready and its scheduled jobs are saved. The history shows the review decision. The deployment history shows the delivery result. The workflow supports code and scheduled job changes. It holds live data identity, environment, secrets, table definitions and audience changes for a separate administrative change.

Changing the approver group or turning off an active rule requires a second administrator to approve the request in the same section. The existing rule stays in effect while the request is pending. The rule history records the reason and the reviewer’s decision. You can withdraw your own pending request to keep the current rule.

Automatic resizing pauses while approval is required. An editor can stop the app and start its last published revision.

### Apps that rely on Ontology

When your instance uses Ontology, you can declare the rules and bindings a release needs in a server file beside `tables.json`. Set `version` to 1. In `requires`, list one to sixteen addresses returned by the ontology. In `records`, list each local table once, or use an empty list if there are none.

Before a new live revision is installed, the server checks the exact commit. The deployer must be able to read each current confirmed entry. Ask the steward to review any changed evidence first. The declaration grants no access. A private draft can still preview a proposal.

Use local tables for transactions. The check flags explicit table or column names such as `people`, `team_owner` and `approval_threshold`. It cannot detect arbitrary synonyms or lists hidden in source code. Review those before release. Apps without a declaration skip this check.

Use a regular UTF-8 file of up to 16 KiB for the declaration and 256 KiB for the table schema. The check matches whole words separated by underscores or camel case. The reserved words are people, person, persons, employee, employees, staff, approver, approvers, owner, owners, threshold and thresholds. For example, replace a copied owner column with the key of the business record and resolve its owner when needed. If the field means something else, use a specific term such as the account reference.

The check covers new releases from the built-in repository, including mirrored external revisions, approved releases and rollbacks. It checks dependencies at release time. Restarting a stopped app at its last successful revision skips revalidation if the last 20 deployments still show that success. A failed first release must pass the check again. Always consult the current rule before acting.
