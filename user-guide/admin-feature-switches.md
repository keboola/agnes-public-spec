# Feature switches

Turn features on and off for the instance, as an admin or as a member of a group that holds the Feature switches ability.

Audience: administrators.

**Feature switches** lists the switches that only turn a feature on or off for
the whole instance: rollout switches, which bring a feature in, and kill
switches, which turn a feature off fast. A switch that changes who sees or
reaches what, or a setting marked dangerous, is not on this page; it stays in
Instance settings, with an admin.

## Who can open it

- **Admins** find it in Instance settings, beside the other settings.
- **Members of a group that holds the Feature switches ability** find
  **Feature switches** in their own navigation, without the admin pages. An
  admin gives it with **Grant access** on the group's card on Access, under
  **Administration**, **Instance**. It starts at View; the admin sets Manage
  in the ability's **How they get it** dropdown on the card; see
  [Abilities and Administration](admin-access.md#abilities-and-administration-give-a-group-part-of-the-admin-work).
  - **View** shows every switch and whether it is on.
  - **Manage** also lets the member change them.

Someone with View only sees the page read-only, with the reason: "Changing them
needs the Manage level of Feature switches. An admin gives it on the Access
page."

## Changing a switch

Search finds a switch by its name or its description. Change one or several
switches, check what will change, then save. A switch that takes effect only
after a restart says so in the message after saving. A switch the server's
environment sets is locked and says which variable sets it; ask your operator
to remove the variable first.

Every read and change is in the audit log. When a group's ability let the
person in, the row says so (`via_ability`).

## From the CLI (technical)

```bash
agnes admin feature-switches list
agnes admin feature-switches set <name> on
agnes admin feature-switches set <name> off
```

A switch with options takes one of them instead of on or off. The chat agent
uses the MCP tools `admin_feature_switches_list` and `admin_feature_switch_set`
with the same rights.
