# How your sessions are classified

What a session's rating checks, what each category means, and how to see or report a rating.

If your administrator turns on sensitivity checks, Agnes rates each of
your Claude Code and Codex sessions, and each of your conversations in
Agnes (web chat, Slack or Teams messages, API conversations and agent
runs). The rating decides who else may read the conversation. This page says
what is checked and what you can do about a rating. Who reads what is on
[Privacy and your data](privacy-and-your-data.md).

## The categories

Each rating answers Yes or No, with a score, for each category:

- `mnpi`: confidential company information.
- `personal`: content unrelated to work.
- `pii_high`: high-risk personal data.
- `secrets`: a key or token, such as an API key or a password token.

Your instance may add categories of its own.

## What happens after a rating

Your administrator sets an action for each category:

- `record` stores the answer and changes nothing else.
- `restrict` makes the conversation readable only by a super admin, and by you
  unless your administrator chooses otherwise.
- `team` restricts it exactly like `restrict`, and also lets the Brain learn
  from it: each fact is shared only with the groups that may know it, never the
  conversation. It needs Brain Autopilot on and at least one domain with
  sensitive groups; without them it is the same as `restrict`.
- `erase` restricts it and erases its content from the server after a hold
  period, 7 days by default.
- `off` does not use the category.

A Yes on a category with no action restricts. Shipped actions: `personal` and
`pii_high` erase, `mnpi` is `team`, `secrets` records. A conversation you restrict
yourself, or one with memory turned off, is never learned from.

## Secrets

Before a conversation is sent for rating, Agnes looks for known kinds of
keys and tokens and records whether it found one as `secrets`. Every key it
finds (API keys, JSON web tokens, GitHub tokens, Slack tokens, AWS access keys
and private key blocks) is replaced with a placeholder before rating, so the
rating service never receives it.

- **`record` is the shipped action for `secrets`.** It only stores the Yes or
  No. The conversation stays as readable as before.
- **`restrict` limits who can read it.** After a Yes, only a super admin (and
  you, unless your administrator chose otherwise) can read the conversation.
  Some administrators choose `restrict` for secrets.
- **Neither action removes the key.** The key stays in your conversation as you
  wrote it, and a stored copy of the conversation still holds it. The
  placeholder only protects the copy sent to the rating service.
- **Not every key is found.** The check knows a fixed list of key shapes. A
  password, or a key of another shape, is not detected.

If you pasted a key into a conversation, rotate the key: replace it with a new
one and revoke the old one. Nothing is erased for you.

## Where you see a rating

The Ratings view of your activity lists each of
your rated sessions and chats with each category's score and its Yes or No,
and a Download link for a session whose file the server holds.
`agnes sessions ratings` lists the same in the terminal, and
`agnes sessions ratings --history` lists the earlier ratings of your own
sessions, newest first. You never see another person's ratings, nor the
ratings a session had before it became yours.

The Sessions view of your activity keeps every
session. Its Rating column says **Nothing flagged** or names the categories
that answered Yes (**Flagged: High-risk personal data**), with the scores when
you point at it, or says where a session without a rating stands:

- **In the queue**: the session is new and waits for its rating.
- **Rating failed**: the rating service did not answer. It is tried again; you
  do nothing.
- **Not rated**: the session is older than the day your administrator turned
  ratings on, or it is one that is never rated, such as a private session, or
  the rating job found nothing in it to rate. It is not rated later unless its
  content changes.

The **Who can read it** column says in a sentence who reads the session now:
only you while it has no rating (and a super admin once its rating has failed
several times in a row), you and people with transcript access once it is
rated as fine (they read the part that was rated), only you and a super admin
when it is restricted or to be erased.

You can download each of your own sessions at any time with **Download** on
its row, also while it is in the queue. A note above the table counts the
sessions of the page that are in the queue. A session that came over telemetry can be
downloaded only when your administrator turned telemetry download on; a row
without a file says **No file on the server**.

## Report a wrong rating

Press **Report a wrong rating** on the session's row in the Sessions view or
the Ratings view; Download sits beside it, and in the dialog, so you can read
the session first. The dialog names the session, its decision and what was
flagged. Or run
`agnes sessions report <id> -m "what is wrong"` (`chat/<id>` for a chat). The
report is an issue, listed in your issues, that administrators
with transcript access read. It carries the decision, not the scores.

## For super admins

A super admin changes a decision with **Change decision** on the Sensitivity
view of the Session analysis page, whose Ratings list searches by session id.
The list above it holds only restricted sessions and sessions to be erased.
The **Not rated** tile counts analysed sessions with no rating, of all
time: most were analysed before rating started and are not rated later.
`agnes sessions ratings --all` lists every session's current rating, and
`agnes sessions ratings --history --all` lists the earlier ratings, newest
first (`--csv` for a spreadsheet), each with the owner when rated; that is
empty for ratings archived before this version. Each read is audited. The
history is kept forever unless an admin sets
an instance setting; then earlier ratings older than that
are deleted, except each session's newest one.

When the rater rated nothing in the last hour and at least one rating failed,
the admin overview lists **Session sensitivity is not rating** under Needs
fixing, and the Sensitivity view shows the same as a red note. Both name the
most common reason, for example `provider answered 503`. Until a
conversation is rated, the Brain does not analyse it and other people cannot
read it, so this usually means the provider needs attention.

## Tips

- You can restrict one of your own sessions at once with **Restrict** in the
  Sessions table of your activity, without
  waiting for an answer to a report.
- A session you mark private is never rated.
