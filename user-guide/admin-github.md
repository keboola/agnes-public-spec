# Admin guide: GitHub

Sync Markdown from a public or private GitHub repository branch into a searchable Collection.

Audience: administrators.

Connect a GitHub repository to make its Markdown documentation searchable in
Agnes. Each document keeps its repository path and a GitHub link to the revision
that was indexed. Connections require PostgreSQL. **Public** is the default, including
for existing connections, and uses GitHub's public access. **Private** requires a
GitHub App and a configured vault.

## Prepare a GitHub App for a private repository

1. In GitHub, create or select a GitHub App with **Contents** set to **Read-only**
   under **Repository permissions**.
2. Install the App on the account or organization that owns the repository. Select the
   repository when granting access. [GitHub installation guide](https://docs.github.com/en/apps/using-github-apps/installing-your-own-github-app)
3. Copy the App ID from the App's settings and the installation ID from the URL of its
   installation settings. Generate and download the App's PEM private key.
   [GitHub private key guide](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps)

## Connect a repository

1. In Data sources, choose **Add source**, select **GitHub**,
   and continue. On an instance without a vault, choose **Add GitHub source**.
2. Select **Public** or **Private** under **Repository visibility**. Enter `owner/repo`
   or paste the repository URL, then enter its branch. The form starts with `main`.
   For **Private**, enter **GitHub App ID** and **Installation ID**, then choose the
   downloaded file under **Private key (PEM)**. Agnes stores the key in the vault
   and uses a short-lived token scoped to reading that repository.
3. Choose an empty, private Collection you own and that no other connection uses,
   or choose **Create a private Collection…**. Set the sync schedule. The default
   is every six hours.
4. Choose **Save connection**. Agnes checks access to the branch before saving. Choose
   **Sync now** in the connection details to start the first run, or let the schedule
   start it. Open the destination Collection to check that its documents are indexed.
5. In the Library, share the Collection with the people or groups who
   should be able to search it. Access to the synced copy follows Collection and file
   grants in Agnes. The **Open in source** link to a private file requires
   access to that file on GitHub.

## Maintain the connection

Use **Test connection** to check that the branch is still accessible. Use **Sync now**
in the connection details to check for changes. A run reads the Markdown files in the
selected branch, indexes changes and removes files that have disappeared. If a
replacement fails to index, its previous version stays searchable.
If the run fails, check the last sync result and details before retrying. When at
least ten documents are stored, removing more than half of them requires confirmation.
Check the branch, then choose **Remove them and sync** if the removals are expected.

You can change the name or schedule after setup. Choose a manual schedule to pause
automatic runs. For a private connection, use **Rotate private key** in the connection
details to replace the key for the same App. Create another connection with its own Collection
to change the repository, branch, access mode or App installation. Deleting the
connection stops sync and keeps the indexed documents in the Library. Disconnect
the source before deleting its Collection.

## What sync covers

The connection reads non-empty UTF-8 `.md` and `.markdown` files present in the branch’s
source archive, including files in subfolders. Each source file becomes one searchable
document. Use this connection for repository documentation such as specifications and
handbooks.
