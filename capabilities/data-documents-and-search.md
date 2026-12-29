# Documents, Collections and search

## Summary

**Collections** are governed document corpora inside Agnes: policies, contracts, handbooks, specifications, decks, wiki pages and other files that agents search and cite. Files arrive by upload or from connected document systems (SharePoint, Google Drive, Confluence Cloud, GitHub repositories). Agnes converts each document to text, splits it into passages and indexes them for search by words and by meaning; agents answer from the passages a person may read and cite the documents they used. Collections complement data packages: a package carries the numbers from a system of record, a Collection carries the documents that explain them.

## Who uses it

| Role | What they do |
|---|---|
| Any signed-in person | Uploads files into private Collections, shares them, searches, asks the agent questions answered from documents with citations. |
| Collection editor | Uploads, replaces, moves, deletes and re-ingests files in a shared Collection. |
| Administrator | Connects document sources, chooses folders, schedules and the read model, monitors indexing, grants Collections to groups. |
| AI agent | Searches the Collections its caller can read, reads the passages around a match, counts mentions, cites sources. |

## What you can do

**Bring documents in**

- Upload files in the Library or attach them to a chat. Supported documents include PDF, Word, PowerPoint, Visio, EPUB, HTML, RTF, Markdown, plain text and e-mail; images are transcribed by an AI model (on by default, an admin can turn it off); ZIP archives are unpacked into individual documents within size and count limits.
- Uploads are limited per file, per request and per Collection; an administrator can change the Collection limit without a restart, and a refused upload says which limit it hit so a client can send the files in smaller batches.
- Data files uploaded to a Collection (CSV, TSV, Excel, JSON, JSONL, Parquet) become SQL tables that follow the file's Collection access.
- Scanned PDFs are read with OCR by default when the instance has a model credential; a file that cannot be read shows **Needs review** with the reason.
- Connect document systems (see [data-connectors.md](data-connectors.md)). An administrator can connect SharePoint sites, libraries or folders, a Google Drive folder, a Confluence Cloud space, or Markdown documents from a selected branch of a public or private GitHub repository. Connected documents stay current on the sync schedule and keep an **Open in source** link to the original.
- Organise files in folders, move them between Collections, and see each document's status: Pending, Processing, Indexed, Needs review or Rejected.

**Search and answer**

- Ask the agent a question; it searches the Collections the person can read and cites the documents and passages it used. The citation panel links to the file and, for connected sources, to the original.
- Search by words and by meaning across Collections from the Library, the CLI or MCP; the meaning-based search runs on the Agnes server and sends no document text to an AI provider.
- Read the passages around a match to check conditions or exceptions before relying on an answer.
- Ask how many documents mention a word or phrase: the agent answers with the number of readable documents that contain it, names up to a set number of them with a passage each, and says when the count is incomplete (for example, files without searchable text or still processing).
- Count files by title, by date embedded in file names, or by identical content, with an explicit "incomplete" flag when coverage cannot be verified.
- Search one box across documents, memory, metrics, glossary terms and tables together.
- A person who can read a SharePoint-fed Collection can reindex one folder on demand and sees "Files up to date as of" for that folder; a notice reports how many files were indexed or removed.

**Knowledge graph (optional, admin-enabled)**

- Documents from connected sources can be read by an AI model into a knowledge graph of the entities they mention (clients, engagements, people and similar, depending on the instance) and the relationships between them.
- Each file page then shows what the graph learned from that file, with the exact quoted sentence behind every fact, and flags values that differ in another document the person can open.
- It is off by default because it costs model tokens for every document.

**Anonymised sources**

- An admin can mark individual SharePoint scopes for anonymisation: names, companies, e-mail addresses, URLs, phone numbers, IBANs and national identifiers in document text and in file and folder names are replaced with consistent pseudonyms before anything is stored. See [governance-audit-and-compliance.md](governance-audit-and-compliance.md).

**In preview**: per-reader permission-checked pilots for Google Drive, Confluence Cloud, HCL Domino and SharePoint (each reader sees only the documents a verified inventory says they can open), cited lists and totals over complete pilot tables, and a guided Confluence import.

## Governance and security

- **Private by default.** A Collection a person creates is private to them until shared. Sharing is per group or with Everyone, at **Reader** or **Editor** level; Everyone can only be a Reader. Only the owner and admins rename, delete or re-share a Collection.
- **Single documents** can be shared with additional groups without opening the rest of the Collection.
- **Two read models for SharePoint**, chosen per instance:
  - *Collection* (default): everyone who can read the Collection reads every document in it; the admin decides by sharing.
  - *Document*: each document is shown only to people who can open it in SharePoint and can also read its Collection; new and changed files wait for a permission check before anyone finds them. Folder status and counts reveal nothing about folders a person cannot open.
- **Source permissions are not copied for service-account sources.** For Google Drive and Confluence Cloud service-account connections, Collection access decides who reads; the source's own sharing is not mirrored.
- **Agents read at most what their caller can read.** An admin's agent does not get the admin's access to everything; a shared agent is limited to the person using it.
- **Deletion is real.** Deleting a file or Collection removes it from search at once, then deletes its text and the graph facts taken from it permanently.
- **Local search copies follow access.** When a person works through a local AI agent, its search copy of readable Collections is removed at the next sync after access ends.
- **Copies carry their own access.** A file the agent saves, or a document published as an artifact, is a new copy whose sharing is decided by whoever made it.
- **Untrusted content.** Document text is treated as untrusted input: rendered markdown is sanitised, links back to sources pass a URL safety check, and archive extraction is containment-checked.

## Available on

| Surface | Capabilities |
|---|---|
| Web app | Library Files tab, Collection and file pages, Share dialog, folder reindex, knowledge graph section, admin Data sources |
| Web chat, Slack, Microsoft Teams | Questions answered from documents with citations, file attachments |
| CLI | Collections search, read a file or passage, document counts, mention counts, folder reindex, download |
| MCP | Collections list, search, file read, document counts, reingest, folder reindex |
| REST API | Collection, file and search endpoints |

## Deployment notes

- Indexing runs inside the instance; the meaning-based search model runs on the Agnes server.
- Image transcription, scan OCR and knowledge-graph extraction use the instance's configured model provider and are billed per document; admins can turn each off.
- An optional isolated OCR runner can process scanned PDFs locally, including on a GPU host for large batches.
- Server sizing for large document estates is documented in [../architecture/deployment.md](../architecture/deployment.md).
- Connected document sources and per-reader access require the Postgres application-state backend.
