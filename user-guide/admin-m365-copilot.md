# Admin guide: importing Microsoft 365 Copilot conversations

Let Agnes learn from your people's Microsoft 365 Copilot chats the way it learns from Claude Code and Codex sessions. What to create in your Microsoft tenant, what to enter in Agnes, how to limit who is imported and how often.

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

- Every Copilot conversation that Microsoft keeps for a person with a
  **Microsoft 365 Copilot** license, in the apps Microsoft exports: Microsoft
  365 Copilot Chat (work and web), Copilot in Teams, Word and Excel, and
  Copilot Cowork.
- The person's prompts and Copilot's answers, with their time. Microsoft does
  not export token counts or the model, so these sessions show no usage or
  cost.
- Not imported: agents built in Copilot Studio, people without a Copilot
  license (Microsoft keeps nothing to read for them), and people who have no
  Agnes account. Agnes never reads anyone's conversations unless they
  have an active Agnes account and fall within the scope you set.

## 1. Create the app registration in your tenant

A tenant administrator does this once, in the Microsoft Entra admin center. If that is someone
else, **Copy request for your Entra admin** on the card copies these steps for them.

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
at once, and the card updates when it finishes.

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
an instance setting and an instance setting.

## 3. Choose who and how often

The card shows what is in force under **Imports** (how often) and **Who** (the limits). Both open **Advanced settings › Microsoft 365 Copilot** on the same page, where you change them. Leave a list empty for no limit.

| Setting | What it does |
|---|---|
| Import every | Minutes between imports, 5 to 1440 (default 15). Each run reads only what is new since that person's last import, plus one hour of overlap so nothing written late is missed. |
| First import reads | Days of history the first import of each person reads, 0 to 90 (default 7). With 0, a person's import starts when they come into scope and reads nothing from before. |
| Microsoft 365 sign-in domain | Empty: a person's Agnes email is their Microsoft 365 sign-in. If they differ only in the domain, enter the Microsoft 365 one, for example `contoso.onmicrosoft.com`. When two Agnes accounts would get the same sign-in this way (`someone@example.com` and `someone@example.com`), neither is imported, since the conversations can't be told apart. |
| Only these Agnes groups | Only members of the groups you pick from the list. |
| Only these Entra groups | Only members of these Entra groups, by the object ID shown on the group's Overview in Entra (needs GroupMember.Read.All and User.ReadBasic.All). |
| Only these people | Only the people you pick from the list. |
| Only these Microsoft 365 Copilot apps | Only the apps you pick, such as Microsoft 365 Copilot Chat or Copilot Chat on the web. The list grows with the apps your people used in earlier imports; you can also type an app class such as `IPM.SkypeTeams.Message.Copilot.Word`. |

A person must pass every limit you set. Changes apply from the next run, with no
restart. Changing the tenant ID starts everyone over: the first import from the
new tenant reads the configured history again.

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

To turn it off for good, remove the client secret on the card (or
`agnes admin m365-copilot secret clear`), or empty the tenant ID. Sessions already
imported stay; delete them like any other session.
To stop Microsoft from allowing the access at all, remove the app registration
or its consent in Entra.
