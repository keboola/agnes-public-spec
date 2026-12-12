# Admin guide: GitHub

Sync Markdown from a public GitHub repository branch into a searchable Collection.

Audience: administrators.

Connect a public GitHub repository to make its Markdown documentation searchable in
Agnes. Each document keeps its repository path and a GitHub link to the revision
that was indexed. The connection requires PostgreSQL and uses public access without a
GitHub token.

## Connect a repository

1. In Data sources, choose **Add source**, select **GitHub**,
   and continue. On an instance without a vault, choose **Add GitHub source**.
2. Enter `owner/repo` or paste the public repository URL, then enter its branch.
   The form starts with `main`.
3. Choose an empty, private Collection you own and that no other connection uses,
   or choose **Create a private Collection…**. Set the sync schedule. The default
   is every six hours.
4. Choose **Save connection**. Agnes checks access to the branch before saving. Choose
   **Sync now** in the connection details to start the first run, or let the schedule
   start it. Open the destination Collection to check that its documents are indexed.
5. In the Library, share the Collection with the people or groups who
   should be able to search it. Access in Agnes follows Collection and file grants.

## Maintain the connection

Use **Test connection** to check that the branch is still accessible. Use **Sync now**
in the connection details to check for changes. A run reads the Markdown files in the
selected branch, indexes changes and removes files that have disappeared. If a
replacement fails to index, its previous version stays searchable.
If the run fails, check the last sync result and details before retrying. When at
least ten documents are stored, removing more than half of them requires confirmation.
Check the branch, then choose **Remove them and sync** if the removals are expected.

You can change the name or schedule after setup. Choose a manual schedule to pause
automatic runs. To connect a different repository or branch, create another connection
with its own Collection. Deleting the connection stops sync and keeps the indexed
documents in the Library. Disconnect the source before deleting its Collection.

## What sync covers

The connection reads non-empty UTF-8 `.md` and `.markdown` files present in the branch’s
source archive, including files in subfolders. Each source file becomes one searchable
document. Use this connection for repository documentation such as specifications and
handbooks.
