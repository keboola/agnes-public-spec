# Sending your Claude Code and Codex sessions

What `agnes telemetry enable` sets up, what is sent to Agnes, who can read it, and how to stop.

`agnes telemetry enable` makes Claude Code and Codex send their sessions to
Agnes as they happen, from any folder, without waiting for the end of the
session.

## Turn it on

```bash
agnes telemetry enable
agnes telemetry status
```

If your administrator requires session telemetry for your group, `agnes
onboard` turns it on without being asked and `agnes update` turns it back on
at the next session start when it was switched off; `agnes telemetry status`
shows `required by server: yes`.

It asks Agnes for a token that only the telemetry endpoint accepts, and
configures each client it finds:

- **Claude Code**: telemetry settings go into your `~/.claude/settings.json`.
  The token is not written into that file. `agnes telemetry enable` writes it
  as a header into `telemetry-headers.json` next to your Agnes configuration
  (`~/.config/agnes`, readable by you only), and Claude Code reads it through a
  small helper script beside it (`telemetry-headers.cmd` on Windows,
  `telemetry-headers.sh` elsewhere) that `otelHeadersHelper` points at. The
  helper does not start `agnes`, so telemetry keeps working while the CLI
  itself cannot start, for example during an upgrade. On macOS and Linux the
  helper also sends a fingerprint of the folder the session runs in (see
  Projects below); the Windows helper does not yet. A setup made by an
  earlier version runs `agnes telemetry headers` instead until the next
  `agnes telemetry enable` or `agnes update`; if Claude Code's `/status` then
  says the `otelHeadersHelper` failed with `uv trampoline failed to
  canonicalize script path`, nothing is sent. On Windows that means the CLI
  was installed inside the Claude desktop app, and
  [Troubleshooting](troubleshooting.md#on-windows-agnes-works-only-inside-the-claude-desktop-app)
  has the fix.
- **Codex**: an exporter section goes into a server file
  (a server file by default). Codex keeps the token in that file, which
  is made readable by you only.

Settings you made yourself are not overwritten; `agnes telemetry enable
--force` replaces them. Use `--client claude-code` or `--client codex` for just
one; `--client antigravity` sets up [Antigravity](#antigravity), which is not
included by default. `agnes update` keeps the settings in place afterwards. If one client
cannot be set up, the other still is, and `agnes telemetry status` shows which
are on.

The token never expires, so `agnes telemetry enable` sends it only to an
`https://` server address or to a server on this machine (such as
`http://your-agnes.example.com`). For any other plain `http://` address it refuses
before contacting the server and changes nothing.

The token stops working when you revoke it, or when you revoke the personal
access token `agnes` used to create it or any token that one was created from
(for `agnes init --as-admin`, the token `agnes init` signed in with). To send
telemetry again, sign in again and run `agnes telemetry enable`.

Codex has a single configuration file shared by every `agnes` profile, so
Codex is set up only while the default profile is active; other profiles skip
it.

If you sign in to a different server later, `agnes telemetry enable` refuses
while a token for the old one is stored: sign in to the old server and run
`agnes telemetry disable`, or add `--replace` to abandon that token (it stays
valid on the old server until someone revokes it there). The token of one
server is never sent to another: when `agnes update` points Claude Code at the
new server, it removes the header file until a token for that server is
stored.

## Choose where it is sent

When your administrator has turned this on, you can keep session telemetry off
until you switch it on where you want it:

*(Technical example omitted from the public copy.)*

`agnes telemetry on` writes a server setting into that folder's
`.claude/settings.local.json`, so Claude Code sessions started in that folder
are sent and sessions anywhere else are not. `agnes telemetry on --everywhere`
writes it into your Claude Code user settings instead, so every session is
sent. A setting in a folder wins over the one in your user settings. A
repository can also carry a server setting in its committed
`.claude/settings.json`; `agnes telemetry status` shows it, and your own
`agnes telemetry on` / `off` in that folder wins over it.

In the default mode every session is sent, and `agnes telemetry off` in a
folder keeps the sessions started there out.

`agnes telemetry status` tells you whether sessions started in the folder you
run it from are sent. When no settings file sets a server setting, it also
reads the variable from the environment you run it in. The value is read
without regard to case, so `OFF` works like `off`. A change applies to
sessions you start after it.

Limits:

- **If your group must send session telemetry,** every session is sent from
  every folder: opt-in is not available, a server setting is ignored, and
  `agnes telemetry on` / `off` refuse. When the server cannot tell whether your
  group must send, opt-in and `agnes telemetry off` refuse too; try again when
  it answers. If your group is made to send after you chose opt-in or turned a
  folder off, your next `agnes update` (or `agnes telemetry on` / `off`) moves
  you over, and from then every session is sent.
- **If your administrator turns the choice off,** your next `agnes update`
  sends every session from every folder again and tells you so; run
  `agnes telemetry disable` to stop it.
- **Codex has no per-folder switch.** In opt-in mode Codex sessions are not
  sent; `agnes telemetry enable --mode always` sends every Codex and Claude Code
  session again.
- **Only sessions started in the folder itself** follow that folder's setting.

## Without it: what your Activity counts

Without session telemetry, Agnes gets only what `agnes push` uploads
when a session ends: Claude Code sessions run in your Agnes workspace
folder. Sessions in any other folder and every Codex session never arrive, so
your Activity center and your administrators' Adoption page
count less than your local counters show.

What `agnes push` uploads for a session is its main transcript plus the token
usage of the subagents it started: for each subagent model call the model and
the token counts, never the subagent's prompts, answers or tool output. Those
tokens count in your Activity center on the subagent's own model. Sessions you
uploaded before your CLI could do this are uploaded once more with the next
`agnes push`, which fills in their subagent tokens.

When your administrator has turned on the telemetry off notice, Agnes
says so. Your Activity center shows "Only sessions uploaded from your workspace
are counted" while you hold no telemetry token and none of your sessions
received telemetry in the period shown, and Claude Code shows
a one-line notice with `agnes telemetry enable` when a new session starts on a
machine where telemetry is off and your administrator does not require it. The
notice comes from what the last `agnes update` found, so it stops after you run
`agnes telemetry enable`, and it is not repeated when you resume or compact a
session.

## Which Claude account a session ran under

Claude Code reports the Claude organization it was signed in to. Agnes
uses it to label each Claude Code session as run under your company's **Claude
Enterprise organization**, under **another account** (for example a personal
subscription), or under **no account** (an API key, Bedrock or Vertex). Your
Activity center shows the split for the period as **Claude
account**, and the `claude_account` column of the `agnes_sessions` and
`agnes_sessions_everyone` tables holds
`enterprise_org`, `other_account` or `no_account`. The organization id itself is
not shown to you. Sessions from before the label existed, uploaded sessions,
sessions from other tools and sessions whose client was signed in but reported
no organization are not labelled: the column is empty and the Activity center
counts them as **Not labelled**.

The same card shows **Different Claude organizations**: how many different
Claude organizations your Claude Code sessions in the period reported, for
example 2 when some ran under your company's organization and some under a
personal subscription. Two subscriptions on the same Claude login are two
organizations, so the number counts subscriptions, not logins. Every session
signed in to one organization counts once, an Enterprise seat included, and
sessions that reported no organization are not counted. The count starts when
your instance began recording organizations: earlier sessions are not
backfilled, so they stay **Not labelled** until they fall out of the period you
pick. When your administrator turns on **Show how many Claude organizations each
person used**, the leaderboard shows the same number for each listed person.

An administrator names the Enterprise organization with
an instance setting in `/admin/server-config`: the
organization's UUID, shown in Claude under **Settings › Account ›
Organization ID**.
Until it is set, sessions that name an organization stay unlabelled, and
sessions without one are still **No account**.

## When Claude Code sends nothing

When the helper fails, Claude Code sends no telemetry at all and reports it
at start-up and in `/status` as `otelHeadersHelper failed (OpenTelemetry
export headers unavailable): exited 1:` followed by the helper's message.
"No Agnes telemetry token for this server on this machine. Run: agnes
telemetry enable" means the header file is missing: after `agnes auth logout`,
after you signed in to a different server, or after it was deleted, and
`agnes telemetry status` then shows `claude-code` as `no_token`. Run
`agnes telemetry enable` (with `--replace` after a server change). The header
file is also removed while `OTEL_EXPORTER_OTLP_ENDPOINT`, or another
`OTEL_EXPORTER_OTLP_*_ENDPOINT` in your `~/.claude/settings.json`, points
somewhere other than your Agnes server: the token is never handed to
another collector, and the `claude-code` row of `enable` and `agnes update`
says so. Remove or correct that setting; `agnes telemetry enable --force` resets
`OTEL_EXPORTER_OTLP_ENDPOINT`. Setups made
by an earlier version, whose helper started `agnes telemetry headers`, move to
the helper script on the next `agnes telemetry enable` or `agnes update`.

## Check that it arrives

`enabled: True` in `agnes telemetry status` only says that the clients are set
up on this machine. Unless your administrator has turned off quiet telemetry,
`agnes telemetry status` also asks Agnes when your telemetry last
arrived and prints `last received: <time>`, or `last received: never` when
none has.

If you hold a telemetry token older than the quiet window (24 hours unless
your administrator changed it), a Claude Code or Codex session of yours that
ran in that window was uploaded and no telemetry from you arrived in it, the status
also prints a warning, and your administrators see you under **Telemetry gone
quiet**. Their telemetry is not getting through. Run `agnes telemetry headers`: it must print
an `Authorization` header, and an error there is why Claude Code sends
nothing. Fix that, run `agnes telemetry enable` and restart Claude Code and
Codex. The warning clears once telemetry from them arrives again. Using the
CLI alone, this status check included, never counts.

## What is sent

Your prompts, the agent's answers, the tools it called with their content,
token counts, and which operating system the client runs on. Whatever appeared in a session is part of it, so never paste
passwords or keys into one.

To keep the content of one session off the server, type `/agnes-private` in it
(in Codex, ask it to run `agnes mark-private`). Claude Code offers the command in
your workspace folder, and in any folder when your administrator has turned that
on. The server erases your
messages, the agent's replies and the tool inputs and outputs it already
received from that session and keeps what the session sends afterwards without
them; the session stays listed with its token counts, models, timing and which
tools, skills and subagents it used. When your administrator lets everyone see
everyone's usage, the session's token counts per day and model also stay in
`agnes_usage_daily_everyone` (numbers only, never content). See
[Privacy and your data](privacy-and-your-data.md).

When your workspace policy sets `"session_content_export"` to `false`, a
session started there is marked private as it starts. Content sent in the
seconds before the mark is erased by it, not prevented. This covers only that
workspace, and sessions in other folders are unaffected: `agnes telemetry
status` says what applies in the folder you run it from. Agnes servers support
this policy; `agnes update` installs the workspace hook that applies it.

### Cowork

Claude Cowork has no `agnes telemetry enable`. When your Claude organization's
administrator turns on Cowork monitoring and your Agnes administrator
accepts it, your Cowork conversations arrive the same way, attributed to the
Agnes account with your Claude account's e-mail. Whether prompts, answers
and tool inputs are included is set on your device by your organization, not
by you. Cowork has no `/agnes-private` command, so a Cowork session cannot be
marked private from inside it.

### Antigravity

Google's Antigravity CLI (`agy`) is set up only through environment variables,
which it reads once when it starts, so Agnes cannot write its settings
for you. Run:

```bash
agnes telemetry enable --client antigravity
```

It creates your telemetry token when you have none yet, stores it with the
server it belongs to in `telemetry.json` in your Agnes configuration
folder (`~/.config/agnes`, or `$AGNES_CONFIG_DIR` when you set it), and prints
the lines to add to your shell profile. The token is not in those lines: they
read it from that file. Add them, start a new terminal and restart Antigravity.
For the default profile the lines are these; on Windows the command prints none,
so set the same variables yourself:

*(Technical example omitted from the public copy.)*

The file is read once each time a terminal starts and both the token and the
server address come from that one read, so the token only ever goes to the
server that issued it (`agnes` replaces the file in one step, never half-written):
after `agnes telemetry enable --replace` or `agnes telemetry disable`, a new
terminal follows, and while no token is stored Antigravity sends nothing. A
running Antigravity keeps what it started with until you restart it. Another
`agnes` profile keeps its own file in `profiles/<name>/telemetry.json` inside
the same folder, and `agnes --profile <name> telemetry enable --client
antigravity` prints lines that read that one. `agnes telemetry disable --client
antigravity` changes nothing in your shell profile: delete the lines yourself.

Antigravity adds `/v1/logs` itself, so the endpoint ends in the REST API. The
protocol must be `http/protobuf`: Agnes accepts nothing else. Only the
logs carry the session; traces are accepted when they arrive and ignored, so
turning them on changes nothing. Like Codex, Antigravity has no per-folder
switch: every session it runs is sent. Antigravity sends no prompt or answer
text, so its sessions show the turns, the tools it ran with their outcome, the
model and the token counts. It sends no cost either: the cost is computed from
the token counts, and a model missing from the price table is priced like any
other client's unknown model, at the default rate.

### Other tools

A tool Agnes has no support for yet can still send to the REST API with
your telemetry token as a `Bearer` header. When it follows the OpenTelemetry
GenAI conventions (`gen_ai.*` attributes), its sessions appear right away,
labelled **Unrecognized: `<its service.name>`**, with the turns, prompts and
answers, tools, models and token counts it sends; the cost is computed from the
token counts, with cached input counted once, and an agent's summary of its
model calls is not counted again. A session's ID is the tool's name, an
underscore and the tool's own conversation ID (an instance setting, else
an instance setting, else the trace). Data sent through a shared collector's token
also adds an underscore and a short code for the person it names (an instance setting
or an instance setting), so two people behind one collector never share a session;
with your own token the ID stays the same whether or not a record names you,
so one conversation stays one session. `agnes mark-private
--session <that ID>` marks it private; the raw data it came from is erased with
it, and later data of a private session is not kept raw. When Agnes later
learns to read the tool, what it can now read of the last seven days moves into
full sessions built from the same data; the rest stays in the Unrecognized
session. A tool that sends no `gen_ai.*` data shows no session until then.

### Agents on your Mac

When the server takes them, the macOS app itself sends the conversations with your agents
on your Mac, without `agnes telemetry enable`. The page then says so
before the first message, and you can keep the conversation private there; if it says nothing, nothing is sent. `agnes push`
never takes these sessions. Removing the conversation removes its sessions from Agnes as well,
and `agnes mark-private --session <id>` removes everything that conversation sent.

## Who can read it

You, in your Activity center, and the administrators of this
Agnes instance, in their session overviews. Your sessions show up
attributed to you because the token is yours. Unless your administrator has
turned it off, **Download** on a session in the Activity center saves it as a
JSONL file, the same format an uploaded session has; nobody else can download
your sessions there.

Activity charts announce their metric and period to screen readers. Their
category labels and values are also available in an accessible data table.

## What it is used for

Unless your administrator has turned session analysis off, a session that has
been quiet for 30 minutes is analysed like an uploaded one: what the task was,
whether it succeeded and, with company memory on, the moments where you
taught or corrected the agent. A session that is both sent and uploaded is
analysed once. See [Privacy and your data](privacy-and-your-data.md).

**Projects** on your home page counts the folders you worked in. For an
uploaded session the folder comes from its transcript. For a session that is
only sent, it comes from the folder fingerprint the Claude Code helper sends
on macOS and Linux. A session sent without one (from Windows, from Codex, or
from a machine whose `agnes` has not updated its helper yet) has no folder,
and the tile then says what share of your sessions it counts (for example
"distinct folders, from 62% of sessions").

## For administrators: is it arriving?

With the `telemetry_health` switch on (the default; Instance settings),
the menu of the Telemetry page opens **Telemetry health**.
It answers three questions for one period (the last hour, 24 hours, 7 or 30
days), and every section covers the same minutes:

- **Is anything being refused?** Agnes counts every answer the telemetry
  receiver gives, per minute, from the moment this version runs, whether or
  not the page is switched on. The verdict at the top is **Refusing
  requests** when the receiver refused requests in the period, including
  requests refused as unauthorized, **Events missing** when batches the receiver already
  stored could not be processed and wait in the telemetry inbox now (a failed
  batch is processed again after the next deploy and expires after seven
  days, and then no longer counts), **Close to the limit** when its slots
  stay busy, the usage reports fall behind, or stored batches pile up in the
  telemetry inbox (half of its limit, 512 MiB by default, or the oldest received over two
  minutes ago; with store-first ingest on, the receiver refuses most requests
  at the cap), and **Nothing refused**
  otherwise. A refused
  request is retried by the client, so refusing is not the same as losing
  data, and the page says that missing events are not measured yet. It never
  says that nothing was lost.
- **Is the server keeping up?** How busy the receiver's slots got, how long
  requests waited for a slot and how long storing a batch took, against the
  point where requests start being refused, with the week's peak beside them.
  **Report freshness** says how far the usage reports are behind what was
  received: the reports include everything received until the time shown.
- **Who is covered?** People who sent in the period, new senders, people
  required to send (an instance setting) who never sent,
  sessions that count toward nobody because they came through a shared token
  (assign them with **Assign** on the page while the
  `telemetry_identity_assign` switch is on, or with
  `agnes admin telemetry identities --unassigned` and
  `agnes admin telemetry assign`), and requests refused as unauthorized, with
  the owner where the token is known, so you can tell who needs a new one.
  Each refusal names its reason (no `Authorization` header, a header that is
  not a `Bearer` token, or a token the server refuses) and the client that
  sent it (its `User-Agent`, shortened to 120 characters). For a header that
  is not a `Bearer` token only the scheme word is kept (`Basic`, `other` for
  an unknown one, `none` for a bare value), never the value. The scheme word
  `Bearer` is read in any letter case. Up to 20 clients a minute per server
  process are named; the rest are counted as `(other)`. A token used from
  several clients is listed once, with the client that sent it most. Refusals recorded before this version
  show the older reason "No usable token was sent" and no client.

**Unrecognized clients** lists the tools that sent telemetry Agnes has
no mapping for yet, by their an instance setting (`(no service.name)` when a tool
sends none): batches, people, **Sessions made** and when the last one arrived.
Agnes never throws such a batch away: it keeps it raw for seven days, so
support added later can read the last week. A tool that follows the
OpenTelemetry GenAI conventions (`gen_ai.*` attributes) also gets sessions
right away, labelled **Unrecognized: `<service.name>`** in Sessions and
attributed like any other client's (see [Other tools](#other-tools)); **Sessions
made** counts them. A tool without `gen_ai.*` data gets none. Only the
unrecognized part of a batch is held. When Agnes learns to read a tool,
its batches still held are turned into sessions: up to 500 shortly after each
start, and all of them at the daily retention run before any old batch is
removed. In the same step, what became part of a full session leaves the
Unrecognized session, so the tool's work is not counted twice; an
Unrecognized session left empty is deleted with its analysis, and its review
note moves to the full session that took most of its work (merged with an
uploaded transcript of that session first) unless that one has its own. The tool then
leaves the list.
When the same batch also carried a
session Agnes knows, the whole batch is kept with that session as before.
The held parts that made no session together stay under a size cap
(an instance setting, 512 MiB by default), shown as
**Held now**; past it the oldest go first. Parts that made Unrecognized
sessions are not trimmed by the cap and go after the seven days. The list is information, not a
failure: it never changes the verdict. A person whose account is deleted takes
their held batches with them, including ones a shared token sent whose sender
e-mail (an instance setting or an instance setting) is exactly theirs, and batches of theirs
still waiting in the telemetry inbox.

The last section, **What this page cannot see**, lists what no count can show:
batches a client never sent, the last batch of a session, Codex events, and
requests the reverse proxy answered itself during a restart. Counts are written
every 10 seconds and kept for 30 days; a process that stops loses the last few
seconds.

The same answers are in `agnes admin telemetry health [--window 1h|24h|7d|30d]
[--json]` and the `admin_telemetry_health` tool.

## Stop

```bash
agnes telemetry disable
```

This restores both files to what they were, removes only what `enable` wrote
(including the helper script and the header file), and revokes the token. Sessions already sent stay on the server; see
[Privacy and your data](privacy-and-your-data.md) for how to have
them removed. If your organization manages these tools centrally, an
administrator may set telemetry for your machine; see your administrator.

If the token was revoked on the server (from the token page or by an
administrator), nothing is sent until you run `agnes telemetry enable` again:
it checks the stored token, replaces a revoked one with a new token for this
device and updates Claude Code and Codex. If the server cannot be reached,
`enable` keeps the stored token and says so.
