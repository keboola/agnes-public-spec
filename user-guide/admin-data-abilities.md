# Data catalog and Semantic layer abilities

What a member of a group that holds the Data catalog or Semantic layer ability can see and change.

Audience: administrators.

An admin can give a group the **Data catalog** or the **Semantic layer**
ability, so its members look after the catalog or the semantic layer without
being admins. An admin gives it with **Grant access** on the group's card on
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

Nobody gets to read a table's rows through these abilities: a holder reads
data only through their own access, as before.

## Data catalog

- **View** shows every registered table, how it syncs and which data packages
  carry it, and every data package with what it carries and who it is shared
  with.
- **Manage** also lets the member edit a table's description, its docs and
  its column descriptions (Edit table on the Tables page, or
  `agnes admin update-table <id> --description …`).

Registering, unregistering and syncing tables, what a data package carries
and who it is shared with, access policies and connections stay with admins:
each one decides who reads which rows, or runs a query with the instance's own
credentials. The pages leave these actions out and say so.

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
