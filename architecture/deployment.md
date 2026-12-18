# Deployment

This page summarizes the options. For what your organization needs to run Agnes itself, with a checklist, sizes, network and operations, read [Running Agnes yourself](running-agnes.md).

## Deployment models

Agnes is self-hosted: each organization gets its own instance, and every instance runs the same container image and the same code.

| Model | Who operates it | What it looks like |
|---|---|---|
| **Managed** | A hosting provider runs the instance for the organization | A dedicated cloud environment per customer, provisioned from versioned infrastructure as code; persistent data with daily snapshots; secrets in a cloud secret manager; uptime checks and alerting; automatic upgrades |
| **Self-hosted on own infrastructure** | The organization | Docker Compose on any Linux host (own VM, own hypervisor, or any cloud), with a documented on-premise runbook covering host preparation, secrets, bring-up, TLS from the organization's own CA, a verification checklist and the list of outbound connections |
| **Self-hosted on Kubernetes** (in preview) | The organization | A Helm chart on the organization's own cluster, with its own Postgres and object storage; see [Running Agnes yourself](running-agnes.md) |

**On-prem parity.** The managed and self-hosted paths run identical application code. An on-premise instance needs no account with any cloud provider; cloud services (object storage, a cloud secret manager, managed Postgres, cloud model endpoints) are optional integrations with a self-hosted alternative or a way to run without them.

**Tenancy.** One instance serves one organization. There is no tenant boundary inside the application; separate organizations run separate instances.

## What runs

- **Default shape**: the Agnes application, a scheduler and a bundled Postgres database, behind an optional bundled TLS reverse proxy. Simple to operate: no further infrastructure services are needed.
- **Chat and agents**: per-session sandbox containers on the host's own container runtime.
- **Optional components**: hosted data apps, additional capacity for heavy connector workloads, separate scaling of the API, live-session and background roles for larger installations, isolated OCR, a Telegram bot, a host telemetry collector, and object storage for artifacts and data distribution.
- See [overview.md](overview.md) for the container-level view.

## Supported databases

| Purpose | Options |
|---|---|
| Application state | **Postgres**, either bundled with the instance (default for new installations) or a managed Postgres service the operator provides. Older instances on the earlier embedded backend keep running; many newer features require Postgres. |
| Analytics | A built-in analytical engine over the synced data, with an optional lakehouse mode for concurrent reads of consistent snapshots. |

Admins move an instance between application-state backends from the **Database backend** admin page (or the CLI); the move is verified, can be cancelled while data is still being copied, and moves onto bundled or managed Postgres keep a recovery point. Switching the analytics mode never re-syncs sources and can be rolled back.

## Identity providers

- Google Workspace (with group sync at sign-in)
- Microsoft Entra ID, either configured by the operator or as runtime company sign-on (with optional group sync)
- Okta and any OpenID Connect provider through runtime company sign-on, configured and tested from the admin pages without a restart
- Keboola
- Local passwords and e-mail magic links (no external dependency; useful as a rescue path)
- Optional identity-aware proxy assertions for cloud agents reaching MCP

LDAP and SAML are not offered. See [../capabilities/governance-access-control.md](../capabilities/governance-access-control.md).

## Model providers

The organization chooses its model provider: the Anthropic API, Google Vertex AI (keyless on Google Cloud), or OpenAI-compatible endpoints. Model credentials live on the server only; sandboxes never hold them. Per-agent model pinning and monthly budgets are enforced on the server before any spend.

## Configuration

- Day-to-day settings and feature switches are changed live by admins in **Instance settings** and read on every request; no restart for most changes.
- Secrets (connector credentials, sign-in client secrets, chat-platform tokens) are entered in the admin UI and stored encrypted with an operator-held vault key.
- The operator supplies only deployment-level values: the signing secret, vault key, database password, hostname and the first admin's e-mail.
- Each feature switch shows its effective value, where it came from, and whether and why it can or cannot be changed live. New features that need staged enablement start off and are turned on per instance; verified features ship on.

## Upgrades and release channels

- Agnes is released continuously and versioned by calendar.
- Every **stable** build is tested automatically as the released image; a build that fails that test is withdrawn automatically and the stable channel returns to the previous good build.
- An instance can follow a channel with automatic upgrades, pin a specific build, or upgrade manually.
- Database schema changes are applied automatically as part of an upgrade, before the new version serves requests.
- Security fixes ship in new builds. Self-hosted operators should keep their installations current because older versions receive no backports.
- Images can be mirrored into the operator's own registry and pinned so that nobody upstream can move them.

## Operations

- **Backups** (managed deployments): daily database backups with restore checks, including scheduled full restore tests, and a configurable number of retained backups. Self-hosted operators set up their own.
- **TLS**: an internal CA, public ACME, or self-signed via the bundled proxy, with automated certificate rotation without downtime; or the operator's own terminator.
- **Monitoring**: health and readiness endpoints, a metrics endpoint, structured logs, an optional OpenTelemetry host collector that masks logs before they leave the host, and an admin dashboard card for disk, memory, CPU and synced-data size.
- **Disk space**: the admin dashboard warns "Data disk almost full" before the disk fills.
- **Usage and operations exports** are optional and off unless the operator or an admin enables them.

## Sizing guidance

**Minimum for a small Docker Compose instance**: 2 vCPU, 2 GB RAM, 30 GB SSD (more is needed once chat sandboxes and data are added).

**Managed VMs** adapt their resource settings to the VM size automatically, so resizing the VM needs no configuration change.

**Document-heavy instances** (Collections and the knowledge graph). These are **estimates** extrapolated from one measured instance, not validated capacity limits. They assume every document is searchable and has facts in the knowledge graph, and they leave disk room for local backups and restore checks; longer backup retention, a different document mix or full search embeddings change the numbers. Size a real deployment with the vendor.

| Documents | vCPU / memory | Data disk |
|---|---|---|
| 10,000 | 8 / 32 GB | 50 GB |
| 100,000 | 8 / 64 GB | 250 GB |
| 500,000 | 16 / 128 GB | 1 TB |
| 1,000,000 | 32 / 256 GB | 2 TB |

Synced table copies are stored on the data disk with no per-table quota; the limit is the free disk space, shown on the admin dashboard.
