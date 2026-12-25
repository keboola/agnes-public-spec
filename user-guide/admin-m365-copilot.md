# Admin guide: importing Microsoft 365 Copilot conversations

Let Agnes learn from your people's Microsoft 365 Copilot chats the way it learns from Claude Code and Codex sessions. How to connect your Microsoft tenant with the provided app or your own app registration, how to limit who is imported and how often.

Audience: administrators.

People who work in Microsoft 365 Copilot teach and correct it all day, but none
of that reaches Agnes: when Copilot uses the Agnes connector it sends
only its tool calls, never what the person asked or what Copilot answered.

The Microsoft 365 Copilot import closes that gap. On a schedule you choose, as
often as every 5 minutes, Agnes reads the new Copilot conversations of the
people you choose from Microsoft Graph and stores each one as a session. From
there it is handled like a Claude Code or Codex session sent over OpenTelemetry:
session sensitivity rates it, session analysis finds what people taught or
corrected, and the Brain turns that into knowledge. The person sees the
conversation among their own sessions and can mark it private.

## What is imported

- By default, only the Copilot conversations that used Agnes: a
  conversation is imported once Copilot called a Agnes tool in it, with
  every turn of it, also the turns before that call. Conversations that never
  called Agnes are not stored, not even for a while. A conversation
  Agnes already stored (imported before you turned the setting on, or
  before this version) keeps getting its new turns; to remove those, delete
  the person's imported sessions (see below). Turn off **Only
  conversations that used Agnes** to import every conversation.
- What Microsoft lets the app read does not change with that setting: its
  permission still lets it read every Copilot conversation of the people in
  scope. The setting limits what Agnes stores, not what Microsoft allows.
- Agnes tells the two apart by the request ID Copilot sends with each
  tool call. Only calls from your connected tenant count, made with the same
  person's Agnes account that the import matches to their Microsoft
  login, and Agnes keeps the IDs for 120 days. Conversations from before Agnes began recording
  them (or older than 120 days) are not matched, so they are not imported
  while the setting is on.
- Every Copilot conversation that Microsoft keeps for a person with a
  **Microsoft 365 Copilot** license, in the apps Microsoft exports: Microsoft
  365 Copilot Chat (work and web), Copilot in Teams, Word and Excel, and
  Copilot Cowork.
- The person's prompts and Copilot's answers, with their time. Microsoft does
  not export token counts or the model, so these sessions show no usage or
  cost.
- The Agnes tools Copilot called to answer each prompt, inside that
  prompt's turn: each call's name, whether it failed, and how long it took.
  Agnes keeps no call arguments, so the session shows none. For a
  successful lookup of a metric or a business term it keeps the ID of the
  definition it returned, in the audit log and in the session, so
  Session analysis counts the definition as used or
  not. It keeps neither what was typed nor the definition's text. Lookups made
  before this version have no ID and do not count. Microsoft
  sometimes stamps a prompt only when the answer is ready, so a turn starts at
  its first tool call when that is earlier. Active time (Time spent on
  Adoption) runs from there to the answer, plus the gaps between turns of up
  to 10 minutes.
- Not imported: agents built in Copilot Studio, people without a Copilot
  license (Microsoft keeps nothing to read for them), and people who have no
  Agnes account. Agnes never reads anyone's conversations unless they
  have an active Agnes account and fall within the scope you set.

## 1. Connect your tenant

The recommended way is your own app registration: you create it in your tenant,
so the access belongs to an app your organization owns. When whoever runs your
server also offers a **provided app**, you can use it instead: a Microsoft admin
of your tenant connects it with one sign-in, and you keep no app registration or
secret of your own
([Using the provided app instead](#using-the-provided-app-instead)).

### Using your own app registration

A tenant administrator does this once, in the Microsoft Entra admin center. If
that is someone else, **Copy request for your Entra admin** on the card copies
these steps for them.

1. **App registrations › New registration.** Name it, for example
   "Agnes Copilot import". Single tenant. No redirect URI.
2. **API permissions › Add a permission › Microsoft Graph › Application
   permissions**, add **AiEnterpriseInteraction.Read.All**. Add
   **GroupMember.Read.All** and **User.ReadBasic.All** too only if you will
   limit the import to Entra groups (below): the first lists a group's
   members, the second reads their sign-in names.
3. **Grant admin consent** for your organization. Microsoft grants this
   permission for the whole tenant; there is no way in Microsoft 365 to limit
   it to some people, so the limits below are what keeps the import to the
   people you choose. Only a Global Administrator or a Privileged Role
   Administrator can grant consent to Microsoft Graph application permissions.
4. **Certificates & secrets › New client secret.** Copy the value now; it is
   shown once. Note its expiry date: the import stops when it expires.
5. From **Overview**, copy the **Directory (tenant) ID** and the
   **Application (client) ID**.

### Using the provided app instead

The card offers **Use the provided app instead** only when whoever runs your
server has set one up. The provided app is registered in their tenant; nobody
types your tenant ID. Microsoft tells Agnes which tenant it is:

1. Choose **Use the provided app instead**, then press **Connect with
   Microsoft**. Any admin may press it, also when only super admins change
   the server configuration. The person who signs in at
   Microsoft next must be a Global Administrator or a Privileged Role
   Administrator of your tenant, and a member of it, not a guest. The sign-in
   finishes in the browser that pressed **Connect with Microsoft**, within ten
   minutes. When that admin is someone else, **Copy request for your Entra
   admin** copies the request for them: if they have an admin account on
   Agnes, they press **Connect with Microsoft** themselves; otherwise
   they sign in at Microsoft in your browser.
2. At Microsoft, they accept the app's permissions for your organization:
   **AiEnterpriseInteraction.Read.All**, and **GroupMember.Read.All** and
   **User.ReadBasic.All** when you limit the import to Entra groups.
3. Microsoft asks them to sign in once more. Agnes checks Microsoft's
   signed answer: which tenant they signed in to, that they administer it and
   that they are a member. Only then is the tenant connected, and the connection
   is tested at once. The card names the tenant, who proved it, their role and
   when.

The import reads nothing until a test of the connected tenant passes.
**Disconnect tenant** on the card stops it, also an import that is running;
connecting again needs a Microsoft
admin of the tenant to sign in again. The consent stays in your tenant until
your Entra admin removes the app under Enterprise applications.

## 2. Enter it in Agnes

Open **Admin › Instance settings › Integrations** and find the
**Microsoft 365 Copilot import** card:

1. Enter the **Directory (tenant) ID** and the **Application (client) ID**.
2. Paste the **client secret**. It is stored encrypted and never shown again;
   only a super admin can set or replace it.
3. Press **Test connection**. It gets a token, checks that the app has the
   permission with admin consent, and counts your own Microsoft 365 Copilot
   messages today, writing nothing. When the import is limited to Entra groups,
   it also reads the first page of each group's members, to check that each
   group exists in the tenant and that the group permissions return their names. When the connection fails, the answer says
   what to fix, including a Conditional Access policy in your tenant that blocks the app. When it works but your own sign-in has no license or is not in
   the tenant, it says so; that does not stop the import for others. You can
   test someone else only once the import reaches them (they are listed under
   People on the card).

From then on the import runs on its schedule. **Run now** on the card starts one
at once, and the card updates when it finishes. The card's **Signs in with**
says which app the import uses.

The same steps from the command line:

*(Technical example omitted from the public copy.)*

```bash
agnes admin m365-copilot test --email someone@example.com
```

```bash
agnes admin m365-copilot run
```

`secret set` asks for the value with hidden input, or reads it from
`--secret-file` or standard input. The tenant and client IDs are the settings
an instance setting and an instance setting; the provided app never
reads them. To use the provided app instead, run `agnes admin m365-copilot app
provided`, then `agnes admin m365-copilot connect`, which prints the address the
Microsoft admin opens in a browser where they are signed in to Agnes as an
admin. `agnes admin m365-copilot disconnect` disconnects the tenant, `agnes admin
m365-copilot app own` switches back, and `agnes admin m365-copilot status` shows
which app is in use and which tenant is connected. The setting behind the choice
is **App used** (an instance setting, `own` by default).

### For whoever runs the server: offering a provided app

Register one multi-tenant app (accounts in any organizational directory) in
your own tenant:

- Application permissions **AiEnterpriseInteraction.Read.All**,
  **GroupMember.Read.All** and **User.ReadBasic.All**, and a client secret.
- Under **Authentication**, a **Web** redirect URI for each server that offers
  it: the server's public address followed by
  the REST API. The card shows the exact address
  to the customer's admin under **Redirect URI**.
- Under **Token configuration**, the optional ID token claim **acct**, and
  **Add groups claim › Directory roles**, so Microsoft's answer says whether the
  person who signs in is a member and which admin roles they hold. Without
  them, connecting is refused.

Then, as a super admin:

```bash
agnes admin m365-copilot app --provided-client-id <application ID>
```

*(Technical example omitted from the public copy.)*

These are the setting an instance setting and the vault secret
`m365_copilot/provided_client_secret`. Nobody can read the secret back.
Offering a provided app changes no one's import: each customer keeps its own
app registration until it chooses the provided app and connects its tenant.
Replacing the provided app's client ID or its secret disconnects the connected
tenant, which a Microsoft admin then connects again.

## 3. Choose who and how often

The card shows what is in force under **Imports** (how often) and **Who** (the limits). Both open **Advanced settings › Microsoft 365 Copilot** on the same page, where you change them. Leave a list empty for no limit.

| Setting | What it does |
|---|---|
| Only conversations that used Agnes | On (default): import only conversations in which Copilot called a Agnes tool, as described under *What is imported*. Off: import every conversation. The card shows the choice under **Keeps**. |
| Import every | Minutes between imports, 5 to 1440 (default 15). Each run reads only what is new since that person's last import, plus one hour of overlap so nothing written late is missed. |
| First import reads | Days of history the first import of each person reads, 0 to 90 (default 7). With 0, a person's import starts when they come into scope and reads nothing from before. |
| Microsoft 365 sign-in domain | Empty: a person's Agnes email is their Microsoft 365 sign-in. If they differ only in the domain, enter the Microsoft 365 one, for example `contoso.onmicrosoft.com`. When two Agnes accounts would get the same sign-in this way (`someone@example.com` and `someone@example.com`), neither is imported, since the conversations can't be told apart. |
| Only these Agnes groups | Only members of the groups you pick from the list. |
| Only these Entra groups | Only members of these Entra groups, by the object ID shown on the group's Overview in Entra (needs GroupMember.Read.All and User.ReadBasic.All). |
| Only these people | Only the people you pick from the list. |
| Only these Microsoft 365 Copilot apps | Only the apps you pick, such as Microsoft 365 Copilot Chat or Copilot Chat on the web. The list grows with the apps your people used in earlier imports; you can also type an app class such as `IPM.SkypeTeams.Message.Copilot.Word`. |

A person must pass every limit you set. Changes apply from the next run, with no
restart. Changing the tenant ID starts everyone over: the first import from the
new tenant reads the configured history again, except for a person whose
imported sessions you deleted, who is read only from the deletion on.

## Checking on it

The card shows how many people are imported, how many sessions were imported
so far, and the last import: how many people it read and how many sessions were
new or updated. The session count opens **Activity › Analyst sessions**
narrowed to Microsoft 365 Copilot (the Surface filter); each imported session
is labelled Microsoft 365 Copilot there.

People Microsoft has nothing to read for are counted under People and checked
again once a day, without marking the card as a problem, since most tenants
license Copilot to only part of their staff:

- **Without a license**: the person has no Microsoft 365 Copilot license.
- **Not in the tenant**: no Microsoft 365 account signs in with that name. Set
  the Microsoft 365 sign-in domain if sign-in names differ from emails.

When an import fails for a person, the card says so while folded and lists
each one with the reason; it is retried on the next run.

`agnes admin m365-copilot status` prints the same, with each person's state
(`active`, `pending`, `no_license`, `not_in_tenant`, `error`) and how far they
are imported (`synced_until`).

A conversation reaches session analysis 30 minutes after its last new message,
as Claude Code sessions do.

## Pausing and turning it off

**Pause import** on the card stops the scheduled import and keeps every setting,
the client secret and what was imported; **Resume import** reads what is new since
it stopped. It is the **Pause the import** setting, so `agnes admin config` and the
server configuration API set it too.

To turn it off for good with your own app registration, empty the tenant ID or
remove the client secret on the card (or `agnes admin m365-copilot secret
clear`); with the provided app, press **Disconnect tenant**. Sessions already
imported stay.

## Deleting one person's imported sessions

`agnes admin m365-copilot delete-sessions <email>` deletes every imported
Copilot session of that person, together with what was made from them: their
usage, their sensitivity ratings, their session analysis results and the
record of their Copilot tool calls. Their
Claude Code, Codex and chat sessions are not touched, nor are copies another
instance mirrored here. Afterwards the import reads that person only from that
moment on, so nothing deleted comes back, even if you leave them out under
**Who** and add them again later, or connect another Microsoft tenant: for
that person, the import never reads anything from before the deletion. To stop
importing them at all, leave them out under **Who**. The deletion is
recorded in the audit log, and cannot be undone. When part of it fails, or
sensitivity ratings are being computed at that moment, the command names what
is left and keeps the sessions; run it again to finish. When ratings were being
computed, nothing changed at all, and the import goes on as before.
To stop Microsoft from allowing the access at all, remove the app (the
provided app under Enterprise applications, or your own app registration) or
its consent in Entra.
