## Matvey Karyakin

Backend and automation, Python and Go. The work I take on is usually the part
of a system that has to survive something: a crawl that gets killed at hour
forty, a payment notification delivered four times, a model provider that goes
down mid-request.

Available for freelance and contract work.
**[Telegram @undkkk](https://t.me/undkkk)** ·
**[Portfolio page](https://seeravstm-dot.github.io/portfolio/)** — the same
projects plus the client work, with the numbers.

---

### Six repositories, each runnable in one command

Every one of these starts with `docker compose up` and needs no API key, no
account and no access to anyone else's site. The demo runs offline and prints
what it did.

#### [async-catalog-parser](https://github.com/seeravstm-dot/async-catalog-parser) · 110 tests

A catalog crawler you can kill and restart. Built after collecting ~6 300
dealer product records out of a ~194 000-URL industrial parts catalog, where
the things that actually broke were never the parsing.

- **[`parser/queue.py`](https://github.com/seeravstm-dot/async-catalog-parser/blob/main/parser/queue.py)** — a worker holds a *lease*, not a lock, so a dead worker and a reboot are the same event. Attempts count at claim time, so a URL that crashes its worker runs out of attempts instead of looping forever.
- **[`parser/browser.py`](https://github.com/seeravstm-dot/async-catalog-parser/blob/main/parser/browser.py)** — per-host throttling with jitter; a 429 seen by one worker cools down the host for all of them. A soft cookie gate is special-cased: the response that blocks you is the one that hands you the pass, and retrying at once took the demo crawl from 64.7 s to 5.9 s.

#### [tg-bot-payments](https://github.com/seeravstm-dot/tg-bot-payments) · 136 tests

A Telegram subscription bot whose payment webhook survives being delivered
four times. Providers guarantee *at least once*, never exactly once.

- **[`payments/webhook.py`](https://github.com/seeravstm-dot/tg-bot-payments/blob/main/payments/webhook.py)** — five failure modes with a test each: the same notification twice, a crash between "recorded" and "applied", `canceled` arriving after `succeeded`, a tampered amount, a notification for an unknown payment.
- The second one is why the access grant takes a caller's transaction. There is a test that **crashes the process mid-grant** and asserts nothing was committed — the alternative is a paying user with no access and a log that says everything is fine.

#### [fastapi-analytics-api](https://github.com/seeravstm-dot/fastapi-analytics-api) · 169 tests

Ask a question in words, get rows back — with the generated SQL checked
before it runs.

- **[`app/security/sql_guard.py`](https://github.com/seeravstm-dot/fastapi-analytics-api/blob/main/app/security/sql_guard.py)** — and the module is explicit that it is the *second* line of defence, not the first. It catches `WITH x AS (DELETE FROM orders RETURNING *) SELECT * FROM x`, which is valid PostgreSQL and a real way past a check that reads only the first word.
- **[`app/providers/fallback.py`](https://github.com/seeravstm-dot/fastapi-analytics-api/blob/main/app/providers/fallback.py)** — a timeout is retried, a rejected key is not, and the circuit breaker cannot deadlock the service: if every breaker is open, every provider is tried anyway.

#### [devops-agent](https://github.com/seeravstm-dot/devops-agent) · 154 tests

A watchdog that notices a Docker stack is broken, works out why, fixes it, and
then checks whether the fix worked. The interesting question is not how to make
a model suggest `docker restart` — it is what happens when it suggests
something else.

- **[`agent/actions.py`](https://github.com/seeravstm-dot/devops-agent/blob/main/agent/actions.py)** — the model picks a *name from a fixed list* and never supplies a command, so there is nothing to sanitise. Actions are pre-built argument vectors, `shell=False`, and parameters must match an allowlist exactly: `container="web; rm -rf /"` is rejected, not escaped. 24 hostile inputs in the tests, zero commands executed each time.
- **[`agent/runner.py`](https://github.com/seeravstm-dot/devops-agent/blob/main/agent/runner.py)** — it probes again after acting, because `docker exec` exiting 0 is not recovery. After three failed attempts on one incident it stops acting: a restart loop turns a degraded service into a dead one.

#### [seatqueue](https://github.com/seeravstm-dot/seatqueue) · 7 tests · no dependencies

Booking with a waitlist. A seat, the promotion it causes when someone cancels,
and the events announcing both are written in one transaction or not at all —
and a command that arrives twice does its work once. Standard library only.

- **[`seatqueue.py`](https://github.com/seeravstm-dot/seatqueue/blob/main/seatqueue.py)** — a run over 120 classes: 30 000 bookings, 4 200 replays, 1 200 cancellations. Exactly 2 400 seats taken, 20 per class and not one extra, with cancellations and promotions matching one for one. The benchmark asserts all of it, plus `PRAGMA integrity_check`, and fails loudly if anything slips.
- **190 s → 9–13 s.** The queries were never the problem: 35 400 commands each opened their own connection and every commit fsynced. Pooled per thread, `synchronous=NORMAL` in WAL — a durability trade-off, so it is a parameter rather than a decision made for you.
- The CI matrix includes `windows-latest` because all three bugs found here only appear where an open file cannot be deleted. Linux alone would have found none of them.

#### [dispatchmesh](https://github.com/seeravstm-dot/dispatchmesh) · 14 tests · no dependencies

Shipment reconciliation across CRM, warehouse and carrier feeds — the cases
where the CRM cancelled an order the carrier then delivered, and what each
status actually rests on.

- **[`dispatchmesh/store.py`](https://github.com/seeravstm-dot/dispatchmesh/blob/main/dispatchmesh/store.py)** — the event journal is the record and the state is derived from it, so the projection can be thrown away and rebuilt. A replay with the same payload is a duplicate; reusing an id with different content goes to quarantine rather than overwriting what is known. Heads only move forward, so a late event cannot drag a shipment backwards.
- **500 000 shipments, 2 000 000 events.** 1 025 000 replays created nothing, 500 conflicts quarantined, audit clean across all 8 shards — asserted by the benchmark itself. Two recorded runs on different hardware, 46 s and 141 s: identical counts, and the spread is the disk.
- A test opens a write transaction in a child process and kills it with `os._exit`. Committed state has to survive and the in-flight write has to vanish; the whole design rests on that, so it is tested rather than assumed.

---

### What I build

| | |
|---|---|
| **Scrapers and data pipelines** | Playwright or plain HTTP, resumable across restarts, exports to your database or store API |
| **Telegram bots** | subscriptions, payments, admin surface, moderation flows |
| **Backend services** | FastAPI and Go/Gin, PostgreSQL, Redis, Docker Compose, metrics |
| **Workflow automation** | self-hosted n8n and Make, multi-channel publishing, human-in-the-loop approval |
| **Document processing** | OCR pipelines with deterministic verification, not model guesses |

### Stack

Python · Go · FastAPI · Gin · PostgreSQL · SQLite · Redis · Playwright ·
Docker Compose · Nginx · Prometheus · n8n

### Contact

**Telegram: [@undkkk](https://t.me/undkkk)** — the fastest way to reach me.
An issue on any repository above works too.

Written contact preferred: a brief is easier to discuss in text, and
everything stays on the record. There is more detail, including client work
under NDA, on the [portfolio page](https://seeravstm-dot.github.io/portfolio/).
