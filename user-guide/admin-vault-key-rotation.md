# Admin guide: Rotating the vault key

How to replace the key that seals stored secrets without an outage, and how to tell when the old key can go.

Audience: administrators.

Agnes keeps stored secrets (datasource credentials, tokens, signing secrets and each person's connected
accounts) sealed with a key that the server reads at start. You can replace that key without an outage: the server
accepts a list of keys, seals new values with the first one and opens older values with any key in the list.

## Rotate the key

1. Make a new key and put it first in the key list, then deploy so the server restarts. The list is
   comma-separated, newest first: `new-key,old-key`.
2. Optionally turn on **vault_aes256_writes** in the server configuration. New values are then sealed in the AES-256
   format, which records which key sealed them. Turn it on only when no instance of your deployment will be rolled back
   to an older release, because an older release cannot read that format.
3. Run `agnes admin vault rotate-key`. It re-seals every stored secret under the newest key in batches, replaces a value
   only after the new one reads back correctly, and is safe to run again or to resume with `--cursor`.
4. Run `agnes admin vault status`. It counts the stored secrets under each key. A key marked as having no rows, with no
   unreadable rows left unexplained, can be removed.
5. Remove the old key from the list and deploy again.

## Before you start

Every part of Agnes that reads secrets (the web app, the worker, the scheduler, the bots and every other
replica) must run with the new key list before you run `rotate-key`. A release from before key lists cannot read a list
at all, so keep a single key until you are sure no instance will be rolled back to one. Before any rollback, reduce the
list to the one key that seals the stored secrets: the old key if `rotate-key` has not run, or the new key once `status`
shows no rows under the old one. Never roll back partway through a rotation.

## Notes

- Both commands need an administrator and an instance on the Postgres app-state backend.
- A value that no key in the list can read is reported as unreadable and is never changed.
- OAuth client secrets of the MCP connector have their own key list; the commands handle both.
- The commands never show a key or a secret, only key ids and counts.
