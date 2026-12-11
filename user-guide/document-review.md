# Review the documents of a Collection

See which documents of a Collection may be wrong to answer from, and record what to do with each.

After documents are uploaded or synced into a Collection, some of them may be wrong to answer from. The review lists them so a person can decide.

## Open it

Open the Collection in Library and choose **Review documents** in the ⋯ menu, or follow a count under **Document review** beside the documents. A document page says when the document has an identical copy, shares its name with a different document or is marked as a draft or old, and links to the review. Once a decision is made, it says so and links to the review and to the replacement. The document list marks superseded, excluded and fix-at-source documents. In the Ontology builder, the Sample step links to the review of each Collection in your sample, and its suggestion skips superseded and excluded documents and takes identical copies once. A note on a flagged document names the other copy and links to it.

## What it lists

Each table is a tab, with the number of documents in it.

| Tab | What is in it |
|---|---|
| Identical copies | Two or more documents with the same content |
| Same name, differs | Documents that share a name but differ |
| Draft or old in the name | Names with words such as draft, old, copy, final or v2 |
| No date | No date in the name or path, and the source gave none |
| Unreadable | Documents that could not be read |
| Decided | Documents someone already decided about |

## Decide

Select a row. A panel opens with the document, its other copies and the decisions; **Open document** shows the whole document page. You need edit access to the Collection.

| Decision | Search | Knowledge graph |
|---|---|---|
| Keep | used | used |
| Superseded by another document | not used | not used |
| Exclude from the graph | used | not used |
| Fix at the source | used | used |

Nothing changes until you decide. A decision stops applying when the document's content changes. Superseded documents stay in the document list and can still be opened and downloaded; the list and the document itself say which document replaced them, so an agent that opens one answers from the replacement. Counts and exhaustive queries over a Collection still include them.

## Command line

```bash
agnes collections review <collection_id> --group same_name
agnes collections decide <collection_id> <file_id> superseded --superseded-by <file_id>
```
