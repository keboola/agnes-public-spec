# Security

## Summary

Agnes gives AI agents that execute code governed access to data worth protecting, so its security design starts from one rule: **the agent and its sandbox are trusted for nothing.** Agents run in per-session sandboxes that hold no API key and no user token; every request they make passes the same authorization checks as an external call, and none of them can make admin changes. Credentials are encrypted at rest, untrusted input is handled by explicit controls, outbound network access from sandboxes is restricted by default, and the instance refuses to start or to enable a feature rather than run insecurely.

## Who uses it

| Role | What they rely on |
|---|---|
| Security reviewer | The trust model, sandbox and credential guarantees, untrusted-input controls, egress posture, disclosure process. |
| Operator | Boot-time gates, secret storage, network posture and sandbox egress allowlist, image provenance, upgrade channel. |
| Administrator | Secrets vault, approval settings for agent actions, token revocation. |
| Every user | Their own access boundary holds on every surface, including through agents. |

## What you can do

### Trust model

| Party | Trusted for |
|---|---|
| Operator (whoever runs the host) | Everything: host, database, keys, reverse proxy |
| Organization admin | Reading and administering organization data; actions are audited |
| Authenticated user | Their own grants; cannot self-elevate through the API |
| The agent and its sandbox | Nothing; the server re-derives authority on every request |
| Content the agent reads (query results, connector data, skills, files, messages) | Nothing; treated as untrusted input |
| Model provider | Sees prompts and tool traffic, inherent to the product |

One instance serves one organization. Users inside an instance are separated by grants, per-user workspaces and per-session sandboxes; mutually distrusting organizations run separate instances.

### Credentials never enter the sandbox

- A sandbox receives neither the model API key nor the user's token. It works only with a short-lived credential limited to its own session.
- Model calls from the sandbox go through Agnes, which supplies the real model credential outside the sandbox.
- Requests the sandbox makes to Agnes pass the **same** authorization checks as any external call; there is no privileged back channel. From a sandbox, admin changes and the creation of durable credentials are refused.
- A session's access ends when the session is stopped or ended.
- Consequence: a filesystem dump, environment leak or leaked transcript inside a sandbox yields no reusable credential; the worst case is one session's authority, time-limited, with no admin changes.
- Agents additionally have their pinned model and monthly token budget enforced before any spend.

### Sandboxed execution

- Each chat or agent session runs in its own hardened container: non-root, all capabilities dropped, no privilege escalation, resource limits, no container-runtime socket inside. Killing a session destroys its sandbox.
- Cloud metadata endpoints are unreachable from sandboxes; a sandbox where this cannot be confirmed is not used.
- In chat, the agent asks the person on an approval card before it: calls a tool of a connected service (unless an admin has marked that tool read-only), runs a deleting or otherwise high-impact shell command, makes an admin or app change through the Agnes CLI, or leaves plan mode. A call that would share something with everyone or publicly asks unless the person chose YOLO mode, which an admin has to allow first. Admin changes from an admin's own chat follow per-category Allow, Ask or Deny settings.
- Hosted data apps run in their own containers behind an access-checked proxy, wake on request and sleep when idle.
- Rendering and screenshotting of published pages run in disposable, read-only, capability-less browser containers on isolated networks with hard lifetimes.

### Network and egress posture

| Workload | Default posture |
|---|---|
| Chat and agent sandboxes | No route off the host (default); optionally an allowlist through a fail-closed egress proxy that refuses private and loopback ranges; "open" only if an admin chooses it |
| Workflow agent steps (in preview) | Isolated per step; outbound connections reach only the hosts the step declares, never private, loopback or metadata addresses, and only while the step runs |
| Hosted data apps | Only route out is an egress proxy that refuses private ranges and metadata endpoints and fails closed when down |
| Render and preview browsers | Every navigation, redirect and subresource passes the same outbound controls |
| The instance itself | Reached only through a TLS-terminating reverse proxy; outbound calls to user-supplied URLs pass server-side request forgery checks |

### Secrets vault

- Connector credentials, MCP secrets, chat-platform tokens and named connection secrets are stored encrypted in the database with an operator-held key.
- With no key configured, Agnes refuses to store a credential (and the UI says so) instead of storing plaintext.
- Personal access tokens and CLI sign-in codes are stored only as hashes; the plaintext is shown once.
- Saved credentials are never shown again; admins replace them.

### Untrusted input handling

- **SQL**: the query API is read-only and answers only over registered, granted tables; it cannot read files from the server or reach remote locations.
- **SSRF**: user-supplied URLs that point at private, loopback or link-local targets are refused, including through DNS tricks.
- **Path traversal**: archives (marketplace, store, workspace templates, uploads) cannot write outside their destination, and their size and entry counts are capped.
- **Credential egress**: a stored credential cannot be aimed at an arbitrary host; extensions, credential references and destination hosts are separately allowlisted.
- **Rendering**: authored templates render in a sandbox; markdown and HTML reaching the browser are sanitised.
- **Client IP**: taken only from trusted proxies, so a caller cannot spoof it with a forwarded header.
- **Uploads to the skills store** pass guardrails before publication.
- **Web requests**: state-changing requests are protected against cross-site request forgery.

### Boot-time and configuration gates

- The instance refuses to start in production without a sufficiently long signing secret.
- Chat refuses to enable without its required secrets.
- Unknown token surfaces and unknown agent scope modes fail closed to the narrowest authority.
- Sensitive feature switches that would expose a backend not running are locked in the admin panel with the reason shown.

### Responsible disclosure

- Report suspected vulnerabilities privately through the private vulnerability reporting channel of the Agnes source repository; do not open a public issue, pull request or discussion.
- Include the affected version, the deployment shape and reproduction details; acknowledgement is aimed for within a few business days.
- Security fixes ship in new builds. Self-hosted operators should keep their installations current because older versions receive no backports.
- In scope: the application, CLI, connectors, agent runtime, web surfaces and packaging. Out of scope: the operator's own infrastructure, third-party services, and findings that require an already-compromised operator or admin account.

## Governance and security

- **Authority is re-derived per request** for people, tokens and agents; nothing is trusted from a snapshot or a token claim beyond identity.
- **Data access is server-side on every surface**; see [governance-access-control.md](governance-access-control.md).
- **Changes are audited**; see [governance-audit-and-compliance.md](governance-audit-and-compliance.md).
- **Every control described on this page is implemented.** A detailed security statement is part of the source available to customers under licence; security questions beyond this page go to the vendor.

## Available on

| Surface | Capabilities |
|---|---|
| Web app (admin) | Instance secrets, chat approval categories and trusted sources, token revocation, locked switches with reasons |
| CLI | Connection secrets entered by prompt, never on the command line; token list and revoke |
| All surfaces | The same server-side authorization and audit |

## Deployment notes

- All defenses run inside the self-hosted instance; no external security service is required.
- The operator provides the signing secret and the vault key; managed deployments keep them in a cloud secret manager rather than in VM metadata.
- TLS is terminated by the bundled reverse proxy (internal CA, public ACME or self-signed) or the operator's own terminator.
- Images can be mirrored into the operator's own registry and pinned by digest.
- Data at rest on the host is protected by the operator's disk encryption; Agnes encrypts secrets itself.
