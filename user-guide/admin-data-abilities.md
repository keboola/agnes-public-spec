# Data catalog, Semantic layer, Row policies and Data connections abilities

What a member of a group that holds the Data catalog, Semantic layer, Row policies or Data connections ability can see and change.

Audience: administrators.

An admin can give a group the **Data catalog**, the **Semantic layer**, the
**Row policies** or the **Data connections** ability, so its members look after
the catalog, the semantic layer, the row policies of tables or the Keboola,
Databricks and Snowflake connections without being admins. An admin gives it with **Grant access** on the group's card on
Access, under **Administration**, **Data**. It starts at View; the admin sets
Manage in the ability's **How they get it** dropdown on the card; see
[Abilities and Administration](admin-access.md#abilities-and-administration-give-a-group-part-of-the-admin-work).

## Who can open the pages

- **Admins** open every Data page, as before.
- **Members holding Data catalog** find **Tables** and **Data catalog** (the
  Data packages page) in their own navigation.
- **Members holding Semantic layer** find **Semantic layer health** and
  **Semantic sources** in their own navigation. Admins find both as tabs of
  Admin › Data.
- **Members holding Row policies** find **Row policies** in their own
  navigation. Admins find it as a tab of Admin › Data.
- **Members holding Data connections** find **Data connections** (the Sources
  page) in their own navigation.

Nobody gets to read a table's rows through these abilities: a holder reads
data only through their own access, as before.

## Data catalog

- **View** shows every registered table, how it syncs and which data packages
  carry it, and every data package with what it carries and who it is shared
  with.
- **Manage** also lets the member edit a table's description, its docs and
  its column descriptions (Edit table on the Tables page, or
  `agnes admin update-table <id> --description …`).

Unregistering tables, what a data package carries and who it is shared with,
row policies (unless the member also holds Row policies) and connections stay
with admins: each one decides who reads which rows, or runs a query with the
instance's own credentials. Registering and syncing Keboola tables come with
the Data connections ability below. The pages leave these actions out and say
so.

## Semantic layer

- **View** shows semantic models, coverage, health, muted checks, feedback and
  the semantic sources.
- **Manage** also lets the member tag a resource, mute a check, resolve
  feedback, sync sources, and create, edit and delete semantic models, their
  dataset links and metrics (the CLI's `agnes admin semantic …` commands and
  the matching MCP tools).

Adding, editing or removing a semantic source and its access token, linking a
model to a data package, letting the auto-draft sweep read a table, and row
policies stay with admins.

## Row policies

A row policy hides rows or masks columns of a table for the people who read
it. Admins also edit it in the Access column of Admin › Tables. Only a table
that never leaves the server can carry one.

- **View** lists every table with its row policy, its note and who changed it
  last.
- **Manage** also lets the member write, change and remove a table's policy,
  and count how many rows one person or group sees now and would see under a
  changed policy (Row policies page, `agnes admin row-policies set|clear|count`,
  or the `admin_row_policy_set` and `admin_row_policy_count` MCP tools).

A member can loosen a policy for other people, which is the job, but never for
themselves. Before a change is saved, the server counts the rows the member
reads in that table under the saved policy and under the changed one, and
compares their columns. A change that would show the member more rows, other
rows, the real values of a masked column, or values taken from another table
is refused with the reason. So is a change to a masked column that computes it
differently from values the member can't see in full, such as showing the first
letters of a hashed email. Removing a policy counts as loosening, so it is
checked the same way.

The check compares the rows the table holds when the change is saved. A policy
that matches rows arriving later is not re-checked. Every change a member makes
is in the audit log, marked with the ability. A table read remotely can't be counted on the server, so
its policy stays with admins.

The count shows numbers only, never the rows themselves, and works only on a
table the member can read themselves. It counts among the rows the member can
see: of the rows in their own view, with their masks, how many the chosen
reader would see. A policy that reads another table, or a column the member
can't see, is not counted. The member never sees how many rows the whole table
has. Reading past a
policy, and the full preview with sample rows on the Tables page, stay with
super admins who hold Full data access; this ability never gives either.
Marking a table server-only, the policy switch and policies written by jobs
stay with admins.

## Data connections

Data connections covers **Keboola**, **Databricks** and **Snowflake**
connections.

- **View** shows these connections and how their tables sync, and lists the
  tables a connection offers once it holds its own secret.
- **Manage** also lets the member add, rename, test and delete such a
  connection, store or clear its secret, register Keboola tables from it, and
  sync those tables or cancel their sync (Add source on the Sources page for
  all three, Add tables and Sync now for Keboola; `agnes admin connection …`,
  `agnes admin register-table`, `agnes admin sync <table>`,
  `agnes admin sync-cancel <job>`, and the matching MCP tools).

A holder can replace a connection's secret but never read it back: no page,
answer, log or audit entry shows it. A holder never sees or sets where the
server takes its own credentials from, such as an environment variable a
connection reads its token from, and never uses one of the server's own
credentials.

Some things stay with admins, and the Sources page shows them disabled with
the reason:

- **BigQuery.** A BigQuery connection signs in with the server's own Google
  identity, so only an admin uses it.
- **Document sources, SharePoint and Claude Enterprise.** Only an admin
  connects them.
- **Snowflake and Databricks tables.** They sync with the default connection's
  credential, whatever connection they name, so only an admin registers or
  syncs them. A holder can still add, test and browse these connections.
- **A connection that feeds tables people outside your groups read.** Only an
  admin changes or syncs it.
- **A connection without its own secret.** It would sign in with a credential
  the server keeps. Store the connection's own secret first, then test,
  browse, register and sync with it.
- **Moving a connection.** A connection that holds a stored secret or reads an
  environment variable keeps pointing where it does; clear its secret first.
  While tables read through a connection, a holder replaces its secret instead
  of clearing it.
- **The default connection of a source**, a table's own sync schedule, a table
  that names no connection, a sync of every source at once and cancelling every
  running sync.
- **The data source set in the server settings**, the instance's own
  credential secrets, chat tools of a connection and document readers.

Registering a table gives it to nobody. Who reads a table is given on Access,
by an admin or a member holding Groups and access.
