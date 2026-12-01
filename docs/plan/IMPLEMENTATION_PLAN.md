# High-Load Ticketing: Implementation Plan

Read [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md) first for context, actors and scope. This file says **what to build, in what order, who builds it, and what counts as done**.

Convention: **A** and **B** are the two members, split as in section 9 of the overview.
- **A:** purchase flow, payment, load handling.
- **B:** organizer side, tickets, email, check-in, admin, frontend.

## 0. Decisions for Week 1

These are proposed values. Change them in week 1 if needed, then keep them fixed.

| Item | Proposal | Reason |
|---|---|---|
| Project name | Team chooses | Check GitHub and Google so it does not clash with a real product |
| Java | 25 (LTS) | Both machines and CI on the same version, fewer environment issues |
| Spring Boot | Latest 4.x on start.spring.io when the repo is created | |
| Message queue | RabbitMQ | Built-in retry and dead-letter queues. Common in Java job descriptions in Vietnam. Spring AMQP is easy to use. |
| Frontend | React, Vite, TypeScript | Simple UI, low investment |
| Repo | One repo, public from the start | Recruiters can see commit and PR history |

## 1. Way of Working

**Git:**
- `main` is protected: merge only via PR, approved by the other member.
- One branch per task: `feat/...`, `fix/...`, `test/...`, `docs/...`.
- Conventional Commits (`feat: ...`, `fix: ...`). Squash merge.
- Small PRs, under about 400 lines. The PR description states what changed, how it was tested, and screenshots for UI changes.

**Task tracking:**
- GitHub Projects, one issue per task. Every issue has an assignee.
- 15-minute meeting at the start of each week: review last week, split this week.
- End-of-week demo to each other, run on the other person's machine.

**CI (GitHub Actions)** on every PR:
- Build and run backend tests (with Testcontainers).
- Lint and build the frontend.
- Red CI means no merge.

**Using AI to write code:** allowed. But every PR must be explainable line by line when the other member asks. Both of us will be interviewed on the whole system, not only our own part.

## 2. Repo Structure

```
backend/            Spring Boot, one application split into modules
frontend/           React
loadtest/           Gatling scenarios
docs/
  architecture.md   Diagrams, purchase flow, state machines
  adr/              One short file per design decision
  benchmark.md      Load test results across versions
compose.yml         Postgres, Redis, RabbitMQ, Mailpit, backend, frontend
compose.loadtest.yml  2 backend instances behind Nginx, Prometheus, Grafana
```

**Packages in `backend/`:**
- `auth`: registration, JWT, authorization
- `event`: events, ticket types
- `inventory`: inventory in Redis
- `waitingroom`: waiting room
- `order`: ordering, holds, expiry
- `payment`: payment gateway, webhooks
- `ticket`: ticket issuing, QR
- `checkin`: check-in
- `notification`: outbox, email
- `admin`
- `common`: errors, logging, configuration

No microservices. Modules call each other only through services, never directly through another module's repository.

## 3. Data

### Main Tables (PostgreSQL, Flyway)

| Table | Key columns |
|---|---|
| `users` | email (unique), password_hash, role (`BUYER`, `ORGANIZER`, `STAFF`, `ADMIN`), status (`ACTIVE`, `LOCKED`) |
| `organizer_profiles` | user_id, organization name, approved_at, approved_by |
| `events` | organizer_id, name, venue, starts_at, sale_starts_at, sale_ends_at, max_per_user, status (`DRAFT`, `PUBLISHED`, `ON_SALE`, `PAUSED`, `ENDED`) |
| `ticket_types` | event_id, name, price, total_qty, reserved_qty (held plus sold), version |
| `orders` | user_id, event_id, status, total, expires_at, idempotency_key (unique per user), version |
| `order_items` | order_id, ticket_type_id, qty, unit_price |
| `payments` | order_id, provider, provider_txn_id (unique), amount, status, raw_payload, received_at |
| `tickets` | order_id, ticket_type_id, code (random, unique), status (`VALID`, `USED`, `VOID`), checked_in_at, checked_in_by |
| `event_staff` | event_id, user_id (check-in staff for the event) |
| `outbox_events` | aggregate_id, type, payload (jsonb), status, attempts, created_at, sent_at |
| `shedlock` | ShedLock's table |

**Database constraints as the last line of defense** (if Redis is wrong, the database still refuses bad data):
- `CHECK (reserved_qty <= total_qty)`.
- Unique `payments.provider_txn_id`.
- Unique `(user_id, idempotency_key)` on `orders`.
- Unique `tickets.code`.

### Order State Machine

```
PENDING_PAYMENT ──payment OK──────> PAID
       │
       ├──hold expired──────> EXPIRED
       ├──buyer cancels─────> CANCELLED
       └──payment failed────> FAILED

EXPIRED + late payment ──> NEEDS_REFUND (recorded, admin handles manually)
```

Every status change uses a conditional update:

```sql
UPDATE orders SET status = 'PAID' WHERE id = ? AND status = 'PENDING_PAYMENT'
```

If the statement updates 0 rows, another flow changed the order first. This settles races such as payment arriving exactly at expiry, or a webhook called twice.

### Redis Keys

| Key | Type | Purpose |
|---|---|---|
| `inv:{ticketTypeId}` | number | Remaining tickets, loaded from the DB when sales open |
| `buy:{eventId}:{userId}` | number | Tickets the user has held or bought, to enforce the per-user limit |
| `wr:{eventId}` | sorted set | Waiting queue, score is the join time |
| `wr:pass:{eventId}:{token}` | string with TTL | Purchase pass, expires after 10 minutes |
| `rl:*` | bucket | Rate limiting (Bucket4j) |

## 4. Purchase Flow (the most important part)

1. **Join the waiting room:** `POST /api/events/{id}/waiting-room`. Check Turnstile and the rate limit, add the user to `wr:{eventId}`, return the queue position.
2. **Wait:** the browser calls `GET /api/events/{id}/waiting-room/me` every 3–5 seconds. Every few seconds a job admits the first K users and issues each a `pass token`.
3. **Place the order:** `POST /api/orders` with the `pass token` and `Idempotency-Key` headers.
   - A Lua script in Redis runs atomically: check the per-user limit, check inventory, decrement both. If not enough, return `409` at once without touching the DB.
   - In one DB transaction: conditionally increment `reserved_qty`, create `orders` with status `PENDING_PAYMENT` and `expires_at = now + 10 minutes`.
   - If the DB fails: add the quantity back in Redis.
   - Resending the same `Idempotency-Key` returns the existing order instead of creating a new one.
4. **Pay:** `POST /api/orders/{id}/payment` returns the gateway URL (VNPay sandbox or the mock gateway).
5. **Webhook:** `POST /api/payments/{provider}/ipn`.
   - Verify the signature.
   - Insert into `payments`; if `provider_txn_id` already exists, return OK immediately.
   - Conditionally move the order to `PAID`, then insert into `outbox_events` (`OrderPaid`). All in one transaction.
6. **Issue tickets:**
   - A relay job reads the outbox and publishes to RabbitMQ.
   - A consumer creates `tickets` and sends an email with the QR code.
   - The consumer must be idempotent by `order_id`, because a message can arrive twice. On error it retries; after the retry limit the message goes to the dead-letter queue.
7. **Expiry:** a job every 30 seconds, with ShedLock so only one instance runs it.
   - Conditionally move overdue orders to `EXPIRED`.
   - Decrement `reserved_qty` and add the quantity back in Redis.
8. **Reconciliation:** a job every few minutes compares Redis inventory with the DB. On mismatch, log a warning and correct Redis from the DB. On startup, load Redis from the DB.

**Principle:** the DB is the source of truth; Redis is the gate in front. Because of the gate, the number of requests that reach a `ticket_types` row never exceeds the number of tickets, so the DB is not overloaded.

## 5. Main API

| Group | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout` |
| Events (public) | `GET /events`, `GET /events/{id}` (cached) |
| Organizer | `POST/PUT /organizer/events`, `POST /organizer/events/{id}/ticket-types`, `POST /organizer/events/{id}/publish`, `.../pause`, `.../resume`, `GET /organizer/events/{id}/stats` (SSE), `GET /organizer/events/{id}/buyers.csv`, `POST /organizer/events/{id}/staff` |
| Buyer | `POST /events/{id}/waiting-room`, `GET .../waiting-room/me`, `POST /orders`, `GET /orders/{id}`, `POST /orders/{id}/cancel`, `POST /orders/{id}/payment`, `GET /me/tickets` |
| Payment | `POST /payments/vnpay/ipn`, `POST /payments/mock/ipn`, mock gateway page `GET /mock-gateway/{orderId}` |
| Check-in | `POST /checkin` (body is the ticket code) |
| Admin | `GET /admin/organizers?status=pending`, `POST /admin/organizers/{id}/approve`, `POST /admin/users/{id}/lock`, `GET /admin/health` |

**Conventions:**
- Every endpoint has the `/api` prefix.
- Errors use one format (Problem Details, RFC 9457).
- API docs generated with springdoc OpenAPI.
- Logs carry a `requestId` for tracing.

## 6. 8-Week Roadmap

Each week has a **done-when** condition. If it is not met, do not move on; cut other work instead.

### Week 1: Foundation

| A | B |
|---|---|
| Create repo, backend skeleton, `compose.yml` (Postgres, Redis, RabbitMQ, Mailpit) | Auth: register, JWT sign-in, refresh, role-based authorization |
| Flyway V1 from the ERD, GitHub Actions CI | Frontend skeleton: router, API client, sign-in page |

- **Both:** settle section 0, draw the ERD, write a draft `docs/architecture.md`.
- **Done when:** `docker compose up` works on both machines, CI is green, sign-in works.

### Week 2: Events and the "Naive" Purchase

| A | B |
|---|---|
| Ordering **v0**: read inventory then write, no locking | Event and ticket type CRUD for organizers, publish |
| Concurrency test: 1,000 threads buying 100 tickets, **prove v0 oversells** | Admin approves organizers |
| Ordering **v1**: conditional update in the DB, retest and get exactly 100 | Event list and detail pages |

- **Done when:** tests show v0 is wrong and v1 is correct. Keep the v0 code behind a config flag for benchmark comparisons.
- **ADR:** why not `synchronized` or in-memory locks when running several instances.

### Week 3: Holds and Payment

| A | B |
|---|---|
| Holds with `expires_at`, expiry job with ShedLock | Mock payment gateway (page with "Success" and "Fail" buttons that call the IPN) |
| `Idempotency-Key` for `POST /orders` | VNPay sandbox integration: build URL, verify signature, IPN |
| Cancel order, return inventory | Idempotent webhook, order state machine |

- **Done when:** the full flow works: buy, pay, order becomes `PAID`. Sending the same IPN 5 times in parallel creates only 1 payment record. When payment and expiry happen at the same moment, only one wins.
- **Note:** build the mock gateway first. VNPay sandbox registration can take several days; do not let it block progress.

### Week 4: Redis, Tickets, Email

| A | B |
|---|---|
| Ordering **v2**: Lua script decrements inventory and the per-user count in Redis; load and reconcile from the DB | Outbox, relay to RabbitMQ, idempotent consumer, retry and dead-letter queue |
| First Gatling scenario, **measure v1 and v2** | Ticket issuing, QR generation (ZXing), email via Mailpit |
| Record results in `docs/benchmark.md` | "My Tickets" page |

- **Done when:** there is a v1 vs v2 comparison table. A completed purchase produces an email with a QR code.

### Week 5: Waiting Room and Bot Protection

| A | B |
|---|---|
| Waiting room: sorted set, batch admission job, pass token | Rate limiting with Bucket4j (Redis module) per IP and per user |
| Queue position API | Cloudflare Turnstile when joining the waiting room |
| Re-measure with the waiting room on | Admin account locking; waiting-room page in the frontend |

- **Done when:** the 5,000 users vs 500 tickets scenario runs correctly with the waiting room. A bot flooding requests is blocked and does not harm other users.

### Week 6: Check-in, Dashboard, Observability

| A | B |
|---|---|
| Actuator, Micrometer, Prometheus, Grafana in `compose.loadtest.yml` | Check-in screen: enter code or scan QR with the camera; staff assignment |
| Find and fix bottlenecks: connection pool, indexes, cache for `GET /events` | Organizer dashboard updated via SSE, CSV export |
| `requestId` in logs | Finish the purchase flow in the frontend |

- **Done when:** the whole flow works in the UI, from creating an event to check-in. Each ticket can be scanned only once.

### Week 7: Deployment and Cross-Testing

| A | B |
|---|---|
| Final load test, all 4 scenarios from section 7, compare v0, v1, v2 | Deploy the demo: Render, Neon, Upstash, CloudAMQP, Vercel |
| Complete `docs/benchmark.md` | Seed data and demo accounts for buyer, organizer, check-in staff |

- **Both:** each member spends one session trying to break the other's part, then fixes the bugs.
- **Done when:** the demo link works and critical bugs are fixed.

### Week 8: Packaging

- **README:**
  - Short introduction, mentioning the ticket site crash.
  - Architecture diagram, purchase flow.
  - Results table.
  - How to run with `docker compose up`.
  - Demo link and demo accounts.
- Demo video of about 2 minutes.
- Each member writes 2–3 CV lines with real numbers.
- **Mock interviews:** each member presents the whole system in 10 minutes; the other asks the questions in section 9.

### If We Only Have 4 Weeks

- **Keep:** weeks 1, 2, 3, 4, then load testing and the README.
- **Drop:** waiting room (keep only rate limiting), Turnstile, SSE, admin, Grafana. The check-in screen only accepts typed codes.

## 7. Testing and Load Testing

**Automated tests** (run in CI):
- **Unit tests:** order state machine, price calculation, VNPay signature verification.
- **Integration tests** with Testcontainers, running real Postgres, Redis and RabbitMQ.
- **Concurrency tests** with `ExecutorService` and `CountDownLatch`:
  - 1,000 threads buying 100 tickets sell exactly 100.
  - One user sending 20 parallel requests does not exceed the per-user limit.
  - 5 identical IPNs sent in parallel create only 1 payment and 1 set of tickets.
  - When payment and expiry happen at the same time, only one wins.

**Gatling scenarios** (run on a laptop with `compose.loadtest.yml`):

| Scenario | Description | Must achieve |
|---|---|---|
| S1 Ticket rush | 5,000 users buying 500 tickets at once | Exactly 500 sold, nobody exceeds the per-user limit |
| S2 Webhook storm | Each IPN sent 5 times in parallel | No duplicate payments, no duplicate tickets |
| S3 Expiry | 30% of users hold tickets then abandon | Tickets are returned and sold to other users |
| S4 Event browsing | Sustained read load | Record p95 before and after caching |

**`docs/benchmark.md`** records:
- Machine spec and number of instances.
- Results table for v0, v1, v2: tickets sold, errors, p95, requests per second.
- A short paragraph explaining why the results look the way they do.

This is the most valuable part in interviews.

## 8. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| VNPay sandbox registration is slow or difficult | Build the mock gateway first; VNPay is an extra |
| Render free tier sleeps, demo starts slowly | Note it in the README; never load test the demo |
| Upstash or CloudAMQP quotas | Lower the waiting-room polling rate on the demo; load test only locally |
| One member gets stuck | Split work into small issues; if something is not done after 2 days, say so and the other helps or the scope is cut |
| Scope creep | Anything outside the overview goes into a "later" issue, not into the 8 weeks |
| The two machines behave differently | Everything runs through Docker Compose; same Java version pinned in `.java-version` or the Gradle/Maven toolchain |

## 9. Interview Preparation

Each member must be able to answer these questions. The answers are hints only; rewrite them in your own words after building the system.

1. **Why both Redis and DB constraints?** Redis rejects most requests quickly. The DB is the source of truth and the last line of defense when Redis is wrong or loses data.
2. **What if Redis dies mid-sale?** Ordering returns a temporary error or falls back to the slower DB path. When Redis comes back, inventory is reloaded from the DB. The reconciliation job fixes any drift.
3. **Why not just `SELECT ... FOR UPDATE`?** It is correct, but every request queues on one row, so it chokes under high load. Cite the v1 vs v2 numbers from the benchmark.
4. **The webhook arrives before the user returns to the site, or arrives twice?** Order status changes only through the webhook. There is a unique `provider_txn_id` and a conditional update. The result page only reads status.
5. **The hold expires exactly as payment completes?** Both sides use conditional updates, so only one wins. If money arrives after the order has expired, record `NEEDS_REFUND`.
6. **At 10x load, what breaks first?** Answer with measurements and the Grafana dashboard, not guesses.
7. **Why an outbox instead of sending email inside the transaction?** To avoid sending an email for a transaction that rolls back, or committing and then losing the message.
8. **What if the consumer receives a message twice?** The consumer is idempotent by `order_id`: if tickets were already issued, skip.
9. **With 2 instances, does the expiry job run twice?** No, because of ShedLock. Even if it did, the conditional update keeps the result correct.
10. **How do you stop one person using many accounts?** It cannot be fully prevented. Reduce the damage with Turnstile, per-IP rate limits, per-account limits, and admin locking of suspicious accounts. State this limitation openly.

## 10. Final Checklist

- [ ] Public repo, green CI, PR history with reviews from each other.
- [ ] `docker compose up` runs everything on a fresh machine.
- [ ] All 4 load test scenarios, `docs/benchmark.md` compares v0, v1, v2.
- [ ] ADRs for the main decisions.
- [ ] Demo link and demo accounts.
- [ ] Video of about 2 minutes.
- [ ] Each member has CV lines and has done a mock interview with the other.
