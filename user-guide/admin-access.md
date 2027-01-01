# Admin guide: people, groups and access

How groups, grants and data packages decide what each person can reach, and how to check it before you tell anyone.

Audience: administrators.

In Agnes, nothing is granted to a person directly. Access works in
three steps:

**people → groups → grants on resources.**

A person can use something if any of their groups holds a grant for it.
There is no role hierarchy, no inheritance and no "deny" rule. A person's
access is simply everything their groups have been granted, added together.

Manage it all on Access. Accounts themselves live on
People. Only admins can open these pages. For the first-day
setup order, see [Admin guide: setting up your instance](admin-guide.md).

## Groups

Two groups exist on every instance and can't be renamed or deleted:

| Group | What it means |
|---|---|
| **Admin** | Members can do everything and reach everything, whatever the grants say. Keep this group small. When your operator turns on [super admin mode](#super-admins-content-admins-and-the-three-rights), it is shown as **Content admin** and no longer does everything. |
| **Everyone** | Every account joins it automatically when the account is created. A grant to Everyone reaches the whole instance. |

With super admin mode on, a third group, **Super admin**, also exists, and
the three rights described below appear among the things that can be granted.
Only super admins see that group and those rights on Access.

Create any other group you need, such as `finance`, `sales-emea` or
`data-team`. You can create one on Access, or straight
from the **+ Invite person** flow on People while you add
someone.

A group name needs at least one visible character, is at most 120 characters
and must differ from every other group's name by more than letter case: with `Finance` or the built-in
**Everyone** in place, `FINANCE` and `everyone` are refused, on create and on
rename. Groups that already share a name apart from case keep working and can
be renamed apart.

When owned groups are enabled, groups owned by service accounts appear under
**Service-managed** in the Access group list. Open a group
there to review its members and grants.

### Where members come from

Membership can come from more than one place, and Access
labels each member with its source:

- **Followed from the directory**: a unit group is made from a unit of the
  directory, and its members are the people whose directory record gives the
  full path of that unit or, by default, of a unit below it. They join and
  leave as the directory changes and cannot be added or removed by hand. On
  Access, **New group** offers **Ordinary group** or **From a
  unit** while the unit groups switch is on: pick the unit, choose **This unit
  and everything below it** or **This unit only**, and the dialog shows who
  would join now, a few names, how many people there have no account yet (they
  join when it pairs) and how many name only the unit without its path (they
  don't join until the directory gives it). Access then shows the group as
  *Directory*, says which unit it follows ("Members follow the directory: Sales
  and everything below it") and has no add or remove for members. **Change
  unit** points the group at another unit, for example after the directory
  renamed it, shows the effect first and reports who joined and left. A unit
  group can't be granted transcript access, audit log access, full data access
  or memory domain curation, because its members follow the directory rather
  than a super admin's choice; grant those to a group whose members you choose.
  Full data access also refuses any group with a synced or owned member: only
  memberships an admin added count. Rename and
  delete work as for any group. You can also use
  `agnes admin group create <name> --from-unit "Company/Sales"`; see
  [the directory guide](admin-directory.md#unit-groups).

- **Added by an admin**: on Access, on a person's own page reached from
  People, or with the CLI. Only these memberships can be
  removed in Agnes.
- **Synced from Google, Microsoft or Okta**: if your instance syncs
  directory groups at sign-in, a person's groups are refreshed every time
  they sign in. Okta groups are read from Okta in the background instead,
  about every 15 minutes while the person is active, either per person or,
  when Okta only allows reading groups, per group whose name starts with a
  chosen prefix (new matching groups appear on their own); an admin connects
  Okta on Instance settings. Those prefix groups
  appear before any of their members signs in, so you can give them access
  ahead, unless an admin turns the `okta_groups_upfront` setting off. Synced groups are
  read-only in Agnes. To remove someone from one, change the group in
  your directory; the change applies at their next sign-in or refresh. A
  group that comes from Okta is shown by its Okta name without the group
  prefix, the full Okta name is its description, and search finds it by
  either name or by its key `okta:<group id>`. Microsoft group sync is off
  unless your instance turns it on. It has two separate switches on
  Instance settings: one for Microsoft sign-in,
  one for external SSO sign-in with Microsoft Entra ID. Both put a person
  into the same groups. Microsoft Entra groups can also be read in the
  background, with an app registration an admin connects on
  Instance settings; then a change in Entra
  reaches Agnes within about 15 minutes whichever way the person
  signs in. A Microsoft group is shown by its name in Entra, like an
  Okta group, and search also finds it by its key `entra:<object id>`.
  A synced group whose name would read as one of the built-in groups is
  shown with its source, for example "Everyone (Okta)". Where two groups
  are shown by the same name, pickers add the directory name or the key
  under each, and a command or agent that names a group by a shared name is
  refused and told the keys and IDs to use instead.
- **Google groups managed by an admin**: when your instance has this turned
  on, an admin sets up Google Workspace group sync on
  Instance settings, with a service-account key
  instead of relying on the server running on Google Cloud, and tests it before
  turning it on. Its group-name prefix limits who can sign in the same way:
  someone in no matching group, or whose groups Google cannot confirm at that
  moment, is refused. A person deleted from Workspace loses their Google groups
  at the next refresh. Turning the source off removes every Google group
  membership from people, and the group-name prefix no longer limits who can
  sign in. Groups and their grants stay. Until an admin turns it on, Google
  sync works as your operator configured it.
- **System-managed**: the automatic Everyone membership, and the first
  admin set up when the instance was deployed.

To make someone an admin, add them to the **Admin** group. With super admin
mode on, only a super admin can do that.

An admin can also name one Okta or Microsoft Entra ID group, by its group ID
(for Google Workspace, by the group's email), as the admin group on Instance settings. Everyone in
that group is then in **Admin** too, labelled as synced from that directory,
and leaves it when they leave the group, within about 15 minutes. Access will
not remove that membership; change the group in the directory instead. Keep at
least one admin added by hand, who does not depend on a directory, as a way
back in. With super admin mode on, only a super admin names that group, and a
directory group never makes anyone a super admin.

## Grants

A grant gives one group one resource. Resources include data packages,
Library collections, knowledge (memory) domains, marketplace plugins, MCP
tools and more. On Access, groups are listed beside the
open group (on a narrow screen the group replaces the list, and the back
arrow above it returns to the list): pick one to see its members and what it can use, add people (or
invite someone who has no account yet), change a grant's tier, revoke it, or
use **Grant access** to give the group more. When available, the owner's email
appears under a resource's name so you can tell it apart from others with
the same name. You can also search by the owner's email. To start from the
resource instead, open Access by resource: it
lists everything that can be granted with the groups that hold it. Open one to
change a group's tier, revoke a grant or share it with more groups.

A card names every grant by what it points at, such as an artifact's title,
including drafts and things the Grant access dialog does not offer. A grant
whose data package or artifact was deleted, or never existed, is listed under
**Points at nothing**, where you can revoke it.

A grant on a Library collection also has a level. **Reader** (the default)
lets the group open, search and download the collection's files; **Editor**
also lets it upload, replace, move, delete and re-ingest them. The owner and
admins always have both, and a grant to everyone is always Reader. Set the
level with `agnes admin grant create <group> collection <collection id>
--level edit` (run it again with `--level read` to lower it); `agnes admin
grant list` shows it in the LEVEL column. Grants made before levels existed
are Readers.

A grant of **Data package quality reports** on one package lets a group's
members, including a service account, store and remove that package's quality
report and nothing else. Use it so a quality pipeline does not need an admin
token; the steps are in the [Admin guide](admin-guide.md). It
cannot be given to Everyone.

Tables are shared through **data packages**, not one at a time. A table that
is in no package reaches no analyst. Put it in a package and grant the
package. Two kinds of table also reach people without a package: a table made
from a file uploaded to a collection reaches whoever can open that collection,
and a table a hosted data app keeps reaches the app's owner. The same holds for
those people's agents.

### Required or available: Automatic and Optional

When you share a data package with a group, you pick a tier:

- **Automatic** (required): the package is kept on every member's laptop
  on each `agnes pull`. Only an admin can change that.
- **Optional** (available): the package shows in members'
  Library, and each person decides whether to keep a local
  copy.

On most instances, members can query a package either way as soon as it is
granted, and the tier only decides the laptop copy. If your instance runs
the older "subscribe to add" mode (a setting on Instance
settings), an Optional package can't be used until the
person adds it from their Library. That mode explains most "I was granted
it but I get *not in your stack*" reports; the refusal then names the
granted package that carries the table and the command that adds it.

The same package can be Automatic for one group and Optional for another.
If any of a person's grants is Automatic, Automatic wins.

### What a package's readers see

Sharing a package gives each member of the group every table in it, but not
always every row. A package's page in Admin marks the tables that limit what
a reader sees:

- **Access policy**: rows are filtered or columns hidden per reader. The
  link opens the policy; the info icon beside it shows the policy's note.
- **Passthrough**: reads run as each person (or as the Google service account bound to a service
  account), with their own permissions in
  the source. The source decides what they see; an access policy can only
  narrow it. The info icon beside it says the same.

Under **Sharing**, **Check what each group sees** previews every table with
an access policy once per shared group and shows how many rows a member of
only that group sees. Columns a policy hides, and rules that depend on who
the person is, show in the table's own policy preview. For passthrough tables it says the source decides, because the answer
differs per person. When a person's preview is missing a table, the note
naming the fix also says what sharing the whole package would expose.

## Abilities and Administration: give a group part of the admin work

A group's card on Access lists what the group holds, the
same way its **Access** list does. A grant is always Access; abilities are
counted as abilities, never as grants. The row of numbers under the card's name
shows **Members**, **Access** (the group's own grants), **Abilities** and
**Administration** (its own abilities), the same numbers as those sections'
headers, without what it gets from Everyone; the Admin group's Administration
reads **All**. The group list reads "N members · M grants", adding "· K
abilities" when the group holds any, and "holds everything" for the Admin
group. The card's sections follow the Grant access
dialog: **Access**, **Abilities**, **Administration**, then **Members**, **Set
elsewhere** and **Points at nothing**. **Abilities** lists what the group can create and use: **Build
apps**, **Agents - Custom agents** (make agents and use them), **Agnes
- default agent** (each person's Default agent), **Create artifacts** (create
artifacts and publish new versions of them), **Create workflows** (create and
run personal workflows) and **Agent computers** (create and start computers for
agents). They are listed in two groups: **Agents** (Agnes - default
agent, Custom agents, Agent computers and Create workflows) and **Apps and
artifacts** (Create artifacts and Build apps), the way **Administration** lists
its abilities by area. **Administration** lists the
parts of running Agnes the group holds, each at **View** (see that part)
or **Manage** (also change it). A section the group holds nothing in says so.

Every person also gets what **Everyone** holds. A new instance gives Everyone
**Agents - Custom agents** and **Agnes - default agent**, and every
instance gives Everyone **Create artifacts**, **Create workflows** and **Agent
computers**, so every other
card lists them under **Abilities** too, below the group's own, with **Through
Everyone** in **How they get it**, linking to the Everyone card where they are
changed; they have no actions on the group's card. The count reads like "1 of
its own, 2 through Everyone". Where a grant has no level or tier to choose,
**How they get it** says how it was given, in the words of the **Where it came
from** filter: **Granted here** (with the admin who gave it, when known),
**Shared by** the owner, or **Managed elsewhere**.

Members of a group can also hold an ability through another group they are
in. **Abilities** and **Administration** list each such ability last, with
**How they get it** saying how many of the group's members hold it and
through which groups, for example "2 of 2 members, through Keboola", each
group name linking to its card. A member who holds it through several groups
is counted once. An ability with levels names the level, for example "Manage ·
1 of 5 members, through Sales"; a level the group already holds, or a lower
one, is not listed again, while a higher level its members get elsewhere is. These rows cannot be revoked here: **Revoke** is disabled and
says where the ability is set, so remove it on that group's card or take the
person out of that group. The count then reads like "None of its own, 2
through other groups". The Admin group and Everyone show no such rows: Admin
holds everything, and every account is in Everyone. For the same reason, what
a member holds by being in the Admin group is not listed on other cards.

Every section of a card folds under its title: click the title, or press Enter
or Space on it. A section with more than six entries starts folded; a shorter
one starts open.

You give an ability with **Grant access**, next to resources. Under
**Abilities** the dialog lists two entries, **Agents** (Agnes - default
agent, Custom agents, Agent computers and Create workflows) and **Apps and
artifacts** (Create artifacts and Build apps); under **Administration**, one
per area (People and access, Instance, Data, Content and Activity). Pick an
entry to see its abilities with what each one does, and tick the ones to give;
each ability is given on its own. The search finds an ability by its own name.
The dialog opens with the **Access** list folded to its heading and a count,
and **Abilities** and **Administration** open; click a section's heading to
fold or open it. An ability is given at **View**
(or at its only level) to everyone in the group for the whole instance and
takes effect at once. Giving one marked **Sensitive** asks you to confirm
first. On the card, set the level afterwards in the ability's **How they get
it** dropdown, the same one a data package uses for Optional and Automatic;
raising a sensitive ability to Manage asks first. The ability's ⋯ menu revokes
it, with the same confirmation as revoking any other grant.

A member finds the admin pages their abilities open at the foot of their own
menu, under **Admin**, each with its own icon and a name the main menu
does not use: People holders find **Accounts**, Data catalog holders find
**Data catalog** for the Data packages page, Memory administration holders
find **Memory domains**. Brain quality opens
**Brain Score**, which is in the Brain menu instead.

Not every ability can be given yet. Today these work: **Feature switches**,
**Data catalog**, **Lake snapshots**, **Semantic layer**, **Brain quality**, **Memory
administration**, **Library administration**, **Apps and artifacts administration**, **Workspace content**,
**Usage and telemetry**, **Maintenance**, **Issue reports**, **People**,
**Groups and access**, **Integrations**, **Agents administration** and
**Other people's private content**. One that
does not work yet is listed in Grant access with "We're working on this. It
can't be given yet." and cannot be chosen. The same refusal comes from the CLI
and the API, so no group can hold an ability that would start working later
without anyone deciding it. One the group already holds, at either level, shows as
**Already granted**. **Other people's
conversations**, **Audit log** and **Full data access** are the three rights
described under
[Super admins, Content admins and the three rights](#super-admins-content-admins-and-the-three-rights);
only a super admin gives them, and the card lists them only when the group
holds them. **Sessions rated sensitive** is never given to a group: reading sessions
marked private or for deletion, and changing how they are rated, stays a
super admin's own work, and Grant access lists it locked with that reason. The **Admin** group holds every ability, so its card lists them
all and none can be changed. With super admin mode on, the **Super admin**
group holds them instead, except **Full data access**: a super admin still
gives that right to the group like to any other, and its card lists it once
given.

The abilities under **Abilities** can be given to Everyone, and the Everyone
card lists the ones it holds. **Administration** is never given to Everyone:
the Everyone card says so in its Administration section, Grant access for
Everyone lists the Administration abilities and the three rights locked with
"Everyone can't hold Administration. Give it to a group.", and the API refuses
them. Admins keep everything they can do today; an ability only lets people who are not admins do one part of
it. What a holder of Feature switches sees is on
[Feature switches](admin-feature-switches.md). The others:

- **Data catalog** and **Semantic layer**: [Data catalog and Semantic layer abilities](admin-data-abilities.md).
- **Brain quality**: [Brain Score](brain-score.md).
- **Memory administration**: [Company memory](corporate-memory.md#memory-administration-without-the-admin-group).
- **Library administration**, **Workspace content** (Prompts and the News editor): the [admin guide](admin-guide.md).
- **Apps and artifacts administration**: [Artifacts](artifacts.md).
- **Usage and telemetry** (Telemetry and Adoption): [Usage reporting](usage-reporting.md#who-can-see-usage).
- **Lake snapshots** and **Maintenance**: [restoring and lake tables](admin-storage-restore.md#who-can-run-this).
- **Issue reports**: [issue reporting](admin-issue-reporting.md#who-can-work-the-queue).
- **People** and **Groups and access**: [below](#people-and-groups-and-access-without-the-admin-group).
- **Integrations** and **Agents administration**: the [admin guide](admin-guide.md#mcp-sources-chat-channels-and-agents-without-the-admin-group).
- **Other people's private content**: [artifact handover](admin-artifact-handover.md#without-being-an-admin).

The same ability can be read from the resource side: open
Access by resource and look under
**Administration**. An ability that cannot be given yet has its **Share**
button off, with the same reason.

## People and Groups and access without the Admin group

**People** lets a group do the everyday people work: at View it sees people,
service accounts, each person's groups and their tokens (never a token's
value); at Manage it also invites people, edits a person's name, deactivates
and reactivates accounts, creates service accounts and turns them on and off,
and revokes tokens. Only an admin issues a service account's token.

**Groups and access** lets a group look after groups: at View it sees groups,
their members, what each group holds and the share requests; at Manage it also
creates, renames and deletes groups, adds and removes members, gives and
revokes data packages, apps and other resources, gives abilities, and answers
access requests.
A holder's ability works wherever an admin's rights do: in the web app, with their own personal token
(the CLI and MCP clients), through the Claude connector and in their own web chat, where a change
waits on a card for them to approve, as it does for an admin. A custom agent or an agent run never uses
it. Holders of Groups and access get the group MCP tools (`admin_group_list` and `admin_group_members` at
View, `admin_group_create` and `admin_group_member_add` at Manage).

A holder can give a group a data package, app or other resource even when they cannot read it themselves; only abilities are limited to the levels the holder holds. A holder never gets more abilities than they hold. They cannot:

- change the **Admin** group, a group holding **Other people's
  conversations**, **Audit log** or **Full data access**, or a group holding an
  ability or a level they do not hold themselves;
- give an ability they do not hold, or a higher level than theirs, or give
  anything to everyone or to a group they are in;
- change their own group memberships, or add an admin or super admin to any group or remove one from it;
- edit, deactivate, reactivate or revoke the tokens of an admin, a super admin,
  or someone whose groups hold more than they do;
- set or reset another person's password, change their email or sign-in,
  delete a person, hand over their content, or view as them. An invite from a
  holder sends the person their own sign-in link and never shows it to the
  holder; without email set up, only an admin can invite with a link.

What a holder cannot do shows on the page as a control that is off, with the
reason; the API, the CLI and the chat refuse it the same way.

## Check before you tell someone: Access by person

Open Access by person and pick the person. The panel
lists the groups they are in and everything those groups let them use, with
the group each one comes through. This is the fastest way to answer "why
can't Maria see the revenue package?" Their own page on
People goes further (**Effective access** and **What their
Library shows**): it names what is **not** shared with them and what each
table shows them.

To go one step further, **View as them** opens Agnes with that
person's access, read-only, behind a banner with an exit button. Exiting
brings you back to the same person on Access. Admin
powers are switched off while you view, and every change is refused. It
shows their Library, catalog and empty states exactly as they see them.
Their private conversations stay hidden. So do the result cards, answers and
files of agent runs in them, and the notifications, flags, agent tasks,
questions, settings changes and proposed schedules that came from them. The
lists of runs still show that such a run happened, without its text.
Starting and stopping the view is recorded in the Audit log,
and so is each of the person's own records you open while viewing (their
conversations, uploads, profile and the like), under your name. With super
admin mode on, viewing needs Transcript access (see below), and only a super
admin can view as a super admin or as someone who holds one of the rights.

## Row and column access policies

Grants are all-or-nothing per table: a group either reaches the whole table
or none of it. When people who can reach a table should see different
**rows** (only their region) or shouldn't see some **columns** (a national
ID or an email), attach an access policy to the table.

- **Off by default.** Turn on an instance setting in Instance
  settings first.
- **Only for tables that stay on the server.** A table must be live
  (`remote`) or server-only before it can take a policy, because a copy on a
  laptop can't be filtered. Agnes refuses to attach a policy to a
  table that is copied to laptops, and refuses to make a policied table
  copyable again.
- **Where to set it.** Open Tables and use the table's
  **Access** column. The **Builder** tab combines row rules and column masks
  (hide, hash, show last 4, partial email, reveal to certain groups only…).
  **Advanced SQL** lets you write the policy by hand. Each saved policy
  needs a note saying why it exists, and the history lets you compare and
  restore earlier versions.
- **Name groups by their key.** A policy matches the group's key, not the
  display name Access shows. A group you created keeps its
  name as its key; a group from Okta is keyed `okta:` plus its Okta group ID,
  for example `okta:00g1abc`. A group name the instance does not have gives that
  audience no rows. Saving still works, and Tables warns you which tables
  name a group that does not exist.
- **Owned groups.** With `owned_groups` on, a group can have an owner, set
  when it is created: you (tick **Owned** when you create it, or
  `agnes admin group create --owned`) or a service account whose app job has
  the right to manage its own groups. It is labelled **Owned by <owner>**.
  Only the owner changes its members or name or deletes it; anyone else is
  asked to confirm first (`--force` in the CLI), because the owner's next run
  may undo the change. Directory syncs never take over an owned group, even
  one with the same name. An account with the right can take any free name.
  Grant an owned group tables as usual. Row rules name groups by name, so
  when an integration deletes its groups it must remove its rules. Deleting
  an account that owns groups deletes them too, with their members and the
  table grants on them, after you confirm it. A person who has never signed
  in cannot be added by an integration yet; they join at its first run after
  their first SSO sign-in.
- **Rules with a time limit.** With `synced_row_rules` on in Instance
  settings, a rule may compare `CURRENT_TIMESTAMP`
  with a fixed instant that has a zone offset, for example
  `CURRENT_TIMESTAMP < TIMESTAMPTZ '2026-11-12 18:00:00+00:00'`. After that
  instant the condition is false, so the rule grants nothing through it.
  An instant without a zone offset is rejected; the editor explains the
  required timestamp type and offset instead of showing a generic error.
  Cached previews, data-app answers and artifact results computed before the
  instant are not served after it. Copies people already downloaded with
  `agnes pull` keep their rows until they expire or are refreshed.
- **Mapping tables on a live BigQuery table.** A policy can filter through
  another table, such as a list of which person may see which accounts.
  Mark that table as a mapping table first. On a live (`remote`) BigQuery
  table the whole policy runs as one BigQuery query, so the mapping table
  must also be a live BigQuery table using the same Enforcement Mode
  (Service Identity or Passthrough). People reading the policied table
  don't need access to the mapping table. Saving a policy whose mapping
  table is copied to the server (`local` or `materialized`), comes from
  another source or uses the other Enforcement Mode fails with
  `policy_mapping_unreadable`, naming the table. Register the mapping table
  as a live BigQuery table, or make the policied table server-only. Don't
  name a `WITH` block after a mapping table; that is refused too.
- **Mapping tables on a live Databricks table.** The mapping table must
  also be a live (`remote`) Databricks table. Saving a policy whose mapping
  table is copied to the server or comes from another source fails with
  `policy_mapping_unreadable`. A `WITH` block named after a mapping table,
  or a table written with a schema such as an instance setting, is refused too.
- **Preview before you trust it.** The editor previews the result as a
  specific person or as a set of groups. Try more than one person,
  including someone who should see nothing. For a live BigQuery table,
  the preview runs in BigQuery itself (turn off
  an instance setting in Instance
  settings to read the table through the server instead),
  within a size cap checked before it runs, and reports what it cost. The
  row counts per person or group always come back. Sample rows come from a
  small sample of the table, or from a few random days when the table is a
  view over date-partitioned data; when no sample fits the cap, the preview
  says why and shows the counts alone. A policy that decides only by group,
  email or user ID shows a verdict instead: each person sees every row or
  none. On a table that requires a partition filter, rows with no partition
  value are left out of the counts, and the preview says so.
- **People are told.** Anyone who queries a policied table is told they are
  seeing a filtered slice, so they don't mistake it for the whole table.
- **Admins are not filtered** when they use the browser. An admin's own CLI
  workspace token usually is filtered, like an analyst's.
- **Previews and snapshots of live tables.** **Preview data** in the catalog and
  `agnes snapshot create` apply the policy on a live (`remote`) BigQuery or
  Databricks table, and a snapshot estimate prices the filtered statement.

- **Readers see the restriction.** With an instance setting on in
  Instance settings, a data package page marks a table the
  policy gives the reader no rows of as locked (**No access**), names the columns
  a mask hides from that reader, and counts the restricted tables. The reason never
  names the policy's groups. Set an instance setting (one plain-text
  sentence, up to 200 characters) to tell readers who decides access, for
  example the team or process to ask; empty shows "Access is decided by the people
  who manage this package." A query that touches such a table tells the agent to
  say it is restricted, not that there is no data. That last part holds for a
  table the policy gives the reader no rows of whether or not the switch is on;
  with it off, no package or **Request access** is offered.

- **Request access.** Set an instance setting in Instance
  settings (it needs the `package_access_requests` switch
  too; Postgres app-state only):
  - `off` (default): no **Request access** button; the Not shared with you yet
    page keeps Copy request for your admin.
  - `url`: the button opens an instance setting in a new tab. It must
    be an https address; `{package}` (the package's name), `{package_slug}`,
    `{package_id}`, `{table}`, `{user_email}` and `{reason}` are filled in, URL-encoded, and the host cannot contain one.
    The reader's table shows **Request opened**.
  - `webhook`: Agnes POSTs JSON `{package_id, tables, user, reason,
    requested_at}` to an instance setting, the **Webhook address** you
    set with the signing secret on the **Access request webhook** card under
    **Connections** (https only, under the same
    egress rules as agent webhooks, up to three attempts, every attempt audited
    as an instance setting). The body is signed: the
    `x-agnes-signature` header is `sha256=` and the hex HMAC-SHA256 of the raw
    body with the secret you store under **Connections › Access request
    webhook** on the same settings page (**Set secret…**, **New secret…**,
    **Remove…**), with `agnes admin access-requests webhook-secret-set` or with
    the REST API; it is never shown again.
    An http address is accepted only for a host in **Hosts allowed on a
    private network**. To let the package's owners decide, build a service workflow
    as in Let package owners decide access requests. Answer 2xx with a JSON body; the reader sees the id and, if it is https, the link. Any
    other answer, a refused address or a timeout shows the reader an error and
    lets them try again.
  - One open request per reader, package and table; a declined request does not
    block a new one. The reason is plain text of at most 500 characters. A reader
    files a request from a signed-in browser session, a CLI login token or a
    personal token.
- **List packages not shared with a person.** Turn on **List packages not shared
  with a person, so they can request access** (an instance setting,
  off by default) under **Access policies** to list every production data package a
  reader is not shared with in their Library as **Not shared with you**, with
  **Request access** in its details. Everyone then sees the name and description of
  every production package. It works only while an instance setting is
  `url` or `webhook`. Off, a reader can request access only from a package they
  already see.
- **Reporting a decision.** the REST API
  with a JSON body closes the request. A declined request shows to the
  reader as **Declined** with the note (plain text, up to 500 characters). It
  never grants access: add the person to a group yourself, and the request
  clears on their next visit. Call it with an admin token, or give a service
  account only this: put it in a group and grant that group **Data package
  access decisions** on Access (`agnes admin grant create <group>
  data_package_access_decision data_package_access_decision`). The right cannot
  be given to Everyone, and the token needs the default scope.

- **Package owners propose access.** An admin can name an **owner group** on a data
  package (`agnes admin data-package edit <package> --owner-group <group id>`, or
  `owner_group_id` on the REST API); any group works,
  including one synced from your identity provider. In the web, pick it under
  **Owner group** in the package's Access section when you create or edit the
  package; **No owner group** clears it. Naming an owner group gives it no access to
  the package: it only lets its members propose who the package is shared with,
  whether or not they can read it themselves. Sharing the package with the
  whole workspace is not part of a proposal and stays as it is. A system group
  (Everyone, Admin, Super Admin) cannot be proposed; the package's grants to
  system groups are kept in the list it sends as they are. With
  an instance setting on in Instance settings,
  its members see **Propose access** on the package page, including on the page
  that says the package is not shared with them yet, and send the full list
  of groups the package should be shared with (an empty list proposes removing every
  group, and one proposal can add up to 500 groups the package is not shared
  with yet; removals are not limited). Agnes delivers it to the same
  signed webhook as access requests, as `{"event": "package_access_proposal",
  "proposal_id", "package_id", "package_slug", "submitted_by", "owner_name",
  "owner_team", "groups": [{"id", "name", "member_count", "source", "external_id"}],
  "requested_at"}`; `source` (`okta`, `entra` or `google`) and `external_id` (the
  provider's group id; a Google group's email address) appear on synced groups
  only. Answer 2xx with
  a JSON body; the `request_id` must be
  unique among proposals, and an answer that repeats one is treated as a failed
  delivery. A proposal that was not delivered stays waiting, and **Retry** on the package
  page sends that same proposal again unchanged, with the same `proposal_id`,
  submitter, groups and delivery id; once it was delivered or decided, Retry
  sends nothing and shows its current state. Apply the adds and
  removals yourself with the grants API, then report the result with the decision
  call above, sending `"event": "package_access_proposal"` with the `request_id`
  (a request and a proposal can share an id, and without `event` an id that
  matches both answers `409 ambiguous_request_id`): `approved` closes the proposal
  as applied. An answer without a usable `request_id` counts as a failed delivery
  and the proposal waits for a retry. Agnes never
  applies a proposal. The switch cannot be turned on without
  an instance setting set to `webhook`, an https webhook URL, the
  stored secret and a service account holding **Data package access decisions**;
  turning it off closes every waiting proposal. Deleting the person who sent a
  proposal keeps it. Postgres app-state only.

A policy protects future reads. It does not recall copies. If a table was
copied to laptops before you attached a policy, those copies are removed at
each person's next `agnes pull`. Snapshots and exports already taken stay
where they are.

## Offboarding and tokens

A person's page, reached from People, lists their groups,
their effective access and their access tokens, so you can offboard someone
from one place. The same page lets you correct the person's display name
(plain text with at least one visible character and at most 120 characters).
Line breaks, tabs and invisible formatting characters are refused.
Accounts are deactivated from People. To review personal
access tokens across the whole instance, open Tokens: the
list shows the newest first and loads older ones as you scroll, you can
search by owner email, the Filter menu narrows it to one status (Active,
Expiring, Expired, Revoked) and the Display menu changes the ordering and
switches between cards and a table. Tokens and agents
that still refer to a removed account show **Deleted user** as their owner.
Memberships synced from your directory are removed at the source, as
described above. With super admin mode on, a super admin, or anyone who holds
Transcript access, Audit log access or Full data access, can be reset, deleted, deactivated or
have their tokens revoked only by a super admin. The accounts your automations
run as are covered in Admin guide: service accounts.

## Super admins, Content admins and the three rights

Super admin mode is an option your operator can turn on, and it is off unless
they do. Everything above describes an instance where it is off: members of
**Admin** can do everything. Nothing changes for anyone else when it is on.
With it on:

- **Super admin** is a smaller role. Only a super admin decides who is a
  Content admin or a super admin, grants the three rights below, changes
  Instance settings and the system secrets (the AI
  provider key, sign-in provider secrets, telemetry export, messaging and
  similar), and manages protected accounts. A super admin can do everything a
  Content admin can.
- **Content admin** is what the **Admin** group is called. Its members still
  reach all data and run the day-to-day work: people who are not protected,
  other groups, grants, data packages, the catalog, connectors, marketplaces,
  their own agents, and the usage figures (sessions, tokens, cost,
  tools, adoption). They still set the credentials of data-source connections,
  which stay write-only. They cannot change who is an admin, cannot change
  Instance settings or system secrets, cannot run scripts or register MCP
  sources that start a command on the server, and do not read other people's
  conversations or the audit log unless they hold a right.
- **Other people's private things are a super admin's.** A Content admin opens
  someone else's artifact, collection, uploaded file, data app, unpublished
  skill or template, or agent (its instructions, notes and runs) only the way
  anyone else does: as its owner, through a share, or as a collaborator. They
  cannot share or grant such a thing to a group, add a table made from it to a
  data package, or grant the curation of a memory domain; a super admin can. A
  Content admin can hand over the artifacts of a deactivated person, to anyone
  including themselves, but not those of a person who is still active or of a
  protected account. Things owned by a service account or the platform stay manageable
  by every admin.
- **Private Artifacts** can be opened by a super admin when super admin mode is on.
  Otherwise the admin role alone cannot open another person's private Artifact, share it
  or take it over while its owner is active. Existing shares stay in place. Viewing a
  page as another person still shows what that person sees.
- **Transcript access** lets someone read other people's conversations and
  what is derived from them: Analyst sessions, session
  analysis, the conversation export, other people's agent runs, the evidence
  quotes and links in the knowledge review, Open Knowledge Questions, the
  prompts and answers stored in background jobs, the text of suggested actions
  people sent, the working folders in telemetry, the names of Conversation
  Topics in the impact of company knowledge, problem reports filed from those
  pages, reassigning sessions that arrived without an account, and **View a
  page as them**. Without it these read *withheld* or are left out.
- **Audit log access** lets someone read the Audit log of
  everyone, with its saved views. Everyone still reads their own entries.
- **Full data access** lets someone read every row of a table that has a row
  policy and every document, whatever the policy or the SharePoint permission
  says. Without it a Content admin is filtered by row policies and reads
  documents by their own SharePoint permissions, like anyone else, and the
  hybrid query and the policy preview pages are refused (*full data access
  required*). A Content admin still sees and manages every table and
  collection and still edits policies. A super admin does not hold this right
  until a super admin, themselves included, grants it. Every read that uses it
  is marked in the audit log, and so is an admin's read past a policy while
  super admin mode is off.

Anyone signed in can see who the super admins are, to know whom to ask when
something needs one: run `agnes super-admins`.

A super admin grants a right to a group on Access. For
Transcript access and Audit log access the group need not consist of admins: a
compliance group is the expected case. For one person, make a group of one.
Someone who holds one of those two rights but is not an admin gets read-only
access to exactly the pages of that right and nothing else of the admin area;
actions on those pages, such as saving a note on a session or starting a session
analysis, need admin as well as the right. Full data access goes to a group
whose members an admin added by hand, never to a directory or synced group, and
it adds nothing for someone who is not an admin. A super admin holds Transcript
access and Audit log access without being granted them, but not Full data access.

What you see when something is refused is a plain message: *super admin
required*, *transcript access required*, *audit log access required* or *full data access
required*. The
pages and menu entries a Content admin cannot use are hidden. **Report a
problem** on a transcript or audit log page sends no screenshot, such a report
is visible only to holders of the matching right, and it leaves Agnes only
as a "Restricted report" post, without its text, in the chat channel new
reports are posted to.

How a super admin is named: the operator lists the first ones, by email, in the
instance configuration file (an instance setting), and switches the mode on
there (an instance setting). Neither can be changed from Instance
settings or by any admin, so an admin cannot switch the mode on or off, and
removing an address from that file removes the role at once. A listed person
becomes a super admin when they sign in as themselves; only a super admin
creates an account for a listed address. Further super admins are added from
Access, by a super admin. If the operator switches the mode on
without listing anyone, it stays off and the REST API reports `misconfigured`;
it also stays off on an instance that does not keep its state in Postgres.

Sign-in links work differently for a Content admin. A password-reset link or an
invitation link is never shown to them: Agnes emails it to the person, and
the People page confirms that it was sent instead of showing the
link. If your instance has no email set up, a Content admin cannot create the
link at all and sees "Email is not set up on this server, so only a super admin
can create this link" (`link_needs_super_admin` in the API). A super admin
always gets the link on screen, as before. Setting another person's password
directly is for super admins only. Listed super admins and protected accounts
cannot be invited or reset by a Content admin either; the same "only a super
admin can do this" message appears. Relinking anyone's sign-in identity, or
removing their SSO, Okta or Entra link, is for super admins only, because the
next sign-in would claim the account.

What Agnes does not protect you from, so you can plan around it: anything
an admin puts on people's own computers (marketplace plugins, the workspace
template and their hooks and tools); marketplace plugins and the workspace
prompt that are delivered into chats run on the server; whoever has shell or
database access to the server; the administrators of your identity provider;
the memory review, which still shows the short quote behind a proposal to a
owner of its domain (a Content admin who is not a domain owner sees only how much
evidence there is, and only a super admin names domain owners), while the link to
the full conversation needs Transcript access; destructive actions such as
stopping someone's run, which return nothing of it; and scripts or command-line MCP sources that were
registered before the mode was turned on, which keep running. Your operator
reviews these when turning the mode on.

## What your chat may do with your admin rights

When your instance turns this on, a chat you open on the web can make admin changes with your admin rights. Your chat in a sandbox starts with no admin rights, and this is what widens that. It applies only to your own chat, and only while you are an admin. Chats in channels, shared conversations and other people's chats never get it.

Each admin change belongs to a category, and your instance sets what the chat does for each one:

- **Allow**: the chat does it at once.
- **Ask**: the chat waits for you. You decide on a card in the chat.
- **Deny**: the chat is refused.

These categories are allowed from the start: data apps, tables, routine jobs, knowledge and semantic models. These ask from the start: changes to other people's content, ownership transfers, groups and grants, people and accounts, secrets and sign-in, instance settings, the audit trail, deletes and purges, and every other admin change. Run and deploy of a script is in the last group, so it asks.

An admin changes these on Instance settings, in the Chat section. The chat itself can never change them.

### The card

A change that asks shows a card in the chat. It says in one sentence what will happen, which category it is, and why it asks. Choose **Run it** to make exactly that change, or **Don't run** to stop it. In a conversation in the web app the chat stops and the card waits until you answer it, with no time limit, the same as a card that asks before a tool runs; once you answer, the chat carries on and is told what happened. If you leave the conversation before you answer, the card is in your Inbox under Needs you, and it leaves the Inbox once you answer it. Elsewhere (the agent API, Slack, Teams) a card waits for five minutes, then it expires and nothing happens. If you do nothing, nothing is changed.

Only you can answer a card, in your own browser. The chat cannot answer it for you. If the request changes before you answer, you are asked to look again.

Outside the web app, while a card waits, the chat is told at once that the change waits for you, and it keeps checking for your answer. If it stops checking before you answer, it says the change is still waiting, and its next reply learns whether you ran it; it never reports a change as done before you chose **Run it**, and it does not send the change again. From the command line, a command that needs your answer stops at once and names the change, and `agnes chat admin-change wait <id>` keeps checking for your answer for about 50 seconds by default (`--timeout` sets another number of seconds, at least 1; a check already under way can finish a little later; run it again while it still waits).

### What you see when the chat acts alone

Every change a chat makes at once is shown. You get a row in the conversation that says what changed, one notification for each turn that made changes, and an entry in Admin changes by your chats. That list also shows the changes that waited for you, each with a link to its conversation. Each one is also in the audit log, with the chat marked as the channel.

### What never works from a chat

Some things are refused whatever your instance sets. Make them yourself in the web app:

- reading other people's conversations or the audit log as a super admin;
- creating tokens, passwords, sign-in codes or invitations that carry a sign-in link;
- actions that only a person may take, such as approving something or spending money;
- changing the settings of this feature, the trusted sources, who may sign in, or the rollout switches it depends on.

### Which sources are trusted

This check is off unless an admin turns on **Check content from untrusted sources** on Instance settings, in the Chat section. While it is off, a chat's changes follow only the choices above, whatever it read.

A chat reads many things. Content from a source your organization trusts does not get in the way: Agnes's own data and tools, your own messages and uploads, the connectors an admin lists as trusted, mail from your organization's own domains, and web pages under the prefixes an admin lists. Everything else is untrusted: the public web, mail from other domains, and anything Agnes could not tell. An admin lists the trusted sources on Instance settings, in the Chat section.

When your chat reads untrusted content, a banner says so, and every change that would run at once waits for you on a card instead. Choose **I have checked the content** once you have looked at what it read. That lifts the wait for what was read so far. Reading more untrusted content brings the banner back. Only you can choose it, and clearing the chat's context also lifts it.

A card also appears when a change uses a value that first appeared in untrusted content, such as an email address in a web page. The card names the value. Choosing **I have checked the content** does not remove this, because that is the case where a second look helps most. A value you typed yourself in the chat is not flagged.

This is a safety net, not a guarantee. A trusted source can still hold text an outsider wrote, and a value that was reworded may get past the check. Keep sensitive categories on ask.

## Doing it from the CLI (technical)

The same group steps are MCP tools for your own Claude connector (`admin_group_list`, `admin_group_members`, `admin_group_create`, `admin_group_member_add`). Creating a group and adding a member are yours to do: an agent run is refused, and a chat's change waits for you to approve its card. Adding a member works in the web or with your own token; the connector does not list `admin_group_member_add`, since the route refuses it there.

*(Technical example omitted from the public copy.)*

With super admin mode off, an admin needs the owner to share another person's
private collection before granting access to it or its files. Once the owner
shares it, use the Access page in the browser, a regular
personal access token, a workspace set up with `agnes init --as-admin`, or the
CLI for an hour after `agnes auth elevate` to manage its grants. From a chat,
an MCP connector or a default `agnes init` workspace, the lists of
collections, files, facts, ingest runs and agent reach show only what the
credential can open, and setting or removing a fact correction on something the
credential cannot open answers `404 subject_not_found`.

With super admin mode on, a Content admin needs access through ownership or
a share. A signed-in super admin can manage grants for another person's
private collection and files.

`grant batch` applies a list of changes all together or not at all: if any item is
refused, nothing changes and every refused item is listed with the reason. The file
is a JSON list:

*(Technical example omitted from the public copy.)*

`--requirement required` is **Automatic**. Leave it out for **Optional**.

Run these from your own terminal. Your chat agent works without admin
rights: it can read admin lists such as `agnes admin group list` or
`agnes admin grant list`, but it cannot make admin changes, and it sees data
only through the grants of your other groups. It still knows you are an
admin: `whoami` in a chat reports person is admin, and a refusal tells you
the chat acted without your admin rights rather than that you are not an
admin.

Unless your administrator has turned off admin reads in chat, your own web
chat with your default agent works with your admin rights: its tools and the
`agnes` command in the chat read admin lists and settings the way your own
`agnes` login does, `whoami` reports the chat as admin, and it can make admin
changes, some of which wait for you to approve them on a card in the chat.
Its admin tools that only read run without asking you. The two source previews
and the sensitivity backfill estimate count as changes, so they follow the
same rules as an admin change.
Your other agents have no admin tools until you turn on **Admin tools** in the
agent's panel, which applies to your own conversations with that agent only.
Only an agent with access to all your data, connections, memory and plugins
can have them. When you ask an agent without admin tools for something that
needs admin rights, it tells you where to turn them on.
Conversations you share with other people, someone else's agent in a
channel, narrowed agents, and Slack or Teams conversations keep working without admin rights.

## Best practices

- **Grant to groups, not people.** Even for one person, create a group
  named for the job, like `finance-close`. When someone joins or leaves, you
  change a membership and every grant follows.
- **Use least privilege.** Start from nothing and add. Be careful with
  grants to **Everyone**, because they reach every account, including ones
  created later.
- **Mirror your directory.** If your instance syncs Google or Microsoft
  groups, grant to those groups, so HR changes in the directory flow through
  on their own.
- **Keep Admin small.** Admins bypass every grant and see every table.
  An admin can pause their own admin mode from their
  Access settings to avoid using admin powers by accident.
  The pause belongs to that browser: pages and admin actions behave as the
  admin's groups allow, while commands signed in with a token keep admin
  powers. The pause also filters the admin's rows by every table access
  policy, like any other person, and the tables, plugins, decision rights,
  usage tables, hidden data packages and other people's collections the
  admin reaches follow the admin's groups too. Your access summary on the same page shows the
  tables and counts the pause leaves you while it lasts.
- **Keep super admins fewer still, and give the rights to groups.** If
  your instance uses super admin mode, name a few super admins and give
  Transcript access, Audit log access and Full data access to the small groups that need them,
  so reading people's conversations stays a decision somebody made.
- **Simulate before you promise.** Run Simulate a
  person before you tell anyone they have
  access, and again when they report that something is missing.
- **Give policied tables their own package.** Share it only with the groups
  the policy is written for. Then someone outside those groups is refused
  outright instead of getting a confusing empty table.
- **Remember what Agnes cannot scope.** Agnes controls who can
  use a connection. The connection's own account decides what it can see in
  the source system. To limit a group to one project or folder upstream,
  use a narrower connection.

## Narrow who creates artifacts, workflows or computers

Creating something new is an ability, so you decide which groups may do it.
Every instance starts with all three given to **Everyone**, so nothing changes
until you narrow one:

| Ability | What it lets members do | What stays open without it |
| --- | --- | --- |
| **Create artifacts** | create artifacts, sheets and reports, and publish new versions of them | reading, commenting, answering forms, deleting their own artifacts and changing who may open them |
| **Create workflows** | create personal workflows, save new versions, run them, run a failed run again, turn them on and resume a paused one | reading workflows, answering their tasks and approvals; service workflows stay with admins |
| **Agent computers** | create a computer, start one for an agent and reset a sleeping one | hibernating, stopping or opening a computer they already have, resetting one that runs; chat with their agents goes on in the regular sandbox |

To narrow one, open the **Everyone** card, remove the ability there, then give
it with **Grant access** to the groups that should keep it. Admins always keep
all three. An agent working for a person, in chat or anywhere else, can do only
what that person can. A person without the ability sees the **New** button
disabled with the reason, and every other way in (the CLI, the API, an MCP tool
or the agent in chat) answers that creating isn't on for them and that an admin
can give one of their groups the ability. A service account is not judged by
these three: what it may do stays decided by its token's scopes and its groups.
