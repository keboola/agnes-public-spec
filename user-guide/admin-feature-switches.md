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

## Handing out the Go client

`go_client_downloads` (off by default) lets this server hand out the agnes
client written in Go, so those clients update themselves from it. Off, the
server lists and serves no Go client and no Go client updates; the Python
CLI is not affected. On, a CLI that people installed with uv (the install
script, or `uv tool install`) updates itself to the Go program of its system
at its next update, and the install script installs it; a system the server
has no Go program for, and Alpine Linux, keep the Python CLI. Turn it off to
stop a bad release at once: at its next update every installed Go program goes
back to the Python CLI, and sign-in, settings and workspaces stay as they
are.

`go_client_systems` chooses which systems get it: `mac`, `mac_and_linux` (the
default) or `all`, which adds Windows. Start with Macs and widen it step by
step. People on a system left out keep the Python CLI, and a Go program already
installed there goes back to it. A CLI from an older release first updates to
the current Python CLI and moves to the Go program at the update after that, so
that Claude Code or another app that has Agnes open keeps working through the
change. If such an app was already open before that first update, the move waits
until the app is closed. Agnes tells the person which app to quit, and
[the update reports](usage-reporting.md) show you who is waiting and
for how long.

`go_client_in_chat` (off by default) does the same for chats that run on a
person's Computer: the commands the assistant runs and its local tools use the
Go client, so they start faster. The Computer downloads it once per release, in
the background, and the chat uses the Python client until it is there. Turn it
off to put new chat sessions back on the Python client; a session that is
already running keeps the client it started with. Chats in a sandbox container
always use the Python client.

## From the CLI (technical)

```bash
agnes admin feature-switches list
agnes admin feature-switches set <name> on
agnes admin feature-switches set <name> off
```

A switch with options takes one of them instead of on or off. The chat agent
uses the MCP tools `admin_feature_switches_list` and `admin_feature_switch_set`
with the same rights.
