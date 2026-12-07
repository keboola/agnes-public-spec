# Admin guide: cloud agents through your company sign-in

Let a cloud agent such as Grok Bot reach the MCP endpoint as the signed-in person, through an identity-aware proxy, with the tools you allow and a full audit trail.

Audience: administrators.

A cloud agent such as Grok Bot runs on someone else's computer. Giving it a
personal token means the token sits where the agent's model can read it. Edge
identity removes that token: an identity-aware proxy in front of Agnes
signs the person in with your company's sign-in, and forwards a signed assertion
that names them. Agnes checks the signature and runs the call as that
person.

## How it works

- A request that carries a valid assertion for your proxy's audience runs as the
  Agnes account with the same email address. Agnes never creates an
  account this way, and never matches a service account.
- That connection gets the same tools as any other MCP connection of that
  person: tools that change things too, and admin tools for an admin. Your
  allowlist narrows it: a filled list allows exactly the tools on it, an empty
  one every tool the person may use.
- A tool from a connected MCP source is offered when it is on the allowlist
  under the name the agent sees, under the same rules as for any other MCP
  connection of that person: it has to be granted to one of the person's
  groups, and an admin reaches it without a grant. For a source where each person signs in with their own account, the person
  also has to connect it in Settings › Connections
  first.
- A call to any other tool is refused before it runs, as if the tool did not
  exist.
- Every call is written to the audit log as an instance setting, with the edge
  subject and the proxy's request id. A refused sign-in is written as
  `login_failed` with the provider `mcp_edge_identity` and a reason code.
- A request without an assertion, or with an assertion for another audience,
  is handled exactly as before.

## Before you start

You need an identity-aware proxy in front of the MCP address that signs each
forwarded request with RS256 and publishes its signing keys at an https address.
Cloudflare Access with managed OAuth does this. From the proxy you need:

- the address of its signing keys,
- its issuer,
- the audience tag of the application in front of Agnes.

## Set it up

1. Open Instance settings and find the *Edge identity*
   group under *Integrations*.
2. Fill in **Signing keys address**, **Issuer**, **Audience**, **Allowed email
   domains** and **Tools the agent may use**. Pick the tools from the list:
   search by name or by what a tool does, and pick a group's name to add every
   tool in it. Include `whoami`: the checks below and the user guide use it.
   For Cloudflare Access, keep the defaults of **Assertion header** and
   **Request id header**.
3. Save. Agnes fetches the signing keys while saving and refuses an address
   that does not answer with a usable key.
4. Turn on **Trust an edge proxy's identity**.
5. To keep the agent to reading, list only tools that read.

For Cloudflare Access the values look like this, with your own team name and
audience tag:

| Field | Value |
|---|---|
| Signing keys address | `https://<team>.cloudflareaccess.com/cdn-cgi/access/certs` |
| Issuer | `https://<team>.cloudflareaccess.com` |
| Audience | the application's *Application Audience (AUD) tag* |

The changes apply without a restart.

## Check it

1. Confirm that the usual sign-in still works: a person using a Agnes
   token connects as before.
2. Have one person connect the agent through the proxy and ask it to run
   `whoami`. It answers with that person's name and email.
3. Look for that call in the audit log: an an instance setting row with the edge
   subject and request id.

## Reason codes for refused sign-ins

| Code | Meaning |
|---|---|
| `invalid_assertion` | The assertion failed verification, for example a bad signature or an expired token. |
| `issuer_mismatch`, `audience_mismatch` | The assertion came from a different issuer, or is not addressed to your audience. |
| `missing_email`, `missing_sub` | The assertion does not name the person. |
| `malformed_header`, `forbidden_header`, `no_signing_key` | The assertion header is repeated or too large, or the token's own header is unusable or points at its own keys. |
| `unknown_signing_key` | The assertion was signed with a key the proxy does not publish. |
| `jwks_unavailable`, `jwks_invalid`, `jwks_too_large` | Agnes could not fetch the signing keys, or got no usable key. |
| `no_account` | No account has the assertion's email address. |
| `account_inactive` | The account is deactivated. |
| `invalid_email`, `email_domain_not_allowed` | The email address is malformed, or its domain is not in **Allowed email domains**. |
| `not_a_person` | The email belongs to a service account. |

## Turn it off

Turn off **Trust an edge proxy's identity**. Agnes then ignores the
assertion header, and the agent's requests are refused like any other request
without a token.

## Tips

- Keep **Tools the agent may use** short. An empty list gives the agent every
  tool the person may use.
- Tell your users the connector address and point them to
  [Connect Grok Bot with your company sign-in](grok-bot-company-sign-in.md).
- People need an active Agnes account with the same email address their
  company sign-in uses.
