# Admin guide: handing over a leaver's apps

See every app with its owner and sharing, find the apps a deactivated person still owns, and move them to someone else.

Audience: administrators.

When a person is deactivated their apps stay theirs and keep running as they
were. An admin can see who owns what and move the apps to an active person.

## Look before you move

- `agnes admin apps inventory [words]` lists every app with its state, sharing
  (`private`, `shared`, `workspace`), owner and whether the owner is still
  active. Filter with `--owner-status deactivated`, `--owner`, `--state`,
  `--sharing`, `--include-trashed`.
- `agnes admin apps overview` counts apps by state, owner status, sharing and
  kind.
- `agnes admin apps deactivated` lists deactivated people who still own apps.
- `agnes admin apps owned-by <person>` lists one person's apps and marks the
  ones that read data as their owner.

The same lists are in **Admin > Apps**, where an app whose owner is deactivated reads
"(deactivated)" after the owner's name and the **Owner status** filter picks those apps. The
MCP tools are
`admin_data_apps_inventory`, `admin_data_apps_overview`,
`admin_data_apps_deactivated_owners` and `admin_data_apps_owned_by`.

## Move the apps

`agnes admin apps reassign --from <person> --to <person>` moves up to 25 of the
apps the person still owns; when more are left it prints `--after <slug>`, so run it again with that until none is left. Name apps with
`--app <slug>` (up to 25) to move only those. MCP: `admin_data_apps_reassign`.

- An admin moves a deactivated person's apps. An active person's apps need a
  super admin.
- Each moved app is stopped and its credentials revoked, so someone who may
  deploy it has to redeploy it. A service app keeps running; only its drafts
  stop.
- An app that reads data as its owner is skipped (`needs_confirmation`) until
  you add `--confirm-owner-data-access`: afterwards it reads what the new owner
  can reach.
- Every moved app has its own audit row, plus one summary row per request.

To move a single app use `agnes admin apps transfer`.
