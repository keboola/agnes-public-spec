# Connecting Claude Desktop, Claude.ai, ChatGPT, Microsoft 365 Copilot and Gemini Enterprise

Add Agnes as a connector to an assistant that runs in its vendor's cloud.

These assistants reach Agnes from their vendor's cloud, not from your
computer. The connector URL, the sign-in and what your assistant can do are the
same as in [Connecting your AI tools](connect-your-tools.md).

| Tool | How you add Agnes | How you sign in |
|---|---|---|
| Claude Desktop | Settings → Connectors → **Add custom connector**, name it **Agnes**, paste the URL | A browser window opens; sign in and click **Allow** |
| Claude.ai | Settings → Connectors → **Add custom connector**, name it **Agnes**, paste the URL | Browser sign-in, then turn the connector on in a chat |
| ChatGPT | Add a remote MCP server in the connector settings | Browser sign-in and consent |

**Claude.ai and Claude Desktop on Team or Enterprise plans:** only a workspace
admin can add a custom connector, so the button is greyed out for everyone
else. That is expected. Check your Connectors list first, because an admin may
already have added Agnes for the whole workspace. If it isn't there, the
Claude.ai and Claude Desktop guides have a **Copy request for your admin**
button with a ready-made message you can send.

For a shared assistant that supports browser sign-in, use a team-managed connector if the vendor offers one. Ask an admin to choose the service account on the sign-in page. The connection survives the admin leaving Agnes, but the vendor may remove a connector owned by that person.

## Microsoft 365 Copilot

There is nothing to install and no connector URL to copy. Your Microsoft 365
administrator adds the Agnes agent for your organization. After that, each
person:

1. Opens [Microsoft 365 Copilot](https://m365.cloud.microsoft), chooses
   **Plugins** or **Agents** in the left pane, and picks Agnes.
2. Asks a first question, signs in to Agnes with their work account when
   Copilot asks, and allows access.

If Agnes is not in the list, ask your Microsoft 365 administrator to make
the agent available to you. The setup page shows these steps when your
Agnes admin has ticked Microsoft 365 Copilot for it.

## Gemini Enterprise

Gemini Enterprise can use Agnes as a custom MCP server. Unlike Claude or
ChatGPT, it does not register itself when it connects. Its setup form asks for a
**Client ID** and a **Client Secret** instead. Someone registers Gemini Enterprise
with Agnes once, gets the two values, and enters them in that form. After
that, each person signs in with their own Agnes account and sees only what
they can see in Agnes.

The setup is done by whoever manages Gemini Enterprise for your company in Google
Cloud. Everyone else only signs in.

### Step 1: get a Client ID and Client Secret

Run this once, from any computer:

*(Technical example omitted from the public copy.)*

The answer contains `client_id` and `client_secret`. The secret does not expire.
Keep it as private as a password, and don't paste it into a chat or a ticket.

### Step 2: add Agnes in Gemini Enterprise

In Gemini Enterprise, add a custom MCP server data store, following
[Google's guide](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server).
Fill in the form like this:

| Field | Value |
|---|---|
| MCP server URL | `https://your-agnes.example.com/api/mcp/http` |
| Authorization URL | `https://your-agnes.example.com/api/mcp/http/authorize` |
| Token URL | `https://your-agnes.example.com/api/mcp/http/token` |
| Client ID, Client Secret | the values from step 1 |
| Scopes | `read` |
| Use HTTP Basic Authentication | on (Google's default) |
| Enable PKCE Support | on |

Click **Verify Auth** and sign in to Agnes. The Agnes page that opens
says you will be sent to `vertexaisearch.cloud.google.com`. That is Gemini
Enterprise, so click **Allow**.

Then enable only the actions your people need. Agnes offers more tools than
the 100 actions Google recommends enabling for one data store.

### Step 3: each person signs in

The first time Gemini Enterprise uses Agnes for someone, it asks them to
sign in to Agnes and click **Allow**. From then on it works as that person,
with their permissions.

### If the Gemini Enterprise setup fails

| What you see | What to do |
|---|---|
| Step 1 answers `Redirect URI not allowed` | Your admin has replaced the built-in callback list. Ask them to add `https://vertexaisearch.cloud.google.com/oauth-redirect` to an instance setting in Instance settings. |
| **Verify Auth** fails after you click **Allow** | Check that **Use HTTP Basic Authentication** is on and that the Client ID and Secret are copied whole. Step 1 registered the client for HTTP Basic, so turning it off makes the sign-in fail. |
| Sign-in fails before the Agnes page opens | Check that **Enable PKCE Support** is on. Agnes requires it. |

### The Gemini app is different

The Gemini app at gemini.google.com is not Gemini Enterprise. Google offers custom
connectors in the Gemini app only to personal Google accounts in the US (see
[Google's help](https://support.google.com/gemini/answer/17209137)). A work
account cannot add Agnes there.
