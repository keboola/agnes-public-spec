# Admin guide: restoring after a database restore, and lake tables

What to run after the Postgres database of a Kubernetes instance is restored to an earlier point, and how to bring one lake table back or drop a custom connector's table.

Audience: administrators.

This page applies only to an instance that runs on Kubernetes with
Agnes's Kubernetes deployment profile, where tables live in a lake on
object storage and files live in a storage bucket. On any other instance the
commands below answer that they are not available. Your operator sets the
profile up; you do not change it here.

## Who can run this

Admins, and members of a group that holds the ability for that part (Grant
access on the group's card on Access, under **Administration**):

- **Lake snapshots** (under **Data**). **View** lists a lake table's snapshots.
  **Manage** also brings a lake table back to a snapshot and deletes a custom
  connector's table. Neither can be undone, which is why this is its own
  ability.
- **Maintenance** (under **Instance**). **View** lists background jobs and
  scheduled jobs and the cache warm-up state; what a job was given and its
  error show as `withheld`. **Manage** also reconciles storage,
  warms the cache and runs the retention and blocked-bundle purges. A restore or
  drop that takes longer than a minute keeps running; following its job needs
  Maintenance View.

Starting a job, the database backend state and anything that runs code on the
server stay with admins.

## After the database is restored

Restoring the Postgres database returns the rows to an earlier moment. The
bucket keeps everything written since, so for a short while the two disagree: a
conversation may have a newer save in the bucket than its rows say, or a row may
name an object that no longer exists. **Storage reconcile** compares them and
puts the rows right. Run it after every restore:

```bash
agnes admin storage reconcile            # report and repair what is certain
agnes admin storage reconcile --json     # the same, as JSON
```

Then ask your operator to restart the three Agnes Deployments (`agnes-api`,
`chat-gateway`, `agnes-worker`), so no process keeps state from before the
restore.

Reconcile does these things, and says how many of each it found:

- **Tables.** It rebuilds the sync state of every lake source from the lake, so the
  next sync starts from what the lake really holds.
- **Conversations.** For each conversation it reports a save in the bucket that is
  newer than the restored rows and that checks out. It does **not** adopt it by
  itself: a newer save may be work the restored history no longer knows. Adopt one
  by naming it with `--adopt <object>` (repeat the option for more). A conversation
  adopted this way is rebuilt from the save and restarts its agent session without
  the lost history, unless the save is within the turns the restored rows already have.
- **Missing objects.** A row whose object is gone is listed, with the earlier
  versions of the object that are still recoverable.
- **Everything else it can prove.** It rebuilds data-app dependency-cache rows and
  marketplace tree rows from newer objects, reports repository generations and
  Store versions that have no row (adopted by name), updates transcript rows from a
  newer version, reports distribution files a table names but the bucket lacks, and
  adds pending rows for Jira issues written after the restore point. Use
  `--since <time>` to name the restore point for Jira; without it the newest pending
  row decides.
- **Cleanup safety.** It renews the instance's configuration epoch and adopts the
  bucket's collection epoch. Until it does, the daily cleanup of old objects
  refuses to run, so a restored database cannot lose an object it still names.

The command exits with an error when a step failed or an adopt request was
refused, and says which. Run it again after fixing the cause. Only one run goes
at a time; another answers that a run is in progress. The reconcile runs as a
background job; when it takes longer than a minute the command prints the job id
instead of the report: follow it with `agnes admin jobs show <job id>`. It is audited as
an instance setting, with counts only.

Replaced files and old objects are kept for **an instance setting** (7 by
default) before they are deleted. Keep it at least as long as the age of the
oldest backup you may restore; your operator can read it in
Instance settings.

## Bring one lake table back

If a sync wrote bad data, return one table to an earlier lake snapshot:

```bash
agnes admin lake restore-table <source> <table> --version <snapshot number>
```

One step recreates the table from that snapshot and copies the table's sync state
of the same snapshot, so the data and the watermark of the next sync go back
together. The command waits up to 60 seconds; a longer job keeps running and its
id is printed, and `agnes admin jobs show <id>` follows it. The snapshot number
is the lake's own; list the ones a table can go back to first:

```bash
agnes admin lake snapshots <source> <table>             # newest first, 20 rows
agnes admin lake snapshots <source> <table> --limit 100 --json
```

Each row has the snapshot number, its time, and the table's row count and sync
watermark (`last_sync`) at that snapshot, so you can pick the last good one.
The listing is read-only, comes from the server only, and ends with `source: server`.
Snapshots older than the lake's retention (7 days by default) are gone.

## Drop a custom connector's table

```bash
agnes admin lake drop-table <source> <table>
```

removes the table, its view and its sync state from the lake. A table that is
registered under Tables is refused: unregister it instead. A
connector that still produces the table publishes it again at its next sync.
`drop-table` is for a custom connector's leftovers.

The three commands are admin only; `restore-table` and `drop-table` are audited.
