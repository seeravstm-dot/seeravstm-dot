## Matvei Karyakin

Backend and automation, Python and Go, with Rust where the work has to be fast. The part
of a system that has to survive something: a crawl that gets killed at hour
forty, a payment notification delivered four times, a model provider that goes
down mid-request.

Available for freelance and contract work.
**[Telegram @undkkk](https://t.me/undkkk)** ·
**[Portfolio page](https://seeravstm-dot.github.io/portfolio/)** - the same
projects with pictures, plus the client work.

---

### Open a report before you clone anything

| | |
|---|---|
| **[Redesign](https://seeravstm-dot.github.io/portfolio/demo/selfmend.html)** | a shop before and after its redesign, with the same fields marked on both pages |
| **[Site map](https://seeravstm-dot.github.io/portfolio/demo/crawlmap.html)** | 148 pages of a shop with twenty planted flaws, and which page to edit for each |
| **[Report check](https://seeravstm-dot.github.io/portfolio/demo/groundcheck.html)** | a yearly report with the wrong numbers marked, and the right ones next to them |
| **[Data accidents](https://seeravstm-dot.github.io/portfolio/demo/driftgate.html)** | 26 daily files: which column broke, where, and the line that repairs it |
| **[Domain](https://seeravstm-dot.github.io/portfolio/demo/domainscope.html)** | six questions about a domain, answered with evidence |
| **[Migration locks](https://seeravstm-dot.github.io/portfolio/demo/locklint.html)** | who waits for a Postgres migration, before and after the rewrite |
| **[Test map](https://seeravstm-dot.github.io/portfolio/demo/testradius.html)** | which tests of click each source file can break |
| **[Deploy diff](https://seeravstm-dot.github.io/portfolio/demo/logsift.html)** | 20,000 log lines before and after a deploy |
| **[Change orders](https://seeravstm-dot.github.io/portfolio/demo/scopeproof.html)** | executed work against the approved scope, disputed items priced at nothing |
| **[Billing](https://seeravstm-dot.github.io/portfolio/demo/usageledger.html)** | metering events against the invoice lines they should have produced |
| **[Lot genealogy](https://seeravstm-dot.github.io/portfolio/demo/lotlens.html)** | a suspect component lot against the finished units it reached |
| **[Scan diff](https://seeravstm-dot.github.io/portfolio/demo/voxeldelta.html)** | two 3D scans of a room against each other, computed in front of you |
| **[Power cap](https://seeravstm-dot.github.io/portfolio/demo/factory-power-planner.html)** | a factory shift against the kilowatts it is allowed to draw - move the cap and watch orders fall out |

The scan diff runs a Rust engine in your own browser through WebAssembly and
never sends anything anywhere, and the power cap is a slider over 37
precomputed schedules. The rest are the pages that the programs below write.

### 22 repositories · 2,107 tests · green on Linux and Windows

#### Ten command line tools

| tool | tests | what it does | measured |
|---|---|---|---|
| [apiscout](https://github.com/seeravstm-dot/apiscout) | 74 | finds the hidden request behind a value on a page and writes the scraper | 10 probe requests, 137 of 137 records |
| [selfmend](https://github.com/seeravstm-dot/selfmend) | 94 | a scraper that repairs its own selectors after a redesign, or refuses | IMDb Top 250 redesign: 1000 of 1000 values |
| [crawlmap](https://github.com/seeravstm-dot/crawlmap) | 90 | crawls a site at the speed it can take and draws it as a map | 20 of 20 planted flaws; 600 pages in 41 s |
| [groundcheck](https://github.com/seeravstm-dot/groundcheck) | 194 | checks every number in a report against the data it came from | 560 planted mistakes: 557 reported, no false alarm |
| [driftgate](https://github.com/seeravstm-dot/driftgate) | 112 | stops bad data files at the door and says what happened to them | 120 real days: 5 alarms, where the usual score raises 76 |
| [domainscope](https://github.com/seeravstm-dot/domainscope) | 351 | shows what a stranger could do with a domain, and the records that stop it | 203 of 203 in the official SPF suite |
| [locklint](https://github.com/seeravstm-dot/locklint) | 251 | finds Postgres migrations that would block the application, and rewrites them | 623 of 623 predictions on the migrations of Mattermost |
| [pulseboard](https://github.com/seeravstm-dot/pulseboard) | 83 | a live dashboard for events that arrive late, twice and out of order | 65,054 events, 3 kills: 0 lost, 0 counted twice |
| [testradius](https://github.com/seeravstm-dot/testradius) | 58 | runs only the tests a change can reach, and proves it | 78 of 78 planted breakages caught |
| [logsift](https://github.com/seeravstm-dot/logsift) | 72 | folds a million log lines into templates and shows what a deploy changed | about 60,000 lines per second |

Each has a demo that needs no key and no account, and a README that says how
the number in the last column was measured, including the cases it gets wrong.

#### Twelve more: case studies, and one more tool

| repository | tests | what it survives |
|---|---|---|
| [async-catalog-parser](https://github.com/seeravstm-dot/async-catalog-parser) | 110 | being killed at hour forty and restarted |
| [tg-bot-payments](https://github.com/seeravstm-dot/tg-bot-payments) | 136 | the same payment notification delivered four times |
| [fastapi-analytics-api](https://github.com/seeravstm-dot/fastapi-analytics-api) | 169 | a generated statement that tries to delete a table |
| [devops-agent](https://github.com/seeravstm-dot/devops-agent) | 154 | a model proposing something that was never on the list |
| [seatqueue](https://github.com/seeravstm-dot/seatqueue) | 7 | 64 threads booking the one remaining seat |
| [dispatchmesh](https://github.com/seeravstm-dot/dispatchmesh) | 14 | a process killed in the middle of a write |
| [scopeproof](https://github.com/seeravstm-dot/scopeproof) | 13 | two versions of the same field record |
| [usageledger](https://github.com/seeravstm-dot/usageledger) | 16 | an invoice line redelivered thirty thousand times |
| [lotlens](https://github.com/seeravstm-dot/lotlens) | 13 | a unit the suspect lot reaches by two different paths |
| [voxel-delta](https://github.com/seeravstm-dot/voxel-delta) | 6 | a 40 KB binary nobody can read by eye |
| [factory-power-planner](https://github.com/seeravstm-dot/factory-power-planner) | 23 | the power cap dropping while the shift is already running |
| [unstick](https://github.com/seeravstm-dot/unstick) | 67 | three operating systems that each hide a different half of the answer |

Each of these runs with a single command: `docker compose up` where services are
needed, plain `python -m ...` where the standard library is enough, and one
that is just an HTML file you open - six of the twelve have no third-party
dependency at all. No API key, no account, no
access to anyone else's site. The demo runs offline and prints what it did,
and the benchmarks check their own numbers against a separate calculation and
fail loudly when they disagree.

#### [async-catalog-parser](https://github.com/seeravstm-dot/async-catalog-parser) · 110 tests

A catalog crawler you can kill and restart. Built after collecting ~6 300
dealer product records out of a ~194 000-URL industrial parts catalog, where
the things that actually broke were never the parsing.

- **[`parser/queue.py`](https://github.com/seeravstm-dot/async-catalog-parser/blob/main/parser/queue.py)** - a worker holds a *lease*, not a lock, so a dead worker and a reboot are the same event. Attempts count at claim time, so a URL that crashes its worker runs out of attempts instead of looping forever.
- **[`parser/browser.py`](https://github.com/seeravstm-dot/async-catalog-parser/blob/main/parser/browser.py)** - per-host throttling with jitter; a 429 seen by one worker cools down the host for all of them. A soft cookie gate is special-cased: the response that blocks you is the one that hands you the pass, and retrying at once took the demo crawl from 64.7 s to 5.9 s.

#### [tg-bot-payments](https://github.com/seeravstm-dot/tg-bot-payments) · 136 tests

A Telegram subscription bot whose payment webhook survives being delivered
four times. Providers guarantee *at least once*, never exactly once.

- **[`payments/webhook.py`](https://github.com/seeravstm-dot/tg-bot-payments/blob/main/payments/webhook.py)** - five failure modes with a test each: the same notification twice, a crash between "recorded" and "applied", `canceled` arriving after `succeeded`, a tampered amount, a notification for an unknown payment.
- The second one is why the access grant takes a caller's transaction. There is a test that **crashes the process mid-grant** and asserts nothing was committed - the alternative is a paying user with no access and a log that says everything is fine.

#### [fastapi-analytics-api](https://github.com/seeravstm-dot/fastapi-analytics-api) · 169 tests

Ask a question in words, get rows back - with the generated SQL checked
before it runs.

- **[`app/security/sql_guard.py`](https://github.com/seeravstm-dot/fastapi-analytics-api/blob/main/app/security/sql_guard.py)** - and the module is explicit that it is the *second* line of defence, not the first. It catches `WITH x AS (DELETE FROM orders RETURNING *) SELECT * FROM x`, which is valid PostgreSQL and a real way past a check that reads only the first word.
- **[`app/providers/fallback.py`](https://github.com/seeravstm-dot/fastapi-analytics-api/blob/main/app/providers/fallback.py)** - a timeout is retried, a rejected key is not, and the circuit breaker cannot deadlock the service: if every breaker is open, every provider is tried anyway.

#### [devops-agent](https://github.com/seeravstm-dot/devops-agent) · 154 tests

A watchdog that notices a Docker stack is broken, works out why, fixes it, and
then checks whether the fix worked. The interesting question is not how to make
a model suggest `docker restart` - it is what happens when it suggests
something else.

- **[`agent/actions.py`](https://github.com/seeravstm-dot/devops-agent/blob/main/agent/actions.py)** - the model picks a *name from a fixed list* and never supplies a command, so there is nothing to sanitise. Actions are pre-built argument vectors, `shell=False`, and parameters must match an allowlist exactly: `container="web; rm -rf /"` is rejected, not escaped. 24 hostile inputs in the tests, zero commands executed each time.
- **[`agent/runner.py`](https://github.com/seeravstm-dot/devops-agent/blob/main/agent/runner.py)** - it probes again after acting, because `docker exec` exiting 0 is not recovery. After three failed attempts on one incident it stops acting: a restart loop turns a degraded service into a dead one.

#### [seatqueue](https://github.com/seeravstm-dot/seatqueue) · 7 tests · no dependencies

Booking with a waitlist. A seat, the promotion it causes when someone cancels,
and the events announcing both are written in one transaction or not at all -
and a command that arrives twice does its work once. Standard library only.

- **[`seatqueue.py`](https://github.com/seeravstm-dot/seatqueue/blob/main/seatqueue.py)** - a run over 120 classes: 30 000 bookings, 4 200 replays, 1 200 cancellations. Exactly 2 400 seats taken, 20 per class and not one extra, with cancellations and promotions matching one for one. The benchmark asserts all of it, plus `PRAGMA integrity_check`, and fails loudly if anything slips.
- **190 s → 9-13 s.** The queries were never the problem: 35 400 commands each opened their own connection and every commit fsynced. Pooled per thread, `synchronous=NORMAL` in WAL - a durability trade-off, so it is a parameter rather than a decision made for you.
- The CI matrix includes `windows-latest` because all three bugs found here only appear where an open file cannot be deleted. Linux alone would have found none of them.

#### [dispatchmesh](https://github.com/seeravstm-dot/dispatchmesh) · 14 tests · no dependencies

Shipment reconciliation across CRM, warehouse and carrier feeds - the cases
where the CRM cancelled an order the carrier then delivered, and what each
status actually rests on.

- **[`dispatchmesh/store.py`](https://github.com/seeravstm-dot/dispatchmesh/blob/main/dispatchmesh/store.py)** - the event journal is the record and the state is derived from it, so the projection can be thrown away and rebuilt. A replay with the same payload is a duplicate; reusing an id with different content goes to quarantine rather than overwriting what is known. Heads only move forward, so a late event cannot drag a shipment backwards.
- **500 000 shipments, 2 000 000 events.** 1 025 000 replays created nothing, 500 conflicts quarantined, audit clean across all 8 shards - asserted by the benchmark itself. Two recorded runs on different hardware, 46 s and 141 s: identical counts, and the spread is the disk.
- A test opens a write transaction in a child process and kills it with `os._exit`. Committed state has to survive and the in-flight write has to vanish; the whole design rests on that, so it is tested rather than assumed.


#### [scopeproof](https://github.com/seeravstm-dot/scopeproof) · 13 tests + a UI test · no dependencies

Construction change orders: the work is done, and the question is how much of
it fell outside the approved scope. Four CSV sources read as of a cut-off date.

- **[`scopeproof/core.py`](https://github.com/seeravstm-dot/scopeproof/blob/main/scopeproof/core.py)** - an item is only turned into money when the evidence is unambiguous. A duplicate row with the same content collapses; a different row under the same key blocks the item; a field record with no document reference goes to review rather than quietly dropping out of the total. Quantities are thousandths and money is minor units, so there is no float in the calculation.
- **256 000 rows, 24 000 items.** 12 000 uncovered, 4 000 covered, 8 000 sent to manual review. A closed-form oracle and a complete replay produce the same report, asserted by the benchmark itself, on two recorded runs on different hardware.
- `verify` rebuilds an evidence pack from the SHA-256 of the source files - and the README says plainly what a hash does *not* prove: not authorship, not a signature, not admissibility.

#### [usageledger](https://github.com/seeravstm-dot/usageledger) · 16 tests · no dependencies

Usage-based billing: the service was delivered, but did it reach the invoice,
and at the right rate?

- **[`usageledger/reconcile.py`](https://github.com/seeravstm-dot/usageledger/blob/main/usageledger/reconcile.py)** - the rate is the revision in force *on the day of the event*, not the latest on file. A redelivered line charges once; a second distinct line for the same event stays in the evidence flagged for review instead of being declared a double charge. Under- and over-billing are counted separately and never netted, and currencies are never summed.
- **300 000 events, 300 001 invoice lines.** 150 001 findings, each with its evidence. 30 000 exact line replays created nothing, and replaying all 300 000 events after reopening the database inserted zero rows.
- A record arriving under a known id with different content aborts that whole import rather than overwriting what is already known.

#### [lotlens](https://github.com/seeravstm-dot/lotlens) · 13 tests · no dependencies

A suspect component lot on the production line, and the question of which
finished units it could have reached.

- **[`lotlens/core.py`](https://github.com/seeravstm-dot/lotlens/blob/main/lotlens/core.py)** - one breadth-first pass collects the descendants of the lot, a separate multi-source pass propagates incomplete-lineage markers, and a diamond counts once: a unit reachable by two paths is one unit. Confirmed, missing lineage and no-observed-link are three categories that are never collapsed into one number.
- **400 000 units, 407 144 nodes, 409 000 edges.** 18 200 confirmed with 3 640 already shipped, 14 300 needing their lineage checked, 367 500 with no observed link. A mismatch against the closed-form oracle aborts the run.
- "No link observed" is stated as a property of the snapshot rather than permission to ship, in the report as well as the README.


#### [voxel-delta](https://github.com/seeravstm-dot/voxel-delta) · Rust + WebAssembly · no dependencies

Two co-registered 3D scans of a room in, a map of what appeared and what
vanished out - in a single HTML file you open from disk.

- **The embedded binary is checkable.** `viewer.html` carries 39 758 bytes of WebAssembly as base64, which no reviewer can read. So CI rebuilds the module from [`src/lib.rs`](https://github.com/seeravstm-dot/voxel-delta/blob/main/src/lib.rs) on every push, regenerates the bundle and **fails on a single differing byte**, printing both hashes. Shipping a blob and asking to be trusted is the normal thing here; this is the alternative.
- **It cannot phone home, and that is verifiable.** The module declares **zero imports**, so it can reach nothing beyond the memory handed to it, and exports exactly three functions. The page adds `connect-src 'none'`, and the browser test asserts the whole run issued 0 HTTP requests. Scans are read through the File API and stay on the machine.
- **2 000 000 points, 20 000 removed and 20 000 added.** The expected figure comes from the generator's parameters independently of the engine, and a mismatch aborts the run. 0.59 s native, 0.98 s in WebAssembly, 1.39 s on a second slower machine with identical counts.

#### [factory-power-planner](https://github.com/seeravstm-dot/factory-power-planner) · 23 tests

A shift that has to fit under a power cap. Orders compete for machines and for
the same kilowatts, and the cap can drop while the shift is already running.
**[Move the cap yourself](https://seeravstm-dot.github.io/portfolio/demo/factory-power-planner.html)** - 37 precomputed schedules, no server.

- **[`powerplan/model.py`](https://github.com/seeravstm-dot/factory-power-planner/blob/main/powerplan/model.py)** - the verifier is a separate function from the solver and re-derives everything: precedence, machine overlap, maintenance windows, deadlines, operations already under way, and the load in every half-hour slot. `solve()` raises rather than return a plan the verifier rejects, so a solver bug shows up as a crash instead of as a schedule someone works to.
- **5 of 8 orders → 6 of 8, peak 108 kW under a 110 kW cap, no slot over.** The comparison is against a greedy planner under the same constraints, not a strawman. Drop the cap to 20 kW and the background load alone exceeds it: the demo says there is no plan and names the slot, instead of showing a plausible one.
- **The README's numbers are a CI gate.** Two cases are solved to a proven optimum and have to come out identical anywhere; the other three stop on a three-second wall clock, so only their status, baseline and zero-violation count are fixed. `tooling/check-claims.py` re-derives all of it on Linux and Windows. Two full runs on different hardware are committed and one case disagrees between them - which is the reason for saying out loud which ones can't be pinned.

#### [unstick](https://github.com/seeravstm-dot/unstick) · 67 tests · a CLI you install

The odd one out: a tool rather than a case study. *The action can't be
completed because the file is open in another program* - and the system will
not say which one. `unstick report.xlsx` says which one, and `--kill` takes it
back. Same command for a port that is already in use.

- **[`unstick/core.py`](https://github.com/seeravstm-dot/unstick/blob/main/src/unstick/core.py)** - three operating systems hide a different half of this. Linux names another user's open files only to root, macOS hides socket owners the same way, and Windows cannot enumerate every handle without a driver. So the scan reports **how many processes it could not inspect**, because an empty result and a definite "nothing" are not the same answer, and a tool that prints neither leaves you guessing.
- A shell left sitting inside a folder is enough to stop Windows renaming it, and no error message says so. Working directories are checked alongside open handles, and each hold is labelled - open file, working directory, listening socket, live connection - so a server is distinguishable from a client.
- **67 tests, none of them mocks.** Each starts a real process that opens a real file or binds a real socket, then asks the tool to find it. That caught what one machine could not: a virtualenv's `python.exe` on Windows is a launcher, so the process holding the socket is not the one `Popen` hands back. CI runs the suite on Windows, macOS and Linux against Python 3.11, 3.12 and 3.13.

---

### What I build

| | |
|---|---|
| **Scrapers and data pipelines** | Playwright or plain HTTP, resumable across restarts, exports to your database or store API |
| **Telegram bots** | subscriptions, payments, admin surface, moderation flows |
| **Backend services** | FastAPI and Go/Gin, PostgreSQL, Redis, Docker Compose, metrics |
| **Workflow automation** | self-hosted n8n and Make, multi-channel publishing, human-in-the-loop approval |
| **Document processing** | OCR pipelines with deterministic verification, not model guesses |
| **Scheduling and optimisation** | shift, route and resource plans under hard constraints, with a separate check that the plan is actually valid |

### Stack

Python · Go · Rust · WebAssembly · FastAPI · Gin · PostgreSQL · SQLite ·
DuckDB · Polars · Redis · OR-Tools CP-SAT · Playwright · Docker Compose · Nginx · Prometheus · n8n

### Contact

**Telegram: [@undkkk](https://t.me/undkkk)** - the fastest way to reach me.
An issue on any repository above works too.

Written contact preferred: a brief is easier to discuss in text, and
everything stays on the record. There is more detail, including client work
under NDA, on the [portfolio page](https://seeravstm-dot.github.io/portfolio/).
