# Admin guide: Google MCP servers (Gmail, Calendar, BigQuery and more)

How to create the Google OAuth client that Google's Workspace MCP servers accept, with "Use this client for an AI-powered agent" turned on, and connect Gmail, Google Calendar, Chat, Drive, Docs or Sheets; and what Google BigQuery needs instead.

Audience: administrators.

Google runs its own MCP servers for Gmail, Google Calendar, Google Chat,
Google Drive, Google Docs and Google Sheets. Each person connects
with their own Google account, and Agnes reaches only what that
account may open.

Google accepts a sign-in to these servers only from an OAuth client marked
**Use this client for an AI-powered agent**. Without that option, every
person can sign in, but Google refuses each call with `401 invalid_token`.
The same sign-in still works against Google's ordinary APIs, so the problem
is easy to miss. This page shows how to create the right client.

Google BigQuery's MCP server is different: see [Google BigQuery](#google-bigquery).

## What you need

- A Google Cloud project, and someone who can create OAuth clients and
  enable APIs in it. Use a project of your own Google Workspace
  organization.
- The instance's public URL set as `public_url` under **Server** in
  Instance settings. The redirect URL is built from
  it.
- Access to Google's Workspace MCP servers. Google offers them through its Google
  Workspace Developer Preview Program, so check the Google documentation
  linked from each server's connect screen for the current state.

## Create the OAuth client

Do this once. One client can serve all of your Google MCP sources.

1. In the Google Cloud console, open the project and enable the API of each
   service you want to connect and its MCP API, for example **Gmail API**
   and **Gmail MCP API**, or **Google Calendar API** and **Calendar MCP
   API**.
2. Open **Google Auth Platform**. If the project has no consent screen yet,
   set one up. With the audience **Internal**, only accounts of your
   organization can connect.
3. Open **Clients** and create a new client:
   - **Application type**: Web application.
   - Turn on **Use this client for an AI-powered agent**.
   - **Authorized redirect URIs**: add
     `https://your-agnes.example.com/api/mcp/oauth-client/callback`. The source's page in
     Agnes shows the same URL with a copy button.
4. Save, and copy the client ID and the client secret.

Create a new client for this. Do not reuse the client people sign in to
Agnes with: Google asks for separate clients for signing in and for AI
agents, and it warns that turning the option on for an existing client may
not be reversible.

## Connect the server in Agnes

1. Open MCP sources, press **Connect an MCP server**
   and pick the Google server from the catalog.
2. Press **Set up sign-in**. For Gmail, Google Calendar, Chat, Drive, Docs
   and Sheets, Agnes cannot register a client with Google on its own,
   so it asks for one (for BigQuery, see [Google BigQuery](#google-bigquery)).
   The authorization and token endpoints and the scopes the server publishes
   are already filled in. If they are not, Google's endpoints are
   `https://accounts.google.com/o/oauth2/v2/auth` (authorization),
   `https://oauth2.googleapis.com/token` (token) and the issuer
   `https://accounts.google.com`; the scopes are listed in each server's
   documentation, linked from its connect step. Paste the client ID and the client
   secret, and leave the rest as it is.
3. Pick the groups that get the server, as for any other MCP server.
   People then connect on Settings › Connections with their
   own Google account.

To add another Google server later, enable its two APIs in the same project
and enter the same client ID and secret.

## A source that uses the sign-in client

A Google source set up before Agnes asked for a separate client may
still use the client people sign in to Agnes with. Its page says **Google refuses
this sign-in client**. Create a client as above, press **Enter a new OAuth
client** on the source's page and enter it. Everyone who connected before
connects again: Agnes drops the sign-ins made with the old client.

## Google BigQuery

BigQuery's MCP server accepts the client people sign in to Agnes with,
so it does not need **Use this client for an AI-powered agent**.

- **If Agnes signs people in with Google**, **Set up sign-in** in the
  catalog, or **Register OAuth client** on a BigQuery source's page, uses that
  sign-in client. Open it in the Google Cloud
  console and add `https://your-agnes.example.com/api/mcp/oauth-client/callback` to its
  **Authorized redirect URIs** (the source's page shows the same URL with a
  copy button), and enable the **BigQuery API** in that client's Google Cloud project.
- **If Agnes does not sign people in with Google**, create a Web
  application client as described in [Create the OAuth
  client](#create-the-oauth-client), but leave **Use this client for an
  AI-powered agent** off and enable the **BigQuery API** in its project
  instead of a Workspace API. Enter it in the catalog's next step, or with
  **Enter OAuth client** on the source's page.

## When people cannot use a Google server

- **People connect, but every call fails** with a message that the source
  refused a sign-in it issued moments ago, or with `401 invalid_token`: the
  client lacks **Use this client for an AI-powered agent**. Create a new
  client with the option on and enter it on the source's page.
- **Google shows an error about the redirect URL** during sign-in: the
  client's authorized redirect URIs do not contain the URL the source's page
  shows. Add it exactly as shown there, with the same scheme and without a
  trailing slash.
- **An action fails because Google wants it confirmed**, such as sending an
  email or reading external items: Google asks a person to confirm it, and
  Agnes answers with the person's approval card, which shows Google's
  question. In YOLO mode Agnes answers the question for the person, and
  in Auto mode when the action is not critical, so a chat or a routine goes on
  without a card. At Always ask, when the action ran without a card, Google
  refuses it, and the next try asks for approval on a card. An MCP client such as Claude Code
  cannot show that card yet, so there the action is refused with a pointer to
  run it from a Agnes conversation. When Google
  asks to confirm a read, such as opening one spreadsheet, only that same
  read asks on a card. Your Google Workspace admin decides which actions
  Google asks to confirm.
- **Google says the account is not allowed** (`org_internal`): the consent
  screen's audience is Internal and the person signed in with an account
  outside your organization. Sign in with the work account.

For how MCP sources work in general, see [Admin guide: setting up your
instance](admin-guide.md).
