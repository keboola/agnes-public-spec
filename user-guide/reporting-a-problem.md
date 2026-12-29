# Reporting a problem

How to file an issue report, follow it up, bring colleagues in and answer reports for your team.

Use **Report a problem** in the **Help** menu, or press `?` to open it.
Say what you were doing, what you expected and what happened. Agnes
attaches the page, the chat you were in, your version, your browser and
recent errors.

If a server error shows a **Reference**, include it in your report. For an API
or MCP request, use the `X-Request-ID` response header. The JSON error body
carries the same value as `request_id` for standard Agnes errors.
For SCIM and errors relayed from another service, use the response header.

The form includes a screenshot of the page by default. Turn it off if the page
shows something you don't want to share: on some instances, anyone in the
chat channel your admins post reports to can open it without signing in for
30 days.

Sending the same report again within ten minutes, while it is open, does not
file a second one: you are told you already reported it.

Problems already reported are listed above the form as known problems. If
yours is one of them, click **Affects me too** instead of reporting it: you are
told when it is resolved, and a recently resolved one shows what to do.

On some instances the button opens your organization's own form instead, and
those reports are not listed in My reports.

In a chat, you can also ask Agnes to report the problem for you, and say
which image, file or chart from the conversation to include.

## Following up

My reports lists your reports. Each opens on its own page with its
conversation, and **Discussed in** with a link when the report is also discussed in a chat tool.
**References** in the list shows a report's support ticket and the chat threads it is discussed in.
The arrows beside its title, or ← and →, step through the list it was opened from.
Once a report is resolved, **All** above its messages also says who resolved it.
Search it by words from a report's title or message, or by its number (`#42`).
The number beside the title counts the reports that match. **Filter** narrows the
list by status (each alone or together, anything not resolved by default), category or when a report was
created, **Display** orders it by last activity or by when it was created, and the
page address keeps both, so a copied link opens the same list. You
get a notification in your Inbox when your report gets a reply, is
resolved, waits for your reply or is closed to replies.

A report marked **Waiting for your reply** stays under **Needs you** in the
Inbox of everyone on it until one of you replies or it stops
waiting. When someone in
Agnes asked, a reply sets it back to Open; when the support team asked,
they set its status. Where your admin turned it on, a report nobody answers gets
one reminder from Support and is resolved a few days later.

A report may first get an automated answer, marked **Automated**: a thanks closes it, and any other
reply or **Ask for a person** sends it to a person. With no reply it is
resolved after 7 working days, and a reply reopens it.

You can't close your own report: reply that it is sorted. A reply on a
resolved report reopens it. When support closes a report for good, your reply
opens a follow-up ticket.

You can attach up to five files to a comment, each up to 50 MB, or 3.5 MB on
some instances. If your report goes to a support team, a file over 3.5 MB
reaches them as a link that anyone holding it can open for 30 days.

## Duplicates

A report can be marked a duplicate of another one about the same problem. It
is then resolved, **Open #N** opens the original, and you are added to the
original under **Shared with me**. If you could not
be added, the note says so: report a new problem if you still need help.

## Bringing colleagues in

The reporter, admins and the team that answers a report can add colleagues
under **Participants**, up to 20 per report. Added people see the report as
the reporter does, get the same notifications and can reply or **Leave**,
but can't add others.

## Answering reports for your team

If your team answers reports, My reports has an
**Assigned to my teams** tab, and you get a
notification when a report is assigned to your team. Open a report to reply,
resolve it, or reassign it to another team with a short reason; the reporter
doesn't see who had it or why it moved.

Above the messages, **Comments** shows the conversation and **All** adds,
in time order, each move between teams and each person added or removed.
Only staff see these events, except any marked **Reporter sees this**.

**Mark waiting on reporter** asks the reporter for an answer; their reply, or
**Back to open**, sets the report back to Open. **Mark as duplicate** resolves
a report, points it to the original and adds its people there. The number you
type shows the original's title, status and team before you confirm.

**Mark as known problem** lists a report, with a one-line summary you write,
to everyone who reports a problem, so the same problem is reported once.
Everyone sees the summary, so write it for them.

Coordinators answer the reports no other team takes, and with admins can
take a report back from support by reassigning it.

Admins set this up with
[Admin guide: setting up issue reporting](admin-issue-reporting.md).

## From the command line

```bash
agnes issue report "Revenue dashboard shows zero for June"
agnes issue list
agnes issue comment 42 "It happens in Firefox too."
agnes issue comment 42 "Log attached." --attachment-count 1 --json   # prints the comment id
agnes issue attach 42 <comment id> error.log
```

`agnes issue attach` adds a file to a comment you wrote. Say how many files
will follow with `--attachment-count` when you write the comment, then attach
each one: a file added to a comment that announced none may never reach support.

`--attach-doctor` on `agnes issue report` adds a summary of your CLI setup,
never your token. `agnes issue --help` lists every command.

`agnes issue list`, `agnes issue shared`, and `agnes issue assigned` require
`--limit` to be at least 1. The server caps each list at 500 reports.
