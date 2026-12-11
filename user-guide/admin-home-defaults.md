# Admin guide: Default numbers on Home

Make a number appear first on Home for everyone or for a group, without anyone pinning it.

Audience: administrators.

A default number is a number you choose for the Home of everyone, or of the members of one access group. It shows under **Your numbers**, before the numbers each person pinned, so the figures a team needs are in front of them without each person pinning them.

## Set one

Open **Default numbers on Home** in the admin menu, choose **Add**, pick who sees it (**Everyone** or a group) and the source: a query of an artifact with live data, or a number a hosted app declares as a metric.

You can also use `agnes admin home-defaults list|add|remove|reorder`, or the `admin_home_defaults_*` tools from an agent.

## What people see

- A person sees a default only when they can read its source. Someone who can't sees nothing extra, and no message that it exists.
- The value is read with each person's own access, so two people can see different values for the same default.
- A default is never copied into anyone's pins and doesn't count toward their eight. A person can hide one for themselves, which changes nothing for anyone else.
- Defaults don't start personal monitoring.

## Limits

An instance holds at most four defaults. Raise or lower this with an instance setting in Instance settings (0 to 8); the change applies on the next request. Removing a default takes it off every Home at once and never touches a pin.
