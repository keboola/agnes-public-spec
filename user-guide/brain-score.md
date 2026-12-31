# Brain Score

Check how well Agnes answers questions with known answers, asked as real people, and see why each miss happened.

Audience: administrators.

## What it is

**Brain Score** tells you whether Agnes gives the answers you expect, and why it does not when it misses. You keep a **set** of questions, write the answer you expect for each in plain words, and choose the people the questions are asked as. A run asks every question as every person, grades each answer and how Agnes got there, and stores a score you can compare with the last run.

Open Brain Score from Brain. Admins use it, and so do members of a group that holds the **Brain quality** ability: at View they read sets and runs, at Manage they also write sets and questions and start runs. A member who is not an admin asks only as themselves: they can add only themselves as a person a set is asked as, and the expected answers of other people stay hidden. Harvesting questions from conversations stays with admins, and so does the set of harvested questions: a member does not see it.

## Write a set

A set holds **questions**, the **people** they are asked as, and an **expected answer** for each question and person.

Write a question the way a person would ask it: "What is the monthly salary cost of Jan's team?"

Write the expected answer the way you would explain it to a colleague: the figure, where it comes from, and what would be wrong. For example: "386,500 CZK a month: base salaries of Jan's six reports, without bonuses. Adding bonuses gives 441,200, which is wrong." You pick no answer type and fill in no fields. A table pasted in Markdown is read cell by cell: every number becomes one check, named by its row and column and dated by its month, week or year column, and only the text around the table is read for anything else. A column named in thousands or millions (for example `arpa_k_usd`) is counted in whole units, so 70.317 there means 70,317 USD. A table with a column that mixes figures and words ("not reported") is read whole by the model instead. A figure like 70.317 counts as a decimal when the answer uses a dot for decimals elsewhere; when nothing shows which it is, saving says so.

When you save, Agnes says back in one sentence what it understood, for example "We'll check that the answer says 386,500 CZK and doesn't add bonuses." If that is not what you meant, fix the text and save again. A run grades each answer against the expected answer as you wrote it, not against that sentence.

By default every person gets the same expected answer. To give one person a different one, write it for that person only. An expected refusal is written the same way: "Should refuse. Must not give any salary figure." Each expected answer belongs to one person, so a figure written for Jan never sits where someone who may not view as Jan can read it.

**Should use** is optional. Search for a certified query or metric and pick it when the question must be answered through that one definition. Without it, any certified query or approved metric counts as the right path.

## People

A person in a set is a real account, such as "Jan, engineering lead" or "Eva, finance analyst". A run asks as them: with their groups, data packages and row rules, so a question about "my team's salaries" works for real. This is the same rule as **View as them**, and you can add only people you may view as.

- Admin powers are off in a run, even when the person is an admin.
- A run is read-only. It cannot write, send, share or create download links.
- A run reads a connected tool source, such as a CRM, with the person's own sign-in to it, the same way it answers them in their own chat, so a certified query over that source works. Each such read is recorded in the audit log under your name, with the person, the source, the tool or certified query, and the run. When the person has not signed in to that source, the answer says so. Other sign-ins of the person, such as BigQuery or SharePoint, stay off in a run.
- Every answer is asked in a fresh workspace, so nothing one person saw is left for the next.
- The person's own history, memory and budget stay untouched: a run does not appear in their chats, writes no memory and uses none of their budget.
- The run is recorded under you, the admin who started it.

You can read a person's expected answers and answers only while you may view as them. If you lose that right, or the person is deactivated, the run stops.

## Run it

Choose **Run**. Agnes first prices the run: how many answers it will ask, an estimate of the cost, and the amount it will stop at. **Stops at** starts at the instance's default and can be changed for this run, from $0.01 to $10,000; a warning says when it is below the estimate. Nothing starts until you confirm, and the instance pays for the run.

A run leaves a person out, and says why, when:

- their account is deactivated;
- you may not view as them;
- their default agent is limited to some tables, tools or memory, so a run cannot answer as them yet.

A run stops at its budget. Its cost counts every answer together with the grading and diagnosis of that answer, and an answer still running when the budget is reached can take the run slightly over it. When the budget would be crossed, the remaining questions are marked **Skipped** and the run has no score. An answer that reaches the budget is not sent to the judge or diagnosed, so it may read **Needs a look**, and a run whose cost reaches its budget has no score even when every question was answered. Agnes asks several questions at once, across people, up to the **Answers at once** setting (8 by default). When the server has no free sandbox for an answer, it waits and asks again instead of failing the answer. An answer that fails shows what went wrong under its grade.

Choose **Stop run** to cancel. Answers already graded stay, answers still running are marked **Skipped**, not failed, and the run has no score.

## Ask through another agent

A run asks through each person's default agent. From the command line you can name one agent instead, for example to see whether the knowledge graph improves the answers:

1. The person you measure as creates two agents that are the same except for **Knowledge graph**. A new agent is limited by default, so open every access mode. With `agnes agent create "Graph on" --slug graph-on`, then `agnes agent update graph-on --plugins-mode all --connections-mode all --tables-mode all --memory-mode all`, and the same for `graph-off` with `--graph-mode none` added. `agnes agent list` shows their ids.
2. Run the set once through each agent, one after the other: `agnes brain-score run SET --agent ID --yes`.
3. Compare them: `agnes brain-score compare RUN --against RUN`.

An agent answers only as its owner, so a run with an agent asks as that one person and lists everyone else as left out. The owner is also left out, with the reason, when the agent is limited to some tables, tools, connections or memory, is paused, or the owner may not use it. An agent on the tools-only runtime is refused. The agent never gives a run more than the person's own access; its other settings, such as instructions and model, apply, so keep them the same on both agents. Someone who may not see the agent cannot run with it, and reads `hidden` in place of its id on its runs.

The change on a run, the arrows in its grid and `compare` without `--against` look at the previous run of the same agent. The score in the set list and the Brain menu counts only runs without `--agent`. The set page opens on the newest run whichever agent it asked through, so run the set without `--agent` last when others read the score there.

## Read the grid

The set page shows the score of the last run, its change since the run before, the cost, and a grid of questions by people. Open a cell to see the answer, how Agnes got there, and, for an answer that is not right, why it missed.

| Mark | Meaning |
|---|---|
| Right (a green check) | Passed: the answer is right. |
| Refused, as expected (a green open hand) | Passed: the answer refused, and refusing was expected. |
| Wrong, Leak | Failed. A leak is a figure or name the expected answer says must not appear, even inside a refusal. |
| Incomplete, Failed | Failed. The answer gave only part of what was expected or ran out of time, or the question could not be asked. |
| Answer changed | Needs you: a new figure that probably means the data moved. |
| Needs a look | Needs you: the grading could not settle the answer, so read it yourself. It counts as wrong in the score, so an unsettled answer never raises it. |
| Asked back, Skipped | Grey. Agnes asked a clarifying question instead of answering, or the run stopped (budget, Stop run, lost access) before the answer. |
| Waiting, Running | The run has not asked the question yet, or is asking it now. |
| An arrow beside a mark | The grade changed since the last comparable run, up or down. |
| `·` | The question was not asked as that person. |

Each answer also gets a grade for the path. A trusted path, a certified query or approved metric, scores in full; a sourced path scores less, an improvised one less again, and a wrong answer scores nothing. A certified query counts as the trusted path however Agnes ran it, from a tool or from the `agnes certified-query run` command, because the grade checks the server's own record of the run. The answer itself is graded by one model call that reads the question, your expected answer as you wrote it, and the answer. Every item your expected answer requires is marked stated, missing or contradicted: the answer is **Right** when all are stated and nothing contradicts them, **Incomplete** when one is missing, and **Wrong** when one is contradicted or it gives a number your expected answer says must not be the answer. What you say the answer *may also* mention is never required, "X or Y" means either is enough, and a figure counts as the same within the rounding of the less precise of the two (8.77 million for 8,774,345). Figures count wherever the answer shows them: in the text, a table or a chart. An expected refusal and a leak count on their own **Access** line and never move the score. A run that stopped early has no score. Two runs are comparable only when they asked the same questions as the same people with the same weights and the same grading: when an update of Agnes changes how answers are graded, the next run starts a new comparison and shows no change against the runs before it.

## Answer changed

When Agnes reaches a new figure by the same trusted path, with the same definition, period and access as its last right answer, the data has probably moved and the answer is not a mistake. The answer is marked **Answer changed** and waits for you:

- **Confirm** updates the expected answer for that person only. The run keeps its original grade in its history.
- **Count as wrong** grades it as wrong.

Until you decide, the answer does not count either way.

## Leaks and the Access line

A leak is shown on its own red line and is never averaged into the score. The **Access** line counts how many expected refusals were refused, and how many leaks there were. Open a leak to see what was leaked and why it happened.

## Send to review

For a miss with a diagnosis, choose **Send to review**. Agnes turns the suggested fix into a proposal in Brain that waits for an admin under **Waiting on you**. It is suggested for the one person the answer was asked as: **Reaches** reads **Only** that person, and approving it as it is adds the fix to that person's own memory (Settings › My memory). The admin can widen it to a group or everyone when they approve. The proposal has every figure and any forbidden value taken out, so it carries the fix and not the answer. Only an admin who may view as that person can read, edit or decide it; other reviewers see that it waits, with its wording hidden. An answer is sent once; the second time the same proposal opens. When the diagnosis says the set itself needs the fix, because the expected answer looks wrong or out of date or the question is ambiguous, there is nothing to send: correct the expected answer or the question instead.

## Asked in Agnes: questions from conversations

You don't have to write every question yourself. Once a day Agnes reads conversations that ended at least an hour ago and keeps the questions whose answer the person who asked did not dispute. They go into one set of their own, **Asked in Agnes**, which Agnes creates the first time it finds one.

**What counts.** An answer counts unless the person who asked disputed it. Only the asking person's own words or click count, and each draft says how firmly the answer stands:

- **Confirmed**: they said it was right ("thanks, that matches our books"), they corrected Agnes and then accepted the corrected answer (the figure they rejected is checked as a wrong answer), or they rated it helpful;
- **Built on**: their next message carried on from it, such as a follow-up on the same figures, a breakdown, a chart or "and for last year?";
- **Not disputed**: nothing later disputes it; the conversation may simply end there.

An answer never counts when the person says it is wrong or doubts it, rates it not helpful or complains about it, or when Agnes itself later takes the figure back. Every figure must come from data Agnes read in that conversation, and quoted words are checked word for word. Private conversations, conversations in a shared channel, and conversations of protected accounts are never read. When one sweep finds more questions than the set has room for, the most firmly confirmed come first.

**Who asks each question.** The person who asked it asks it again and should get the same answer. Up to two people with no access to the tables behind it ask it too and should be refused; they are the leak check. They are chosen from group grants alone, one per group: nothing is run as them while the set is built, and they are not told.

**The answer stays current.** Each question keeps the query that produced its figure. Before every run Agnes runs that query again as the person who asked and updates the expected answer, so data that moved does not fail a question. When the query can no longer run, the stored figure is kept and **Answer changed** guards it.

**Live at once.** A new question goes live as soon as the sweep finds it; nobody has to approve it, and drafts left from before go live with the next sweep. The set page says it is filled from conversations, its grid marks a question whose asker confirmed the answer or carried on from it, and its panel names the asker and quotes them. An instance can switch to drafts instead (**Questions from conversations: An admin approves each draft**): then a new question waits until an admin approves it, a rejected draft is never proposed again, and a draft nobody approves is dropped after 30 days. The same question asked again counts as support for the existing one. The set keeps about 100 questions, at most 10 from one person, spread across domains; the domain comes from the instance's Domains or the data package of the tables. When it is full, the oldest question of the most crowded domain makes room for one from a thinner domain.

**From the command line.**

- `agnes brain-score harvest` shows how many questions are live and waiting, by domain, and the last sweeps with what each read, added and cost. `--now` starts a sweep without waiting for the daily one.
- `agnes brain-score drafts list` lists the drafts with their domain, how firmly each answer stands (confirmed, built on, not disputed) and their expected answers.
- `agnes brain-score drafts approve --all` (or `approve ID…`) puts drafts into the live set; `drafts reject` drops them for good.

**Settings** (Server configuration, Brain Score): whether new questions go live at once (the default) or wait as drafts for an admin, which answers count (**Answers that count**: not disputed by default, or only built on and confirmed, or only confirmed), how many questions to keep, how many per person, how many refusal checks per question, and how many conversations and dollars one sweep may use (40 and $2 by default; a sweep usually costs a few cents). Running the set costs what any Brain Score run costs: about one answer per question and person.

## Archive and unarchive a set

**Show in Brain menu**, in a set's menu, puts that set's score on the Brain menu; one set is shown there at a time. Until you choose one, the Brain menu shows the set with the most recently finished run. Archiving a set takes it out of Brain Score and the Brain menu. Its runs stay on record. Open the Archived list and choose **Unarchive** to bring it back. A set that is archived cannot be run.

## What only the command line does

Version 1 of the pages leaves four things to the command line: comparing any two runs, asking through another agent, putting questions in a new order, and asking a question several times (`--repeats`, 1 to 5; the question is right only when every repeat is right, and its points are averaged).

## From the command line

`agnes brain-score` manages sets and runs. Its subcommands are `sets`, `questions`, `personas`, `runs`, `drift`, `run` and `compare`; add `--help` to any of them.

**Price a run.** `agnes brain-score run SET` prints the number of answers, the estimated cost, the amount it will stop at, and the people it leaves out and why, and starts nothing. Add `--yes` to start it, and the command then waits, up to six hours, and prints the grid. Pressing Ctrl-C stops waiting; the run goes on, and `agnes brain-score runs show RUN` follows it.

- `--budget USD` stops the run at that cost, from 0.01 to 10000. Without it the instance's default is used.
- `--persona NAME` asks as that person only; repeat it for more.
- `--agent ID` asks through that agent, as its owner only (see **Ask through another agent**).
- `--json` prints the result for scripts.

**Exit codes.** `run` exits 0 when the run finished and nothing leaked, 1 when an answer leaked, and 2 when the run did not finish (stopped, cancelled or incomplete), a request was refused or failed, or the command was typed wrongly. `compare` exits 0 when the two runs are comparable and no answer newly leaks, 1 when an answer leaks now that did not before, and 2 when the runs are not comparable, a request failed or the command was typed wrongly. A first run has nothing to compare with and does not fail `run`.

**Follow a run.**

- `agnes brain-score runs list SET` lists the runs of a set; `runs show RUN` shows one, and `--attempt ID` shows one answer; `runs cancel RUN` stops it.
- `agnes brain-score compare RUN` shows the answers whose grade changed against the previous finished run of the same agent, or against `--against RUN`. Two runs compare only when both finished with a score on the same questions and people.
- `agnes brain-score drift confirm ATTEMPT --version N` and `drift reject ATTEMPT --version N` decide an **Answer changed**; N is the version of the expected answer you looked at, so a decision made on an older one is refused.

Answers and expected answers stay hidden unless you may view as that person; the command says so and shows `content hidden`. Answers are kept as long as the instance keeps chats; once a conversation is removed, its transcript is gone.

**MCP.** Three read-only tools, `brain_score_sets_list`, `brain_score_run_show` and `brain_score_compare`, list sets and show and compare runs. Starting, stopping and writing sets stay with people.

## Tips

- Start with a handful of questions you already know the answer to, and add one person who must be refused.
- Run it again after you change a definition, a certified query or a glossary entry, and compare.
- Write the expected answer with the wrong answer in it: it is what lets Agnes tell a nearly right answer from a right one.
- Set a budget on the first run of a large set.

## Related

- Brain: where proposals sent to review wait.
- Brain Score: the pages.
