# Running Agnes yourself: what you need

This page answers one question: **what does our organization need so that Agnes runs on our own infrastructure?** It is written for the platform, security and data teams who would run it, and for an agent preparing an assessment for them. [Deployment](deployment.md) is the shorter summary of models and options; [Architecture overview](overview.md) says what each part does.

## The short answer

You need **one Linux server with Docker, a hostname with a TLS certificate, access to a language model, a sign-in provider (or local passwords) and an agreement with Keboola that gives you the images**. Agnes brings the rest, including its database. No account with any particular cloud provider is needed, and no GPU.

There are two ways to run it yourself:

| | **One server (Docker Compose)** | **Kubernetes (Helm chart)** |
|---|---|---|
| Status | Available; the recommended way to start | **In preview**: for evaluation and pilots arranged with Keboola, not yet for production data |
| You provide | One Linux VM or physical server with a persistent disk | A Kubernetes cluster, a Postgres server and object storage |
| Database | Bundled Postgres, or your managed Postgres | Your Postgres |
| Data | On the server's persistent disk | In your object storage and your Postgres; no persistent volume for application data |
| Agent sandboxes | Containers on the same server | Separate pods in a separate namespace, on a separate node pool |
| Scaling | A bigger server | Replicas and node pools |
| Losing a machine | Restore the server from backup | Pods move to another node; web and chat run two replicas each |
| Upgrade | Pull the new image and restart; a short interruption | Rolling update; the web app keeps serving, and chats reconnect |
| Skills needed | Linux, Docker, TLS, backups | Kubernetes, Helm, Postgres, object storage, workload identity |

If you do not want to run it at all, Keboola can run a dedicated instance for you in a cloud environment of its own (the **managed** model in [Deployment](deployment.md)).

**Which one to pick.** Start with one server unless your organization only runs software on Kubernetes. It has fewer moving parts and is the path that is ready for production. The application and its features are largely the same on both; the differences are under [What is different on Kubernetes today](#what-is-different-on-kubernetes-today).

## Checklist: what to have ready

Everything below applies to both ways. Who usually owns it is in the last column.

| # | You need | Details | Usual owner |
|---|---|---|---|
| 1 | **A licence agreement and image access** | Images come from a private registry; Keboola grants your organization a pull credential. You can copy them into your own registry. | Procurement |
| 2 | **Somewhere to run** | One Linux server, or a Kubernetes cluster. Sizes are below. | Platform team |
| 3 | **Hostnames** | One for the app. Publishing documents (Artifacts) needs a second one, on purpose: published pages are kept on a separate origin from the app. Hosted data apps with their own addresses need a wildcard name. Names may be internal only. | Network team |
| 4 | **TLS certificates** | From your internal CA, from a public CA, or obtained automatically from Let's Encrypt (this one needs a public DNS name and ports 80 and 443 reachable from the internet). TLS can end at the bundled proxy or at your own load balancer. | Network or security team |
| 5 | **A language model** | An Anthropic API key, Google Vertex AI, or your own model gateway. See [Language models](#language-models-and-where-your-data-goes). | Data or AI team |
| 6 | **Sign-in** | Microsoft Entra ID, Okta, another OpenID Connect provider, or Google Workspace. Local passwords work with no setup. LDAP and SAML are not offered. | Identity team |
| 7 | **A place for secrets** | A handful of generated keys, kept in your secret manager. One of them encrypts every credential stored in Agnes: **losing it makes those credentials unrecoverable**, so keep a copy outside the system. | Security team |
| 8 | **Firewall rules** | Inbound HTTPS from your users; outbound to the few destinations you enable. See [Network](#network). | Network team |
| 9 | **Backups** | Your own backup of the database and the data, with a restore test. | Platform team |
| 10 | **Read access to your data** | A service credential for each warehouse or document system you want to connect. Not needed to get started. | Data team |
| 11 | **A first administrator** | One person's e-mail address and a generated first password, changed at first sign-in. | You |
| 12 | Optional: an e-mail relay | For invitations and notifications. Without it, an admin hands over invitation links. | Platform team |

**People.** For one server, plan on a named platform engineer who owns installation, upgrades and backups, and a data person who connects sources and decides who sees what, plus short involvement from identity, network and security.

**Time.** Once everything above is ready, bringing up a single-server instance is a matter of hours, not weeks. In a large organization, plan for the hostname, certificate, firewall change, sign-in registration and security review; those usually set the calendar.

With the operational ontology enabled, people can find processes by describing their situation and see where work starts or pauses in another process they can read. People can describe a process privately, review the steps and publish the statements they keep as an Artifact supporting a proposed process. Agents can ask people the questions defined by a process to determine which steps apply. An administrator can move a visible org chart, readable Markdown documents, proposed definitions and inactive workflows between instances without creating accounts or granting access.

## Option A: one server

### What runs on it

| Part | Job |
|---|---|
| Application | Web app, API, MCP server, chat, background jobs |
| Scheduler | Starts recurring jobs, such as data refreshes |
| Postgres | Users, permissions, settings, conversations, audit log. Bundled, or your own |
| TLS proxy (optional) | Ends HTTPS; leave it out when your load balancer does that |
| Sandbox runner (for chat and data apps) | Starts and stops sandbox containers; the only part with access to Docker |
| Sandbox containers | One per chat or agent session, created when needed and removed afterwards |

All of it runs as containers from versioned images. The host needs Docker Engine with the Compose plugin and nothing else.

### How big

| Use | Server | Notes |
|---|---|---|
| Absolute minimum, without chat | 2 vCPU, 2 GB RAM, 30 GB SSD | The floor for the application alone; add room for the bundled database. 4 vCPU and 8 GB is a comfortable first trial |
| Pilot with chat and agents | 8 vCPU, 32 GB RAM, 200 GB SSD | Planning estimate: by default, up to 10 sandboxes run at once with at most 1 CPU and 2 GB each |
| Many documents | 8 to 32 vCPU, 32 to 256 GB RAM | See the sizing table in [Deployment](deployment.md) |

Two things drive the size: how many people talk to agents **at the same moment** (each conversation in progress is one sandbox), and how much data is copied in. Live queries leave most of the computing to your warehouse; copied tables use the server's disk and memory.

### How it is installed

1. Prepare the server: a supported Linux (Ubuntu 24.04 is the reference), Docker, and a persistent disk for everything that must survive a rebuild.
2. Get the images and the host files. The host files come out of the image itself, so the server needs access to the image registry and not to any source code. For chat, also prepare the matching sandbox image; building it downloads public packages, so on a restricted network build it elsewhere and copy it into your registry.
3. Generate the keys and fill in one settings file: hostname, database password, first administrator.
4. Start it. The database schema is created automatically.
5. Add the certificate, sign in as the first administrator, and connect your sign-in provider.
6. Go through the verification list that comes with the runbook: health, certificate, permissions seen by an ordinary user, survival of a restart, and a real restore from backup.
7. Connect the first data source, turn on chat, invite the first group.

Keboola provides the detailed runbook with the exact commands together with the images.

## Option B: Kubernetes (in preview)

One Helm release is one Agnes instance. The chart has been installed on Google Kubernetes Engine and Azure Kubernetes Service, and Kubernetes support is tested automatically.

### What runs on it

| Workload | Replicas | Job |
|---|---|---|
| Web and API | 2 | Web app, API, MCP server, queries |
| Chat gateway | 2 | Conversations and agent sessions. If one replica goes away, the other takes over its conversations; an answer in progress can be interrupted |
| Worker | 1 | Data refreshes, scheduled jobs, starting sandboxes. Replaced automatically. A planned upgrade has no gap; if the pod is lost unexpectedly, chats cannot start for about a minute and a half and scheduled jobs wait a little longer |
| Static files | 2 | Serves the web app's versioned scripts, styles and fonts from its own small image. The web app still serves the pages themselves and anything this service does not hold |
| Outbound proxies | 2 in total | The allowlisted way out for sandboxes and for data apps |
| Sandboxes and data apps | As needed | One pod each, in a separate namespace |

Every instance uses **two namespaces**: one for Agnes, and a **work namespace** for everything people and agents write and run. The work namespace has its own resource quota and network policies, no cloud identity, and belongs on its own node pool. No pod needs access to the node's container runtime.

### What the cluster must have

| Requirement | Details |
|---|---|
| Kubernetes | 1.30 or newer |
| **Enforced network policies** | The cluster's network plugin must enforce Kubernetes NetworkPolicy. Isolation of sandboxes depends on it, so this is a hard requirement |
| Two node pools | One for Agnes, one (tainted) for sandboxes and data apps |
| Storage class | For temporary scratch volumes; the cluster's default is enough |
| A way in | Your existing ingress controller, or the Gateway API. It must pass WebSockets, not buffer responses, and keep idle connections open for an hour. Requests for the web app's versioned files go to the static files service. With the Gateway API the chart adds that rule, and the controller must support regular-expression path and method matches and rank them above the catch-all path. With any other ingress, add the equivalent rule yourself (the chart's documentation has it); without it the web app serves those files itself, which works but is slower |
| Postgres | Version 16 or newer with TLS and the `vector` and `pg_trgm` extensions. Two databases per instance. A managed service works |
| Object storage | Two separate buckets or containers: Google Cloud Storage or Azure Blob Storage, reached through workload identity without stored keys, with a separate identity and permissions for each of three parts of Agnes. An S3-compatible store is also supported, with three sets of access keys |
| DNS and certificates | The app, the published-documents host, and a wildcard for data apps |
| Registry access | A pull secret for Keboola's registry. One build is three images pinned together by digest: the application, the chat sandbox and the static files. The chart refuses a partial set |

The chart creates the work namespace and its policies. It creates **no** database, bucket, identity or secret: you make those with your own tools (Terraform, External Secrets, by hand) and name them in one values file. In the standard setup, the work namespace is the only cluster-wide object it creates.

### How big

| | Starting point |
|---|---|
| Node pool for Agnes | About 4 vCPU and 8 GB requested; allow for about 24 GB of memory at peak, with room for the extra pods during an update. About 130 GB of temporary disk |
| Node pool for sandboxes | The default quota is 8 vCPU and 16 GB for all sandboxes and data apps together; raise it with the number of simultaneous conversations |
| Postgres | 2 vCPU and 8 GB to evaluate; allow at least 200 connections per instance |

These are planning figures from the chart's defaults, not tested capacity limits.

### How it is installed

1. Prepare the cluster, Postgres (a script Keboola provides creates the databases and roles), object storage with its identities, and the secrets.
2. Write one values file: instance name, hostname, storage, model provider, first administrator.
3. Run `helm upgrade --install`. Before anything starts, a job checks that the databases belong to this instance and prepares the schema; after the start, another checks that the instance answers.
4. Point your ingress at it and sign in.

Upgrades are the same command with the next chart package; one package carries one exact, tested set of images. It also fits GitOps tools such as Argo CD.

### What is different on Kubernetes today

- It is **in preview**. Agree on the scope of a pilot with Keboola, and keep production data on the single-server or managed model for now.
- Agent computers and some screenshot previews are not part of the standard preview. Agent computers would also need a node pool and persistent disks of their own.
- Tooling to move an instance from a server to Kubernetes exists and is also in preview. Starting on one server does not close the door.
- Going back to an older version after an upgrade is not supported once the database has been migrated; a problem is fixed by the next version, so do not use `helm rollback` or `--atomic`. Take a backup before every upgrade.
- For an instance reachable from the internet, set a request rate limit at your ingress as well as in Agnes.
- Metrics are served on a port of their own that is closed by default. To collect them, allow your collector in the chart's network settings; until then, monitor with the health endpoints and pod logs.
- Several of your own instances can share one cluster, node pool and Postgres server. The server separates their data but not their availability: a neighbour can exhaust its disk or connections. An instance that must be isolated from another gets its own Postgres server.
- Do not force-delete a sandbox pod to free a node: a chat whose pod is unreachable is held until the node returns, and a force delete removes the only copy of its files.
- Static files are served only for the build that is running. After an upgrade, a browser tab still open on the previous version can get a "not found" for a script it had not loaded yet, and needs a reload; during the rollout, a request can briefly reach a pod of the other build. If no static files pod is ready, requests for those files fail until one is. Range requests and zstd compression are not supported there; gzip is.
- On Azure Kubernetes Service, sign-in, administration, data, artifacts, e-mail and hosted data apps have been verified. Chat with a model other than Google Vertex AI is still being tested there, so confirm your model provider with Keboola before planning on it.
- On Azure, the reference setup keeps PostgreSQL private in the virtual network and allows only Entra identities to reach storage, the key vault and the cluster. If your policy requires private endpoints or a private cluster API server, raise it with Keboola before planning.
- Amazon EKS, OpenShift and on-premise distributions that meet the requirements above have not been verified yet. Ask Keboola before planning on one.

## Language models and where your data goes

Agnes runs in your environment, but the language model usually does not. **What goes to the model is what it needs for the task: the conversation, the query results and passages an agent reads to answer, and, where you turn on document processing, the content of those documents including scanned pages and images.** Agnes does not hand your whole warehouse to the model, but anything an agent reads while answering is part of the conversation. Decide per feature which provider may see what.

| Option | What it means |
|---|---|
| Anthropic API | Conversations go to Anthropic under your own key and contract |
| Google Vertex AI | Conversations go to your Google Cloud project; on Google Cloud no key is stored |
| Your own model gateway | Conversations go to a gateway you run, which decides where they go next. For chat it must offer the Anthropic-style interface with Claude models, or Agnes can use other models through an OpenAI-compatible interface |

- The model key stays on the server. Agent sandboxes never hold it.
- With your own gateway, chat needs no direct connection to a model provider. A few other functions, such as the automatic review of uploaded skills and extracting facts from documents, can only use Anthropic or Vertex AI and can be left off.
- Search over documents uses a model built into Agnes; it needs no external service and no GPU.
- Spending is limited on the server, with a daily budget per person and a monthly cap per agent.

**There is no telemetry to Keboola by default, no phone-home and no licence check.** Exports of usage and operating data are off unless you turn them on.

## Network

**Inbound.** Your users and their tools reach Agnes over HTTPS. Keep the application's own port closed to everyone but your proxy, and let the proxy pass on the real client address. Port 80 from the internet is needed only for automatic public certificates. The instance can be reachable from your internal network or VPN only. A public address is needed only for services that must call in, such as Microsoft Teams or webhooks from cloud systems, or to share documents with people outside.

**Outbound.** The main destinations; the runbook has the complete list by feature:

| Destination | When | Can you avoid it? |
|---|---|---|
| Image registry | Installation and upgrades | Copy the images into your own registry |
| Language model | Chat, agents, analysis | Point it at your own gateway, with the exceptions above |
| Sign-in provider | Sign-in | Use local passwords |
| Your data sources | Refreshes and live queries | They are yours; nothing is contacted until you connect it |
| Extension repository of the analytical engine | Some live warehouse connections, at startup | Use copied tables instead of live ones |
| E-mail, Slack, Teams, Google Chat, Telegram | Only when you set them up | Leave them off |
| Avatar images (Gravatar), from people's browsers | On by default: shows a picture for people without one, using a hash of their e-mail address | Yes, with one setting |
| Python package index, from people's laptops | Installing the Agnes command-line tool | Use your internal mirror; people who use only the web app need nothing |

**Sandboxes are separate.** On one server an agent's sandbox has no way out by default; an administrator can allow specific hosts. On Kubernetes the default is an allowlist proxy. Hosted data apps leave only through a proxy that refuses internal addresses and that you can narrow to specific hosts.

**Fully disconnected networks.** There is no packaged air-gapped edition. An installation with mirrored images, an internal model gateway and an internal package mirror comes close; plan the remaining details with Keboola.

## Security and access in short

- One instance serves one organization; nothing is shared with other customers.
- Nobody sees a table until an administrator grants it, and the same permission applies in the web app, chat, API and command line, and to agents.
- Stored credentials are encrypted with a key only you hold.
- Code written by agents runs in isolated sandboxes without credentials.
- Changes and sensitive reads are recorded in an audit log.

Details for a security review: [Security](../capabilities/governance-security.md), [Access control](../capabilities/governance-access-control.md), [Audit and compliance](../capabilities/governance-audit-and-compliance.md).

## Keeping it running

| Task | One server | Kubernetes (in preview) | How often |
|---|---|---|---|
| **Upgrades** | Pull the new images, run the schema update, restart. Short interruption | Install the next chart package; rolling update | Agnes is released continuously. Security fixes ship only in new releases, so plan to upgrade regularly |
| **Backups** | Database dump, the data disk and the keys | Backup of both databases, both buckets and the keys. After a database restore, run the built-in reconcile check (it reports where the database and the buckets differ and repairs what it can) and restart the three workloads; keep deleted files at least as long as your oldest backup | Daily, with a regular restore test |
| **Monitoring** | Point your monitoring at the health endpoints; structured logs and metrics go to your tools | Health endpoints and standard pod logs; metrics on a port of their own, once you allow your collector to reach it | Continuous |
| **Certificates** | Automated rotation can be set up | Your ingress handles it | Automatic |
| **Disk** | The admin dashboard warns before it fills up | Object storage grows on its own; watch Postgres | Now and then |
| **Everyday settings** | Administrators change features, models and permissions in the web app, mostly without a restart | The same | As needed |

**Availability.** A single server is a single point of failure: if it goes down, people wait until it is back or restored, so your recovery time is your restore time. Higher availability is the main reason to look at Kubernetes.

**Who does what**

| | You run it | Keboola runs it (managed) |
|---|---|---|
| Server or cluster, network, certificates | You | Keboola |
| Upgrades, backups, monitoring | You | Keboola |
| Product releases and security fixes | Keboola | Keboola |
| Connecting data, permissions, content | You | You |

## A sensible way to start

1. **Preparation.** Go through the checklist above and answer the questions below.
2. **Install** on one server inside your network with local passwords, no data and your own model key.
3. **Connect** sign-in, one data source and a few tables that are not sensitive.
4. **Pilot** with 10 to 30 people on real questions. Watch model spend and how many conversations run at once.
5. **Security review** on the running instance: permissions, audit log, outbound connections.
6. **Decide** on size, on one server versus Kubernetes versus managed, and on the rollout.

## Questions to answer before the first call

1. Where may it run: your own data centre, AWS, Azure, Google Cloud? Is Kubernetes required, or is a server acceptable?
2. Which language models are you allowed to use, and does the traffic have to go through your own gateway?
3. Which sign-in provider do you use? Which groups should get access first?
4. Which data sources come first, and may copies of that data be stored on the Agnes server?
5. Does anything have to work without internet access?
6. How many people in the pilot, and how many in a year?
7. How long may it be down, and how much data may be lost?
8. Who will own upgrades and backups?

Send the answers to Keboola, together with anything on this page that does not fit your environment.
