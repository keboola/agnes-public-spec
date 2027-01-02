# Access control and identity

## Summary

Agnes authorizes every request on the server, on every surface, from the caller's identity and group memberships. The model has deliberately few moving parts: an **Admin** group for instance administration, flat **resource grants** of the form "this group may use this resource" for everything else (data packages, Collections, memory domains, plugins, agents, data apps, artifacts and other resource types), and **abilities**, grants that hand one part of the admin work to a group that is not an admin group. On top of table grants, admins can attach **row and column access policies** that filter what each caller sees. People sign in through the organization's identity provider; groups can be synced from it. Agents act with a strictly narrower authority than the people they work for, recomputed on every request.

## Who uses it

| Role | What they do |
|---|---|
| Administrator | Creates groups, grants resources, configures sign-in and group sync, attaches row and column policies, offboards people, revokes tokens. |
| Super admin (optional mode) | Decides who is an admin and holds the rights to read transcripts, read everyone's audit log and bypass row policies. |
| Ability holder | Does one part of the admin work, such as feature switches, the data catalog, people or groups, at View or Manage, without being an admin and without a way to raise their own access. |
| Resource owner | Shares their own Collections, artifacts, agents and apps within the limits the instance allows. |
| Any signed-in person | Sees only what their groups grant; can check their own effective access and see why a table shows no rows. |
| Identity / IT admin | Registers Agnes in the identity provider and assigns who may sign in. |

## What you can do

### Groups and grants

- Two system groups: **Admin** and **Everyone** (every account joins at creation); with super admin mode on, a third, **Super admin**.
- Grants are `(group, resource type, resource)`; a person's access is the union over their groups. There is no hierarchy, inheritance or negative grant, so access is deterministic and easy to explain. To express "everything except one table", split the package.
- A grant can be scoped to **everyone on the instance**, including accounts in no group; this is withheld for resource types where it is not a coherent audience.
- Data packages and memory domains can be granted as **Automatic** (always in the person's stack) or **Optional** (the person adds it).
- Collections are granted at **Reader** or **Editor** level; owners keep rename, delete and re-share.
- **Abilities** give a group one part of the admin work at View or Manage (see [Administration](administration.md) for which parts). The admin work can be given to any group except Everyone and the group that already holds it, a directory-synced group included, and never as a grant to everyone; the Admin group (the Super admin group when super admin mode is on) holds every ability that needs no separate grant, and the Access picker shows those as already held; the everyday abilities (default agent, Custom agents, Build apps, Create artifacts, Create workflows and Agent computers) can be given to Everyone, and every instance gives Everyone the last three, so nothing changes until an admin takes one off Everyone and gives it to chosen groups. A holder uses an ability on the web, the CLI and API, the Claude connector and in their own web chat, exactly where an admin is let in, and never through an agent's sandbox or while an admin has paused their admin rights. A holder can never give an ability or level they do not hold, give anything to a group they are in, change their own memberships, change the Admin group, or act on an admin's or a protected account.
- Authoring hosted apps is a capability of its own, separate from reading them; app collaborators and app-owned tables have their own rules, and granting an app never grants its tables.
- **Access by person** shows exactly what someone reaches, including how many rows each row policy leaves them, before you tell them anything.
- **View as** lets an admin open Agnes read-only as a person to check their access; entering, leaving and the records opened while viewing are audited.

### Group membership sources

| Source | Behaviour |
|---|---|
| Added by an admin | Through the web, CLI or API; the only memberships that can be removed in Agnes. |
| Google Workspace | Refreshed when the person signs in; a membership removed in Workspace is dropped at the next refresh. |
| Microsoft Entra ID | Transitive group membership from Microsoft Graph; optional, off by default; read-only in Agnes. |
| Okta | Synced in the background; read-only in Agnes; an Okta admin group can confer admin. |
| System | The first admin at deployment and Everyone at account creation. |
| Directory units (in preview) | Groups that follow units of an imported HR directory. |

Each writer only manages its own memberships, so a sync never removes admin-added members or another provider's members. Revoking a synced membership is done in the identity provider.

### Sign-in and identity providers

- Google Workspace, Microsoft Entra ID, Keboola, local passwords and e-mail magic links.
- **Company sign-on (SSO)** configured at runtime by an admin, without a restart: Microsoft Entra, Okta or any OpenID Connect provider. The admin can test connectivity and run a real test sign-in (showing the e-mail the provider sends, whether its domain is allowed and which account it would use) before offering the button.
- SSO is trusted only for listed e-mail domains; while it is on, addresses on those domains cannot sign in with a password or magic link, so a person removed in the identity provider can no longer start a new sign-in to Agnes through those routes.
- **Offboarding**: to end a person's existing sessions and tokens as well, an admin deactivates the account in Agnes (People). Deactivation takes effect on the person's next request on every surface. An admin can also have Agnes deactivate a leaver's account by itself when the directory, SCIM provisioning or the sign-in provider reports the person gone, with an audit event naming the source, a daily limit that stops a mass deactivation, and the last admin never deactivated. A person's page lists their groups, effective access and access tokens so offboarding runs from one place, and the Tokens page lists every personal access token on the instance.
- LDAP and SAML are not offered.
- Optional **edge identity**: an identity-aware proxy in front of Agnes can sign people in and forward a signed assertion, so a cloud AI agent reaches the MCP endpoint as the signed-in person without holding a token; Agnes never creates an account this way.

### Tokens and service accounts

- CLI sign-in issues a personal access token valid for 90 days; any token is capped at one year. Tokens are stored only as hashes, shown once, individually revocable, and listed instance-wide for offboarding.
- A token's **surface** narrows authority: a workspace or connector token behaves like the person's own analyst view (no admin reach, filtered by row policies even for admins); an unknown surface fails closed to the narrow one.
- **Service accounts** for automations hold their own grants and tokens, can never sign in interactively, and can never be added to the Admin group.
- A service account's token can be set up by an admin for one named person to create from their own sign-in (a **token pickup**, in preview): the admin decides what it may do, how long it lasts and until when the person may renew it, the value is shown only to that person, once, and no token outlives the renewal date.
- An authorized admin can connect an MCP assistant through browser sign-in using a service account. The connection follows the account's current permissions, survives the admin leaving and can be revoked from the account's token list.
- Durable credentials can only be minted from an interactive session.

### Row and column access policies

Available once an admin turns the option on in instance settings.

- An admin writes one policy in SQL for a registered table, using the caller's e-mail, user id and **live** group membership. Every server-side read (queries, catalog preview, snapshots, schema, MCP tools, agent queries) applies it. It can filter rows, exclude columns and mask values.
- Mapping tables let a policy look up who may see what from data the organization already maintains.
- One authored policy is enforced on synced tables and on BigQuery, Snowflake, Databricks and Keboola live tables alike.
- Policies apply only to tables that never leave the server (live or server-only). Agnes refuses to attach a policy to a distributable table, refuses to make a policied table distributable again, and refuses a second unpolicied registration that points at the same physical source, including through a materialized query.
- **Disclosure, not silent filtering.** Every result that touched a policied table says so (a scope field in API and MCP answers, a scope line in the CLI), agents are instructed never to present a filtered total as organization-wide, and analysts' workspaces list their policied tables up front. A dry run never shows policy SQL.
- **Diagnosis.** Each person can see, per table, whether a policy applies, how many rows they see and why a table is empty (empty slice, empty mapping, policy error, identity unresolvable). Admins see the same for anyone.
- **Preview before trusting.** Admins preview a policy before saving it: before and after samples and a per-group matrix of coverage and overlap.
- **Admin bypass is narrow.** Admins are unfiltered only on a full-admin browser session or token; on workspace and connector credentials, or while admin mode is paused, they are filtered like anyone else. With super admin mode on, bypass requires a separately granted Full data access right, and every bypassing read is marked in the audit log.
- **Failure is closed.** Known gaps answer less, never more.
- Time-bound rules that stop granting rows at a fixed instant are in preview.

### Agents and delegation

- An agent's effective authority is its **owner's current grants intersected with the agent's declared scope**, and additionally intersected with the **caller's own grants** when someone else runs a shared agent. It is recomputed on every request, never baked into a token.
- Agents never inherit their owner's admin rights or abilities: agent sessions are refused admin routes by principal type.
- Who the agent acts as depends on how it is reached: a scheduled run or webhook trigger runs as the owner; a person chatting with a shared agent, calling it through the agent API, delegating to it, or mentioning it in a bound Slack channel is filtered by their own access. A Slack user without a linked Agnes account is refused before any session starts.
- The agent builder discloses, before it becomes a surprise, which tables in the agent's scope carry row policies and which SharePoint Collections it reads, with the owner's visible row counts.
- A scoped or shared agent session records a point-in-time snapshot of the scope it started with (and, for a shared agent, what the caller could reach), for audit; access is still resolved again on every request.

### Optional super admin mode

- Splits the Admin role: **Content admins** run the instance; only **super admins** decide who is an admin and hand out three rights: **Transcript access** (other people's conversations and what is derived from them), **Audit log access** (everyone's audit trail) and **Full data access** (reading past row policies and SharePoint document permissions). Nobody holds Full data access without a grant, not even a super admin.
- Protected accounts (super admins and holders of these rights) can be changed only by a super admin.
- With the mode off, the Admin group holds all of these.

### Admin pause and chat admin changes

- An admin can **pause** their own admin rights in the browser; while paused they see and are filtered exactly like an ordinary member. The pause and resume are audited.
- Where the instance enables it, an admin's own web chat can make admin changes by category: **Allow**, **Ask** (an approval card only the admin can answer in their own browser) or **Deny**. Token and password creation, reading others' conversations, approvals, spending and changes to this feature's settings never work from a chat. An optional check makes every change wait for confirmation after the chat has read content from untrusted sources.

## Governance and security

- **Authorization is never delegated to the agent.** The sandbox and the agent are trusted for nothing; the server re-derives authority on every request.
- **What Agnes does not govern:** the inside of connected systems. A connection reaches its source as the configured principal, and that principal's permissions are the boundary upstream; Agnes's own audit trail keeps per-person attribution when many people read through one service account.
- **Existence is not leaked by name.** A refused caller learns only that the id they sent exists, never the object's name; self-service diagnostics answer identically for a missing table and one the caller cannot see.
- **One organization per instance.** Users are separated by grants, per-user workspaces and per-session sandboxes; separate organizations run separate instances.
- **Grant changes are audited**, including who granted what to whom, and when Agnes writes an audit entry for a request an ability let through, the entry names that ability.

## Available on

| Surface | Capabilities |
|---|---|
| Web app (admin) | Access workspace (groups, grants, access by person), People, Tokens, Instance settings (sign-in, SSO, group sync, policies option), Tables (policy editor and preview), view-as |
| Web app (everyone) | Profile with effective access and table policy diagnosis, Share dialogs, Request access; ability holders see the admin pages their abilities open |
| CLI | `agnes admin` group, grant, user, token, service-account and policy commands; `agnes auth` login, whoami, token list and revoke |
| MCP | Effective-access tool for every caller; admin access-picture tools; ability holders see the tools of their abilities where those have tools |
| REST API | Groups, grants, users, tokens, service accounts, effective access, policy preview |

## Deployment notes

- The first admin is seeded at deployment; everything else is configured live from the admin pages without restarts.
- SSO needs a place to store the client secret (the instance vault key); without it the card reports that it cannot be set up yet.
- Everyone-scoped grants, service accounts, per-table enforcement overrides and several identity features require the Postgres application-state backend.
- Group sync from Microsoft Entra ID and Okta is optional and stays off until an admin enables it.
