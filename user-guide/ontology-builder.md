# Build the ontology

The six steps of the guided ontology builder, what each one costs, and what publishing changes.

Audience: administrators.

The ontology is the list of things and connections Agnes looks for in your
documents. You build it on the Ontology builder page from your
own documents. Your work is saved to a draft as you go, and nothing is live until
you publish.

## The six steps

| Step | What you do | What it costs |
| --- | --- | --- |
| 1. Goal | Write the questions the ontology has to answer, or pick examples. | Nothing |
| 2. Sample | Pick a collection, take the suggested documents and adjust them. | Nothing |
| 3. Proposal | Let the model draft types from the sample. | One model call over up to 12 documents, from the daily extraction cap |
| 4. Review | Accept, rename, merge or drop each type. | Nothing |
| 5. Test | Try the types on one document and tick the questions the result answers. | One model call per test |
| 6. Publish | Name the ontology and publish it. | Publishing itself calls no model |

Use **Continue** and **Back** to move between steps in any order.

## Drafted without asking

An instance with an instance setting on checks once an hour for
newly imported documents and calls the model at most once a day.

- With no draft that has types it fills a draft of its own, never one you
  started. Review, test and publish it as usual; nothing is published for you.
- It reads a sample of up to 12 of the documents that are new since its last
  check, not every one of them.
- With a draft that has types it only **suggests** missing ones. They wait in
  **Suggested** on the Review step. **Add** puts a type into
  the draft as done, where you can still rename or edit it. **Dismiss** takes it off the list, and its
  name is not suggested again; **Undo** in the message that follows puts it back. A suggested
  relationship is listed only while both entity types it connects are in the draft or are
  suggested too, so dismissing or dropping an entity type hides its relationships until you
  bring the entity back. Your own edits are never overwritten.
- It reads only collections shared with everyone in the workspace, because
  every admin sees the types it writes. Private and group-only collections,
  managed document sources and, where SharePoint permissions are enforced per
  document, SharePoint files are left out. Types already written stay if a
  collection is unshared later.
- It spends from the same daily cap as claim extraction
  (an instance setting, $50 when unset). With the cap
  reached or set to 0, it does not run.

## The words

The **?** button beside the page title explains each word in one sentence:
entity type, relationship type, attribute, controlled vocabulary, convention,
and why a new type costs more than a new attribute.

## Reviewing types

Counters switch between **Suggested**, **To review** and **Done**. Types waiting for you are cards, three at a time;
**Show next** brings more. A handled type moves to the compact **Done** list below. Each type has its description, an example quote from your documents,
**what we store about it** (its attributes) and its **allowed values**.

- **Accept** marks a type as reviewed. Publishing includes every type in the
  draft, reviewed or not, and tells you how many are still to review.
- **Rename or edit** changes the name, the description and what is stored.
  Renaming an entity type keeps the relationships that use it.
- **Merge** folds one type into another. For entity types, the old name becomes
  another name of the remaining type and its relationships move there.
- **Drop** removes a type, and for an entity type the relationships that used it.
  **Undo** in the message that confirms the drop brings back their definitions and saved examples, including quotes only another editor can read. A relationship whose endpoint was removed in the meantime stays dropped.

An example quote appears only when it was found word for word in a sampled
document, and only to people who can read that document. The document name
under the quote opens that file in the Library. The link opens the whole file,
not the passage.

## Testing and price

A test shows what would be extracted from one document and what had no home in
the ontology. Each fact shows the entity's name and the attribute values read for
it, and each relationship the names of both ends, so you can check that prices,
dates and other attributes come out before anything is published. The price
estimate counts the documents in the sampled collections and uses the average
cost per document on your instance over the last 30 days.
With no such history it says there is no estimate.

## What each type would add

Before accepting or dropping a type, an admin can ask what it is worth. In step
3 choose **Estimate type sizes**; the CLI and agents can start the same job. A
background job reads up to 300 documents of the draft's sampled collections with
the draft's types and pending suggestions, one model call each, and the page
shows its price and progress. When it finishes, every type in step 3 and in the
review queue shows the share of sampled documents that mention it and the
estimated number of entities or relationships across all documents in scope,
biggest first.
That number is what you gain by keeping the type and lose by dropping it.

These are estimates from a sample. At 300 documents a share near 3% is right to
about 2 points, only the first 60,000 characters of a document are read, and
types under 3% are not listed: suggested ones are left out of the review queue
and named under its tabs (add one by hand if you want it), and types already in
the draft carry an "Under 3%" mark. The run
costs far more than a proposal and counts toward the daily extraction spend cap.

## What publishing changes

- **New and changed documents** use the published ontology the next time they are
  read, when claim extraction is on.
- **Documents already read**: a document the model found nothing in is read again
  by the next normal extraction pass after the ontology changes, while claim
  extraction is on. Every other one stays as it is. On a SharePoint source it
  changes when an admin starts a re-read; the page shows how many were read there
  and the estimated cost. Uploaded Collections cannot be re-read yet: any other
  document there gets the new ontology only after its content changes and an
  extraction runs, and uploads are not counted.
- **Search** picks up the new names at once, without a re-read, through the
  [ontology search map](ontology-search-map.md).

## From an agent or the CLI

An admin's agent can run the same steps without the page. Each one calls the
same server action as the builder, with the same costs, and only an admin can
use them.

| Step | CLI | Agent tool |
| --- | --- | --- |
| List or read drafts | `agnes admin ontology drafts`, `agnes admin ontology show <id>` | `admin_ontology_drafts`, `admin_ontology_draft_get` |
| 1. Goal | `agnes admin ontology create --name <name> --question <text>` | `admin_ontology_draft_create` |
| 2. Sample | `agnes admin ontology update <id> --sample-collection <collection id>` | `admin_ontology_draft_update` |
| 3. Proposal | `agnes admin ontology propose <id> --use-draft-sample` | `admin_ontology_propose` |
| 4. Review | `agnes admin ontology suggestion accept\|dismiss\|restore <id> <suggestion id>`, `agnes admin ontology update <id> --body <file>` | `admin_ontology_suggestion_decide`, `admin_ontology_draft_update` |
| 5. Test | `agnes admin ontology dry-run <id> --collection <collection id> --file <file id>` | `admin_ontology_dry_run` |
| Estimate per type | `agnes admin ontology estimate <id>`, then `agnes admin ontology show <id>` | `admin_ontology_estimate`, `admin_ontology_draft_get` |
| 6. Publish | `agnes admin ontology save <id>` | `admin_ontology_save` |
| List saved versions | `agnes admin ontology versions <model>` | `admin_ontology_versions` |
| Read one saved version | `agnes admin ontology version <model> <number>` (`--document` prints only the document) | `admin_ontology_version` |
| Restore a saved version | `agnes admin ontology restore <model> <number>` | `admin_ontology_restore` |
| Import a file | `agnes admin ontology import <id> <file>` | `admin_ontology_import` |
| Delete a draft | `agnes admin ontology delete <id>` | `admin_ontology_draft_delete` |

An agent publishes only when you say so, and in a chat it asks you first, by
default, before it publishes a draft, restores a saved version or deletes a draft. Publishing changes what extraction
reads on its next pass; reading documents again is a separate step with its own
price, as [What publishing changes](#what-publishing-changes) says.

Each publish that changes the ontology also keeps a numbered version of it, the
latest 50 per ontology; publishing the same ontology again adds none. Reading the
versions is available to an admin only, through the two rows above or
the REST API, where `<model>` is the
ontology's semantic model id or slug.

Restoring saves one of those versions as the live ontology again, as a new version, through
`agnes admin ontology restore <model> <number>`, which asks first unless you pass `--yes`, or
the REST API. It is the same step as publishing,
so it changes what extraction reads on its next pass and leaves the documents already read as they are;
the answer says how many they are and what a re-read would cost. A version whose name differs from the
ontology's current name is refused.

## Advanced

The collapsed **Advanced** section at the bottom imports a finished ontology file
(YAML), lists what the import could not place, and shows the draft's types as
JSON. Publishing turns them into a semantic model and writes a relationship
type's optional evidence rule into its description. Importing over a draft that
has types asks first.
