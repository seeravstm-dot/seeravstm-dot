## Matvey Karyakin

Backend and automation, Python and Go. The work I take on is usually the part
of a system that has to survive something: a crawl that gets killed at hour
forty, a payment notification delivered four times, a model provider that goes
down mid-request.

Available for freelance and contract work.

---

### Three repositories, each runnable in one command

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

Written contact preferred. Issues on any of the repositories above reach me.
