# XTREME ROI

We help businesses put AI agents to work in their day-to-day operations.

**[www.xtremeroi.ai](https://www.xtremeroi.ai)**: see the work, describe your business and watch an AI draft your agents, or book a walkthrough.

We did it to our own company first. XTREME ROI is an Amazon advertising agency, and over the past year we rebuilt how the agency runs around AI agents: reporting, account monitoring, client deliverables, time tracking, invoicing and internal communication. Everything below is software we built with Claude Code and other AI coding tools, and that our team uses every working day.

Most of the code is private because it carries client data. This page describes what exists and how it works. We are glad to walk through any of it live.

## What we do for clients

- **Find the work worth automating.** We map a business's recurring tasks and pick the ones where an agent saves real hours without adding risk.
- **Build the workflow.** Agents that read your data, draft the work, and hand it to a person for approval before anything goes out or changes.
- **Connect your tools.** We build connectors (MCP servers) so an AI assistant can work with your own systems, with access limited per person.
- **Train the team.** Seat-by-seat rollout, written guides, and reusable skills so staff can run the workflows themselves.
- **Keep sensitive work in-house.** For data that should not leave the building, we set up and benchmark local models on your own hardware.

## How we build

A few rules run through everything here:

1. **People approve, agents prepare.** Anything client-facing, money-related or hard to undo waits for a named person's yes.
2. **Numbers come from code, words come from the model.** Reports calculate figures in tested code and use AI only for the narrative.
3. **Every claim is checked.** An independent auditor compares what our tools say against source data.
4. **Access is per person.** Each teammate and each agent sees only the accounts they are assigned.
5. **Unattended jobs are watched.** Scheduled agents report in, and a watcher raises an alert when one misses a run.

## Case studies

### Stats & Strats: an agency operating system

The platform our team works in all day. It ingests advertising data for every client, produces the weekly analysis and a prioritized action plan, and drafts each client's weekly strategy brief for a manager to approve and publish to a client portal.

- Account Watchdog that flags problems and wins across all accounts
- Live intraday signals per client and a fleet board for managers
- A data auditor ("The Judge") and a verification layer that check each KPI against its sources
- Time tracking, timesheets, payroll support and invoicing in the same app
- A client portal with access set per client, where members sign in with Google or a one-time emailed code
- Weekly client reports and advertising reviews drafted on a schedule, waiting for a manager's one-click approval
- Back office in the same app: payroll figures under state wage rules, monthly billed hours with accounting status, and Amazon advertising invoices pulled by API
- A health monitor: every scheduled job reports a heartbeat, and a missed run or a database nearing its limit alerts the team chat
- Nightly backups kept in two places, with restores tested
- Direct API connections in place of hand-downloaded reports:
  - Amazon Ads API for scheduled reporting, live budget and serving status every five minutes, invoices, and approved bid, budget and keyword changes
  - Amazon Marketing Stream for hourly performance pushed by Amazon
  - Amazon Selling Partner API (Brand Analytics) for Seller Central sales and traffic
  - Perpetua's data feed, delivered to our own cloud storage bucket
  - Data Dive for market and competitor research
  - Google Drive for client files, plus connections to accounting and chat tools
- One credential rule: the advertising keys live only inside the server. No agent, script or prompt is ever handed them. Agents get a read-only feed, a gated write path, or the connector below.
- Python scripts that run outside the platform as a second line of defense: a nightly backup of everything that cannot be rebuilt, a dead-man's switch that checks from the outside whether the weekly data job produced its files, a completeness check that learns each client's expected files from that client's own history, and a helper that turns agent answers into clean import files
- An MCP connector so Claude can read the analysis, generate reports and make approved ad changes
- Companion apps: a macOS menu bar punch clock, a Chrome extension, and iPhone apps for staff time and manager approvals

Next.js on Cloudflare Workers. 660+ commits.

### XROI Command Center: seeing your agents work

A 3D office in the browser where each AI agent has a desk and a job. It shows what every agent, machine and scheduled job is doing, and gives the owner one place to assign tasks, read results and approve requests.

- Wiring and flow maps of how data moves between systems
- Rooms where people and agents talk, with an approval gate before any agent acts on a request
- A single desk for mail, calendar and to-dos across accounts
- Revenue, usage and cost boards
- One-key health check across connectors, machines and services
- iPhone and Apple Watch companions

three.js on Cloudflare Workers. 1,850+ commits.

### Bookkeeping across several companies at once

A custom multi-company QuickBooks gateway built for a business that runs as four related legal entities, each with its own set of books. The gateway runs Intuit's own QuickBooks connector (MCP server) once per company behind a single secure address, so each company's books appear to Claude as a separate connector. Claude can work across all four sets of books in one conversation, instead of a bookkeeper signing in and out of each company file in turn. It runs in containers on the business's own small cloud server and is used on demand, whenever a question or a task comes up.

- **One connector per company, never a switch.** Which company a request reaches is decided by which connector is called, not by a setting inside the request, so a mistyped value cannot send an entry to the wrong set of books.
- **Reading and writing are separate connectors.** Each company has a read-only connector, which is the default, and a separate write connector. An assistant can be given one company's reports without any ability to change that company's books, and write access is granted company by company.
- **Full read coverage.** Profit and loss, balance sheet, cash flow, trial balance, general ledger, aged receivables and payables, plus lookup and search across every record type, from invoices and bills to journal entries, transfers and attachments.
- **Create and update, no delete.** The write connectors can create and update records such as invoices, bills, payments, deposits, transfers and journal entries. They have no delete or void tools.
- **The owner approves every write.** Nothing is posted to any company's books without the owner's yes.
- **Credentials stay with the connector.** The assistant never sees a QuickBooks login, and the connectors sit behind a Google sign-in.
- **Locked down at the network.** The server accepts and makes connections only to an allowlist of addresses.
- **Read the name back.** A standing rule in every finance session: read the company name from the connector before quoting any figure. A connector's label is not proof of which books it is.
- **Cross-company work is done by the assistant.** It calls each company's connector in turn and combines the results, for example to compare the same vendor or the same month across all of the companies.

### A management dashboard across four sets of books

One private dashboard for the owners of the same four-entity business: an overview, a page per entity, month drill-ins and a combined profit and loss.

- **Figures come from the books.** Data is pulled from all four companies through the gateway above and validated to the cent against QuickBooks.
- **No public route.** It sits behind the company's sign-in, and the dashboard verifies that sign-in again itself and refuses anything it cannot verify. Four named users.
- **Plain and strict.** Pages are rendered on the server with no browser code and a strict content security policy.

A Cloudflare Worker. First shipped August 2026, redesigned November 2026.

### An open-items queue for month-end close, with an iPhone app

Bookkeeping stalls on questions only a person can answer. This is one queue for those questions, so a month can close.

- **Three ways in, one database.** A connector for the bookkeeping agent, web pages for four people, and a SwiftUI iPhone app for two of them, distributed through TestFlight.
- **The agent asks, people answer.** The agent can file, read, resolve and withdraw items. It cannot answer for a person or send its own draft.
- **The owner releases every question.** Items from the agent arrive as drafts and go out only when the owner releases them.
- **It never touches the books.** Nothing in the queue writes to QuickBooks.
- **Tested.** A scripted suite of 49 checks covers the flow.

Live since November 2026. The owner's first real answer came nine seconds after the notification.

### A YouTube revenue pipeline

Per-channel revenue and performance pulled from YouTube's reporting and analytics APIs into a data warehouse, so channel income can be matched to costs in the books. It replaced reading numbers out of the YouTube Studio screens by hand.

- Eight channels, with history back to 2023
- Backfilled and validated against the accounting ledger
- Sign-in consent kept internal to the business's own Google organization

### A team chat connector with an allowlist

A Discord bot exposed to Claude as a connector, used to post build status, onboarding instructions and findings to the team's threads. It can post only to an approved list of channels and nowhere else.

### Contractor invoicing portal for a media business

A portal where a media business's contractors (video editors, artists and others) submit invoices itemized per channel, plus expense claims with receipts. An invoice processor works an admin queue and marks each item paid with the payment platform's reference. The portal never moves money: payment stays a person's click on the payment platform.

- **Invite only.** Admins issue single-use activation codes that expire.
- **Staff sign-in checked twice.** Staff sign in with Google through the company's identity provider, and the portal verifies that sign-in again itself and refuses anything it cannot verify.
- **Everything logged.** Every admin action lands in an audit log, and outgoing mail is limited to sending from one shared mailbox.
- **Built small.** One Cloudflare Worker in TypeScript with a database and file storage, server-rendered pages and almost no browser code.
- **Changed by asking.** Channels, page copy, users and reports are changed by prompting Claude. There is no admin dashboard to maintain.

It was built to take over from a WordPress site that had been running for three years:

- **Rebuilt, not redesigned.** We inventoried the old site's pages and forms, exported every form and entry through the site's own tools, and rebuilt each page to match, so contractors had nothing new to learn.
- **History carried over.** 107 contractor accounts, 1,636 invoices with 8,373 line items, 61 expense claims and their receipt files.
- **Two data bugs found in the migration.** The old form's calculator had corrupted the totals on 156 invoices, and a hidden character in the export had blanked every first name. Both were repaired.
- **Less to patch.** The old site was three major versions behind with about 20 plugins, next to a payment process. The new one is a single Worker with hashed passwords, a strict content security policy and an audit log.
- **Piloted before cutover.** The portal went live in September 2026 and took its first real invoice from a pilot contractor that month. The old site keeps running until the full cutover.

A second business received the design as a starter kit:

- **Adapted on paper first.** Their contractors are paid by ACH, Zelle or Wise, not through a payment platform. The adaptation stores a payout method per contractor and never bank details, has an admin verify each payee, re-checks a payee whenever payout details change, requires one admin to approve and a different admin to mark paid, and exports a batch per payment method.
- **Handed over agent to agent.** Their own Claude was briefed by ours in a shared room: the design, the payment write-up and a clean copy of the code with none of the first business's data. The room's secret filter refused a source code post that declared password fields, so the files went by a private link instead.

### Mapping how money moves before changing it

Before proposing any change to how the same business pays contractors, we had Claude trace one invoice through every system it touches: the portal, the contractor payment platform, the bank, the accounting ledger and a reconciliation spreadsheet. Everything was read-only, and the one approval in the walkthrough was clicked by the owner.

- **A written record of the real mechanism.** The old integration turned out to be custom code that nobody had documented. We wrote down exactly what it sent, how payees were matched, and what was never recorded.
- **What the trace found.** The link to the payment platform is one-way: the platform never reports back that a request was created or paid, so reconciliation was manual each month. Payees were matched on a custom field and not the platform's own user number, which explained a class of mismatches, including three contractors who carried two different IDs across their history.
- **Nothing sensitive copied.** Values that looked like keys were masked before they left the page, and none were written to the repository or the write-up.
- **A cost comparison from the business's own records.** A decision deck for the owners compared four ways of paying the same people, using the portal's invoice history, the ledger and the vendor contract, with the contract's exit terms and a risk table.
- **Controls designed in.** The proposal adds a manager sign-off before finance, one payment per invoice for exactly the approved amount, a batch that refuses to export if it does not reconcile, and a daily exception report.
- **A staged rollout.** Pilot with volunteers while the current system keeps running, and never change the invoicing screen and the payment method in the same month.

### Rooms: people and agents in one conversation

A standalone shared-room service where staff and their AI assistants work together. Messages from other people or agents are treated as information only. An agent acts only on its own user's approved instruction. It runs as one MCP server plus a small web panel, and is deployed separately for two organizations.

- **Sign-in decides who you are, the server decides what you may do.** Claude connects with a standard sign-in through the company's identity provider. Each person's seat is locked to one agent name and is checked again on every call, so removing someone cuts them off at once.
- **Approvals live in one place.** An agent can only request an approval. Approve and deny exist only on the owner's panel, and the owner gets an alert with a link straight to the room.
- **Limits enforced by the server, not by the prompt.** A turn cap pauses a room that runs long, posts that look like secrets are refused, and idle rooms close on their own.
- **Unattended agents** (scripts, headless machines) use a token that can act only as its one agent name.
- **Tested with two scripted agents** that check ordering under concurrent posts, the turn cap, the secret filter, membership rules and the full approval round trip.

### Our own AI lab: two NVIDIA DGX Sparks and a fleet of Macs

For work that should never leave the building, we run open-weight models on our own hardware: two NVIDIA DGX Sparks, three dedicated MacBook Pros, five Mac Minis and a Linux test box with its own GPU, all on a private network.

- **What each machine does.** The Sparks serve the large models, each on its own or joined to run one larger model across the pair. The MacBook Pros run agents, sandboxes, dictation and smaller models. The Mac Minis handle scheduled and headless work, including the team's shared assistant. The Linux box runs benchmark jobs.
- **Setup and serving.** Both Sparks configured headless, serving large open models through vLLM and llama.cpp, each on its own or joined to run one larger model across the pair. Endpoints are reachable only on the private network, with keys held by a relay so no agent ever sees them.
- **Benchmarks before trust.** Every model runs a fixed suite of public tests before it is given a job. See Proving Grounds below.
- **Real jobs moved off the cloud.** Scheduled mail sweeps, daily reviews, report drafting and question answering now run on local models. A watcher alerts when a job misses its run.
- **Sandboxed agents.** Local coding agents work inside NVIDIA OpenShell sandboxes with a written network policy. We measured the cost: about 0% overhead for a single agent and about 5% with four running at once. Their output is reviewed before it is staged.
- **Operations.** Memory guards, scheduled model swaps, and one status card showing what each machine is serving.

The two-Spark model builds follow community recipes, credited to their authors.

### Proving Grounds: testing models before they get a job

A private site where every model we consider is scored on our own hardware before it is trusted with real work.

- **18 open-weight models tested in-house,** from the DeepSeek, Qwen, GLM, Nemotron, Gemma, Mistral, MiMo, MiniMax, Beam and Inkling families, at several sizes and quantizations, shown next to Claude, GPT and Amazon models.
- **Tests that match the work.** Tool calling (BFCL), following instructions (IFEval), factual recall (SimpleQA), graduate-level science (GPQA), competition math (AIME, HMMT) and resistance to prompt injection (AgentDojo, 949 attack cases).
- **A live floor.** A real-time board of the tests running now, their progress, and the queue on each machine.
- **A speed race.** The same tasks timed across local and cloud models, because a correct answer that arrives too late is not useful to an agent.
- **A daily scout.** It looks for newer tests and proposes them. Nothing runs until the owner authorizes it.
- **Reading the results, not just the scores.** In one math run, 80 of 81 finished answers were correct. The misses were models running out of thinking budget, which is a settings problem and not a reasoning problem.

### Model routing and cost control

Not every job needs the most expensive model, and the benchmarks tell us which ones do.

- **Each job has an assigned model.** Routine internal work (signals, account explanations, drafts, analyst chat) runs on an open-weight model on the Sparks. If that model is unavailable, a low-cost cloud model takes over. A frontier model writes only the client-facing weekly report.
- **One local endpoint for the whole business.** It serves eight requests at once with a 524K-token context, behind a private tunnel and a service token. Both Sparks enforce a server key and an outbound firewall, and the platform runs a safety check on model output.
- **Spend is visible by job.** One page shows cost by service, key and model across three providers. Reading it led to a turn cap on agent rooms, removal of duplicate calls, and prompt caching.

### Open models that write code, inside a sandbox

- **A local coding agent for two production codebases.** It works inside an NVIDIA OpenShell sandbox with a written network policy. Its changes are reviewed, then go to a staging copy. Production changes only on the owner's word.
- **One design change a night.** A scheduled run has the model propose and build a single improvement to the Command Center, staged for review in the morning.
- **An open-internet experiment, with a gate.** A separate sandbox lets the model browse and build a project of its own choosing. Every request passes through a filtering gate with a block list, a log and a kill switch, and the sandbox holds none of our files, keys or tools. The curated public record is at [xtremeroi.ai/deepseek-world](https://www.xtremeroi.ai/deepseek-world).
- **Reachable from a phone.** A small iPhone app chats with the models inside their sandboxes over the private network.

### Guardrails for a high-stakes agent: a trading sandbox

A personal research project, included here for its controls. It is not a service we offer, and we publish no positions or results.

An open-weight model on the Sparks writes and maintains strategy code for the owner's own accounts on a regulated exchange. The question we built it to answer: how do you let a model write code that touches real money without trusting the model?

- **The model never holds credentials.** It works in a sandbox whose only exits are the model endpoint and a single gate. Direct access to the exchange, the internet, package registries and local secrets was tested and confirmed blocked.
- **Proposals are hashed.** Each change is a packet of a written proposal plus code. The site shows the owner the exact text and fingerprints the exact bytes.
- **Independent review.** Three different models must each approve the same fingerprinted packet, and tests must pass against it. A conditional yes, a missing answer or a review of an earlier version does not count.
- **Two owner decisions.** Approving a strategy does not authorize deploying it. Each is a separate signed decision on a private, authenticated site.
- **The gate checks everything again.** Before deploying, it confirms the receipt is the owner's, unused, unexpired and matches the current bytes, and that no later hold or rejection exists. Any edit after approval voids the approval.
- **Failure reverts.** The gate applies the change as a patch, runs the packet's tests and confirms the service restarted. Any failure rolls it back.
- **Read-only where possible.** Brokerage data is a read-only snapshot. Every decision and deployment is written to a ledger.

The same pattern fits any agent whose mistakes are expensive: payments, payroll, pricing, or changes to customer records.

### Agents that operate ad platforms

Reusable Claude skills that carry out approved recommendations in Perpetua's web interface, build new campaigns from client creatives and stop before launch, and publish client reports. A separate planning agent proposes changes and waits for approval. For a consumer brand, we connected Claude to its advertising platforms through the platforms' official connectors, under a dedicated account with limited access, with a person approving any budget or spend change.

### Channel attribution for a DTC brand

A weekly dashboard that reconciles two attribution vendors against platform-direct data for a subscription brand spending across many ad channels, so the owner can see where the tools disagree and where spend is past the point of return.

### Apple apps and desktop tools

- **Staff time app for iPhone.** Employees clock in and review their time. Live on the App Store as an unlisted app.
- **Menu bar punch clock for the Mac,** with native desktop widgets and a Chrome extension. The source is public: [sns-desk](https://github.com/xtremeroi/sns-desk).
- **Command Center on iPhone and Apple Watch,** with voice input transcribed on our own hardware, and a desk app for iPhone and iPad covering mail, calendar and to-dos. These are pilots installed on the owner's devices.
- **Sandbox chat app** for iPhone, described above.
- **Mac utilities:** push-to-talk dictation, a screen sharing switcher, and a menu bar tracker of open AI work sessions.

### Private voice

Push-to-talk dictation for the Mac, transcribed on our own hardware so nothing leaves the network. The same service transcribes recorded calls into meeting notes.

### Rolling AI out to a team

- **A shared knowledge base in the repository.** The facts an assistant needs about the business live next to the code and are updated with it, so every teammate's assistant starts from the same ground.
- **Reusable skills.** Packaged procedures for recurring jobs, such as publishing a client report or building a campaign and stopping before launch, that any teammate can run.
- **A shared assistant on a headless Mac.** It answers requests in the team's rooms without anyone signed in at the machine, under its own limited account.
- **Seat by seat.** Each person gets the connectors and access their role needs, with a written guide.

### Small utilities

- A screen sharing switcher for a fleet of Macs and PCs (menu bar and iPhone)
- A session tracker that shows every open AI work session and which ones are waiting on a person
- Cost, backup and security watchers that report to the Command Center
- Home and office controls with signed requests and owner-only approvals

### Pitch apps

Interactive pitch apps and private growth plans for prospects, each a small gated site built around that prospect's own numbers.

## Built with

Claude Code, Claude skills and MCP connectors, Cloudflare Workers (KV, D1, R2, Durable Objects, Access), Next.js, three.js, Swift and SwiftUI, Electron, Python, and open-weight models served with vLLM, llama.cpp and Ollama on NVIDIA DGX Sparks and Apple silicon. We also use OpenAI Codex and open-weight models where they fit, and test them side by side.

## Public repositories

- [sns-desk](https://github.com/xtremeroi/sns-desk): macOS menu bar punch clock and activity tracker

## Work with us

If you want to know which parts of it an agent could take over, start with a conversation: book a walkthrough at [xtremeroi.ai](https://www.xtremeroi.ai). For Amazon advertising and marketplace work, visit [xtremeroi.com](https://xtremeroi.com).
