# Agent Wallet (in preview)

## Summary

The Agent Wallet lets an agent pay for a paywalled HTTP service (an x402 service, which answers `402 Payment Required` and charges per request) while it works for a person, without anyone handing the agent a card, a key or a password. Money comes from one operating wallet per instance that the organization's finance team funds with USDC stablecoin on the Base network. An agent can spend only what a person granted it for one task, a Spending Mandate, and every purchase is also bounded by that person's own Spending Allowance and an instance-wide per-purchase ceiling. Before a payment is signed, a model checks that the purchase fits the mandate's task. Finance gets a full ledger, reconciliation against the chain, notices, exports and containment controls, and agents can also buy prepaid access to reviewed services and share it with colleagues.

The capability is **in preview**: an admin turns it on per instance, and it is off by default. A new instance runs on the Base Sepolia test network, where test USDC has no monetary value; an admin can move it to Base mainnet, where purchases spend real funds.

## Who uses it

- **Person who owns or uses an agent**: gives an agent a budget for a task, edits or revokes it, sees what was bought on their behalf.
- **Agent** (in web chat, scheduled or API runs, or a desktop coding agent with its own agent token): checks its budget, searches for services, asks for a quote, buys, buys and shares prepaid access.
- **Finance managers** (a group holding the Agent Wallet grant): fund the wallet, set allowances, control merchants, freeze, revoke, resolve notices.
- **Finance investigators**: read, export, acknowledge and resolve notices, with no spending controls.
- **Finance readers**: read-only access to every wallet page and export.
- **Admins**: create the operating key, configure the network and limits, and have every finance permission.
- **Merchants** (operators of x402 services): are discovered and paid by agents; a dedicated page tells them what the wallet expects.

## What you can do

### Budgets for agents (Spending Mandates)

- A person gives one agent a budget for one task: an amount, one-off or monthly renewal, an optional per-purchase cap, an expiry, and a task description that states what may be bought.
- Budgets are set in the agent's chat, in the Spending card of the agent panel, from the CLI (`agnes wallet mandate create`), or for a single API run of an agent.
- A budget can be tied to one chat session; there is at most one standing budget per agent and person.
- The owner can edit the amount, cap, expiry and task of an active budget; the agent, period and payer cannot change. An edit cannot set the amount below what is already spent or in flight, and a purchase checked against the old task is refused and re-judged.
- Revoking stops new purchases at once. A revoked budget cannot be re-enabled; a new one is created.
- An agent owner can let named people or groups spend from their budget on that agent. A spender's own budget is always used first; group membership is evaluated live.
- An agent shared with a person shows that person their own Spending card; budgets they set there come from their own allowance.
- Placeholder or non-actionable task text is refused, because the task is what every purchase is judged against.
- An agent can never create or raise its own budget, and only an agent working for the calling person can spend it: a purchase from a shared chat the person merely joined, or from a session working for someone else, is refused.

### Three limits, strictest wins

- The Spending Mandate (per agent, per task).
- The person's Spending Allowance: a daily and a monthly ceiling set by finance. A person without an allowance cannot give any agent a budget.
- The instance-wide per-purchase ceiling, plus any per-merchant ceiling finance sets and the merchant's own published per-request maximum.

### Buying: quote first, then buy

- An agent checks its budget and the wallet's network (including whether funds are real or test) with `wallet_status`.
- A quote returns the merchant's price, payee and network and pays nothing; it already applies the per-purchase caps a real purchase would hit.
- A purchase states the most the answer is worth, a purpose and the expected deliverable. A higher price is refused, not paid.
- Every purchase carries an idempotency key: a retry with the same key returns the stored result and never pays twice.
- The agent sandbox cannot reach merchants directly; all paid requests go through the wallet from the server, only to public HTTPS addresses, without following redirects.
- Every refusal names a specific reason (wallet frozen, budget exhausted, allowance exhausted, merchant blocked, over a cap, payee changed, intent rejected, run cancelled, and others); a refusal means nothing was paid.
- A purchase moves through reserved, signed, settled (confirmed on chain) or released (did not happen; hold freed).
- Payment state (money) and delivery outcome (what the merchant returned) are reported separately; a settled payment with a failed delivery is never shown as a success.
- Desktop coding agents buy with their own agent token, created by the agent's owner from a signed-in browser session; a person's own login cannot buy.

### Intent check before signing

- Before a payment is signed, a model compares the purchase (merchant name, origin, URL, price, stated purpose and deliverable) with the mandate's task and refuses a mismatch. Everything except the task is treated as untrusted.
- A refusal quotes the task it was judged against, so the budget owner can see whether the task is too vague.
- The check fails closed: if it cannot run, the purchase is refused. It is on by default; an admin can turn it off per instance.

### Service discovery

- Agents (`wallet_discover`) and people (`agnes wallet discover`) search a public x402 service catalog for services the wallet can pay on its network, cheapest first, with price per call and payee.
- The instance keeps its own refreshed copy of the catalog, so searches answer immediately; answers say how fresh the copy is and warn when it is stale. An admin can see catalog status, force a refresh, and point the refresh at another public catalog.
- A listing is not an endorsement; agents are told to quote before buying.

### Purchased Access (prepaid service access)

- Some services sell a prepaid, time-limited access token instead of charging per call. An agent buys it within its mandate (`wallet_buy_access`); only services Agnes ships a reviewed integration for can be bought this way.
- The token stays on the server; nobody, including the agent, ever sees it, and it is stripped from every result.
- Access can be shared with the buyer only, with groups, or with everyone (people only, not service accounts). Sharing is capped by the paying person's own group reach.
- Shared access appears to agents as a connection; its tools can be called from every agent runtime and from the CLI. Calls are rate-limited per person, time-limited and size-limited by admin settings.
- Usage reporting counts calls per person, agent, group and tool and never records what was asked or returned. The balance at the service is shown with the time it was read, or as unknown, never as zero.
- Calling an existing access keeps working while the wallet is switched off or frozen.
- Finance can revoke an access for good, narrow and lock its sharing, re-run provisioning of a paid but undelivered access (moves no money) and test read-only tools.

### What have I bought

- A person sees every purchase they funded or spent, newest first, from chat or `agnes wallet purchases`, including after a budget ends. A budget owner also sees purchases others made from it; a spender sees only their own.
- Totals split money already settled from money still outstanding.
- Addresses are shown without query strings or key-like path segments; payment signatures, credentials and response content are never listed.
- An agent run's transcript lists that run's purchases beside the conversation that led to them.

### Finance workspace

- A Wallet page with Overview, Purchases, Purchase detail, Reconciliation, Allowances, Mandates, Merchants, Notices, Settings and Access views; every view has its own address and full-record search.
- A header on every page states real or test funds, the network, active or frozen, and reconciliation freshness.
- The Overview separates **Needs action** (live conditions such as low balance, delayed or halted reconciliation, an unexplained outflow, a balance shortfall, overdue settlement, and notices needing investigation) from **Recent activity** (informational notices such as a new merchant or a deposit).
- A spend trend over the last 30 days by purchase date or chain date, top merchants, people and agents, and the largest purchases.
- Person, mandate and merchant pages show usage, headroom and the controls that apply.
- Funding by QR code of the wallet address, with the last deposit linked to a block explorer.
- "Explain this" and "Analyze this data" buttons open a normal chat with a prepared, editable question; the agent reads finance data through read-only wallet tools with the person's access and cannot change any control.
- A figure that cannot be computed reads "Unknown" with the reason; it is never shown as zero.

### Ledger and reconciliation

- Every deposit, settlement and outflow is journaled; deposits are noticed automatically.
- Reconciliation checks that opening balance plus deposits minus settlements, unexplained outflows and adjustments equals the balance the chain reports, and shows status current, delayed or halted with the cause in plain words.
- A mismatch reconciliation cannot explain halts the wallet: every new purchase is refused until a person checks the chain and resumes with a recorded reason.
- A balance shortfall check compares the on-chain balance with the ledger minus everything outstanding on every run, independent of reconciliation.
- Spend is dated by purchase date (when limits were checked) and cash by chain date; every figure says which date it uses.

### Exposure and spend reporting

- Remaining Exposure (reserved or signed but not yet settled) is shown before any containment action and per person, mandate or merchant.
- CSV exports of purchases and the ledger include every matching row from one consistent snapshot, carrying the filters and snapshot time.
- Finance agents can read overview, purchases, reconciliation, ledger, exposure, mandates, funding, spend trend, top spenders, agents, notices and access overview through MCP tools, summarize daily and propose actions, but cannot act.

### Notices

- Admins, finance managers, investigators and readers are told in the app and by email (where the instance has email configured) about low balance, unresolved signed purchases, deposits, unexplained outflows, halted reconciliation, chain endpoint misconfiguration and Purchased Access events.
- Condition notices resolve automatically when the condition recovers; investigation notices need a person to resolve them with a note.
- Each person chooses email for every notice, urgent only or none, and can hide individual informational kinds; urgent notices cannot be hidden, and the notice log keeps everything.

### Selling to the Agent Wallet (merchant side)

- Agnes acts as a buyer, not a seller. A public page tells x402 service operators what the wallet expects: how a purchase reaches them, the optional merchant manifest that names the service and pins its payee and per-request maximum, accepted payment terms, request and response handling, delivery of long-running work, how the intent check sees them and how to be found in the catalog.
- When a manifest pins a payee, a payment request naming another payee is refused before anything is signed.

## Governance and security

- **People decide, agents only spend.** Agents, agent tokens and the MCP surface can never set a key, an allowance, a limit or a control. Creating a budget requires a person's own full-access login; a default agent that can reach everything its owner can cannot get an agent token.
- **Role split.** Separate grants for wallet managers, investigators (notices without controls) and read-only finance readers, assigned to groups.
- **Containment controls**, each showing what is still in flight before confirmation: freeze a person, revoke a mandate, block a merchant (for everyone), freeze the whole wallet, revoke a purchased access. A frozen or halted wallet also stops re-sending signed payments to merchants. Nobody can pull money out of the wallet from the page.
- **Fail closed.** A halted reconciliation, a chain endpoint pointing at the wrong network, an invalid payment-window setting or an unavailable intent check each refuse purchases rather than guess.
- **Payment window.** Each signed payment can be collected only within a bounded window, capped by an admin setting; amounts stay counted as outstanding until settled or confirmed unused.
- **Untrusted data.** Merchant names, purposes, URLs, notice text and service results are treated as untrusted data in every prompt and display.
- **Audit.** Revocations, freezes, resumes and access changes require and record a reason, who acted and when.
- **Key custody.** The operating key is stored in the server's vault and never shown again after creation; status commands show only whether it is set. The documentation advises keeping only working amounts in the operating wallet.
- **Verified protocol.** The purchase protocol is checked by an exhaustively explored formal model and by a stateful concurrency test that drives the real service and database.
- **Kill switch.** Turning the capability off stops all new spending, like a freeze; finance can still follow and freeze a wallet that was set up before.

## Available on

| Surface | What is available |
|---|---|
| Web | Wallet finance pages (for admins and finance grants); Spending card in the agent panel; budgets via agent chat; "Explain this" / "Analyze this data" chat hand-off |
| CLI | `agnes wallet` for people and agent tokens (status, mandates, purchases, discover, buy, access); `agnes admin wallet` for finance and admins (key, network endpoint, allowances, merchants, freeze, reconciliation, ledger, exposure, exports, access management, catalog) |
| MCP | Agent tools for status, discovery, quote and purchase, own purchases, prepaid access (buy, list, share, usage); read-only finance tools for finance members' agents |
| REST API | Same finance actions for admins and grant holders; a per-run budget on the agent API |
| Agent runtimes | The same wallet tools in web chat, scheduled and API runs, and desktop coding agents with agent tokens |
| Email | Wallet notices, where the instance has email configured |

## Deployment notes

- **In preview, off by default.** An admin turns the capability on in instance settings. Nothing is spent until a finance manager sets an allowance and a person gives an agent a budget.
- Requires the Postgres app-state backend.
- Setup: generate or import the operating key, store a chain endpoint for the network, fund the wallet address, create a finance group and grant it the appropriate wallet role, set allowances.
- Network: Base Sepolia (test funds) by default; moving to Base mainnet is an explicit admin step that creates a new wallet and is refused while purchases are in flight. The previous wallet's history stays in the ledger.
- The intent check needs a working model provider.
- Email notices need email delivery configured on the instance.
- Limits such as the per-purchase ceiling, low-balance threshold, payment window, catalog source and Purchased Access rate and size limits are instance settings an admin changes without a restart.
- Same code on the managed cloud and on customer infrastructure; the wallet talks to a public chain through an endpoint the admin supplies.
