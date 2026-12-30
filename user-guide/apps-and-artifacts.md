# Apps and artifacts

What an app does that an artifact does not, and the other way round — who may build each, how each is shared, how each reads data, and what admins can do.

## Two different things

An [artifact](artifacts.md) is a document: a report, dashboard or
write-up with versions, comments and a link. A [data app](data-apps.md)
is a running web application that Agnes hosts next to your data, or a
listing of one that runs elsewhere. They are separate: an app is never an
artifact, has its own page under Apps, and its own permissions.

Reach for an artifact first. Choose an app when people need something
that runs: their own backend, a form that stores answers, a tool they click
through.

## Side by side

| | Artifact | App |
|---|---|---|
| **Who may create one** | Anyone, unless your admin narrowed the **Create artifacts** ability. | Only people in a group an admin gave **Build apps**, and admins. A person owns up to 3 apps by default. |
| **Who may open it** | Private, listed people and groups, everyone signed in to Agnes, or a public link. | Private, groups, or everyone signed in to Agnes. |
| **Public link and password** | Yes, when your admin allows public links. | No. Opening an app always needs a signed-in person. |
| **Live data** | A setting of the document: none, the same for everyone under a service account, or per reader. Per reader needs an author an admin approved. | A data identity chosen on the app: its owner, each person who opens it, or a service account an admin binds. |
| **Comments, decisions, export** | Yes. | No. An app keeps its code in git and its history in deployments. |
| **Where admins see all of them** | Artifacts and ownership handover. | Apps: every app with owner, state, usage and data identity, with transfer, clean-up of unused apps and service apps. |

## Finding, organising and handing over

| | Artifact | App |
|---|---|---|
| **Your own labels** | Yes. | Yes, the same way. |
| **Trash and restore** | Yes. | Yes, for apps Agnes hosts. A linked app is deleted, not trashed. |
| **Handing it to someone** | The owner offers it and the other person accepts. | The same, for apps Agnes hosts; a linked app cannot be offered. |
| **Listing in a [Space](artifacts.md#spaces)** | Yes. | Yes. The app keeps its own sharing; people who can open the Space see its title. |

## Where an admin changes each thing

- **Apps on or off for the instance:** in the instance's configuration. It is
  read-only in Instance settings.
- **Who may build apps:** Access,
  the **Build apps** capability.
- **Who may publish per-reader artifact live data:** the system group
  **Artifact live-data authors**, managed in Access. It does not
  give anyone the right to build apps.
- **Public links for artifacts:** the artifact sharing settings. There is no
  equivalent for apps.

The top of Admin › Apps shows how many groups may build apps and
how many people are in Artifact live-data authors, each as a link to the place
that changes it.
