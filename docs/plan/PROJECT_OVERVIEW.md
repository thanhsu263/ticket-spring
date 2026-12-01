# Project Overview: High-Load Event Ticketing System (working title)

This document gives both team members the same picture before work starts: why this topic was chosen, what the system does, and where the scope ends.

**Status:** the team accepted the idea on 2026-11-25. The detailed plan is in [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md).

## 1. Context

- **Goal:** a Java Spring Boot project for our CVs when applying for Backend Intern roles.
- **Team:** 2 people. **Duration:** 1–2 months.
- **Requirements:** a real-world problem, technical depth that interviewers can dig into, free tools only.
- No sports court booking: one of us already built that as a course final project.

## 2. Topics Considered

| Topic | Core features | Why not chosen |
|---|---|---|
| Rental room management | Contracts, monthly invoices, utility metering, VietQR payments, bank webhooks that mark invoices paid | Saturated market: 12+ apps, many free for under 10 rooms. Automatic transfer reconciliation already exists in MONA House, SmartHome, Địa An and open GitHub repos. A very common student topic, hard to stand out. |
| Helpdesk with SLA | Tickets from email, SLA timers in business hours, auto-escalation on breach, SLA compliance reports | Small businesses already use Freshdesk, Zoho Desk, Jira Service Management (free tiers). The remaining gap is tickets on Zalo OA, but the Zalo OA API needs a paid plan. Hard to find real users. |
| Mini ATS (recruiting) | Job posts, CV intake, candidate pipeline by round, interview scheduling | Mostly CRUD and approval workflow, little load or concurrency. Market not researched in depth. |
| Group expense splitting (Splitwise-style) | Shared expenses, ledger, minimizing settlement transfers | Small scope, little to discuss technically. Market not researched in depth. |
| **High-load event ticketing** | Scheduled sale opening, virtual waiting room, holds, payment, QR tickets, check-in | **Chosen**, see section 3. |

We also looked at small-business niches: tutoring centers, motorbike repair shops, bookkeeping for household businesses after the 2026 removal of presumptive tax. All already have many products, some given away free by MISA, KiotViet and the tax authority.

## 3. Why Ticketing

1. **The problem is real and was reported in the press.**
   - In May 2025 the CTicket site, selling a concert featuring G-Dragon, went down 30 seconds after sales opened. Buyers were logged out and the organizer had to reschedule the sale.
   - Bots and scalpers used the chaos to hoard tickets.
   - Ticketbox later added an online waiting room and a security PIN.
2. **Backend depth for interviews:**
   - Concurrency and preventing overselling.
   - Idempotency when the payment gateway sends duplicate webhooks.
   - Queues, rate limiting, distributed coordination with Redis.
   - Load testing with real numbers.
3. **No real users needed.** Load test results are the evidence.
4. **Zero cost.** Everything runs in Docker on a laptop; the demo uses free tiers.
5. **No overlap with projects already on our CVs:**
   - Court booking and SmartTeach already show CRUD, realtime and scheduled jobs.
   - This project adds what is missing: high load and correctness under concurrent purchases.

We do not compete with Ticketbox or CTicket. The goal is to solve their technical problem at small scale and prove it with measurements.

## 4. Actors

| Actor | Main activities |
|---|---|
| Buyer | Browse events, join the waiting room, choose ticket type and quantity (per-user limit), hold tickets for 10 minutes, pay, receive QR tickets by email |
| Organizer | Create events (ticket types, prices, quantities, sale start time), watch tickets sold and revenue in real time, export the buyer list, pause sales |
| Check-in Staff | Scan QR codes at the gate; each ticket can be scanned only once |
| Admin | Approve organizer accounts, lock accounts suspected of being bots, view system health |
| Payment Gateway | VNPay sandbox or our own mock gateway; sends result webhooks, possibly duplicated or late |
| Scheduler | Opens sales on time, admits waiting-room batches, releases expired holds, handles stuck orders |
| External services | Email delivery, Cloudflare Turnstile human verification |

**Misuse cases to block:**
- **Bots flooding requests:** rate limiting and Turnstile.
- **Multiple accounts to bypass the ticket limit:** limits per account and per device/IP, admin account locking.
- **Holding and abandoning to hoard tickets:** time-limited holds, automatic release, a cap on holds.

## 5. Scope

**In scope (MVP):**
- Sales by ticket type (VIP, GA…), no seat map.
- Virtual waiting room, time-limited holds, sandbox payment, idempotent webhook.
- QR tickets and email, check-in screen.
- Organizer pages: create events, sales dashboard.
- Minimal admin: approve and lock accounts.
- Load tests, results in the README.

**If time allows:**
- Specific seat selection for one section.
- Refunds.
- Grafana dashboard.

**Out of scope:**
- Real payments (requires a business license).
- SMS OTP.
- Microservices or Kubernetes; one Spring Boot application running several instances is enough.
- Mobile app.

## 6. Key Technical Problems

| Problem | Approach (to be confirmed during design) |
|---|---|
| Never oversell | Atomic inventory decrement in Redis (Lua script). The database is the source of truth, with constraints as the last line of defense. |
| Time-limited holds | Hold records carry an expiry time. A job returns expired holds to inventory. |
| Duplicate payment webhooks | Idempotency key on the transaction ID. Order status moves in one direction only. |
| Thousands arriving at once | Virtual waiting room with a Redis sorted set. Purchase tokens issued in batches. |
| Bots | Rate limiting (e.g. Bucket4j with Redis), Turnstile, per-account ticket limit. |
| Email must not slow purchases | Outbox pattern, asynchronous sending. |
| Multiple instances | No state kept in memory. Scheduled jobs use ShedLock so they run in one place. |

## 7. Technology (all free)

- **Backend:** Java and Spring Boot (versions agreed before starting), Spring Security with JWT, JPA, Flyway.
- **Data:** PostgreSQL, Redis.
- **Queue:** RabbitMQ or Redis Streams.
- **Testing:** JUnit, Testcontainers, multi-threaded concurrency tests.
- **Load testing:** Gatling or k6.
- **Monitoring:** Prometheus, Grafana.
- **Frontend:** React (simple UI; the focus is the backend).
- **Local run:** Docker Compose.
- **Online demo:** Render (backend), Neon (Postgres), Upstash (Redis), Vercel (frontend).

## 8. Demo and Load Testing Are Separate

**The online demo** runs on free tiers, only so visitors can click through the purchase flow. Free tiers are weak and rate-limited. Never load test them.

**Load testing runs on a laptop:**
- Docker Compose with 2 Spring Boot instances behind Nginx, Postgres, Redis and Gatling.
- Results go in the README with the machine spec. Example:

> Laptop i5/16GB, 2 instances, 5,000 users competing for 500 tickets: 0 oversold, p95 = X ms, Y requests/second.

What must be proven is **correctness** (no overselling, no double charges) and **transparent measurement**, not a big number.

## 9. Task Split

| Member A | Member B |
|---|---|
| Purchase flow: waiting room, holds, ordering | Organizer side: event creation, dashboard |
| Sandbox payment, idempotent webhook | QR tickets, email (outbox), check-in screen |
| Rate limiting, bot protection | Admin, authorization |
| Load tests, measurement report | Shared frontend, demo deployment |

Both: database design, reviewing each other's code, writing the README.

## 10. Suggested Roadmap (8 weeks)

The week-by-week plan in [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) supersedes this table.

| Week | Work |
|---|---|
| 1 | Agree on scope, design database and API, set up repo, Docker Compose, CI |
| 2–3 | Sign-in, event creation, basic purchase flow (no load handling yet) |
| 4 | Redis holds, sandbox payment, webhook, QR tickets and email |
| 5 | Virtual waiting room, rate limiting, bot protection |
| 6 | Concurrency tests, first load test, fix bottlenecks |
| 7 | Check-in, dashboard, admin, demo deployment |
| 8 | Final load test, README (architecture, measurements, how to run), short demo video |

With only one month: drop admin and the real-time dashboard; keep the purchase flow, payment and load testing.

## 11. Final Deliverables

- Public repo with a README containing:
  - Architecture diagram
  - Load test results table
  - One-command start with `docker compose up`
- Online demo link with demo accounts for a buyer and an organizer.
- Each member can write 2–3 CV lines backed by real numbers from the project.

## Sources

- [Kenh14: concert ticket site featuring G-Dragon down after 30 seconds](https://kenh14.vn/ban-ve-som-mega-concert-co-g-dragon-website-mo-30-giay-da-sap-phai-to-chuc-2-dem-moi-dap-ung-du-hang-chuc-nghin-nguoi-xep-hang-215250520144918863.chn) (Vietnamese)
- [VTC News: ticket site overloaded, sales paused](https://vtcnews.vn/web-ban-ve-concert-co-g-dragon-qua-tai-tam-dung-de-khac-phuc-ar944396.html) (Vietnamese)
- [Znews: competition among concert ticketing platforms in Vietnam](https://znews.vn/cuoc-canh-tranh-cua-cac-nen-tang-ban-ve-concert-o-viet-nam-post1695736.html) (Vietnamese)
- [Rento: rental management software comparison 2026](https://rentoapp.vn/cam-nang/top-phan-mem-quan-ly-nha-tro-2026) (Vietnamese)
- [MONA House](https://mona.house/)
- [GitHub tuivodich/NhaTro](https://github.com/tuivodich/NhaTro)
- [ITviec: IT helpdesk software](https://itviec.com/blog/phan-mem-it-helpdesk/) (Vietnamese)
- [Zalo OA pricing](https://zalo.solutions/oa/pricing)
- [VietNamNet: presumptive tax removed from 2026](https://vietnamnet.vn/bo-thue-khoan-tu-2026-gan-5-trieu-ho-kinh-doanh-lung-tung-truoc-cuoc-choi-moi-2473219.html) (Vietnamese)
