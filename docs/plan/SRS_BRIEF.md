# Brief: Write the SRS for the High-Load Ticketing Project

This brief is for the agent that writes the SRS. Read all of it before starting.

## 1. Task

Write the first SRS (version 0.1) for the ticketing project, following [SRS_TEMPLATE.md](SRS_TEMPLATE.md) exactly.

**Task scope:**
- Write the SRS only.
- Do not write code, `docs/architecture.md` or ADRs.

**Context:**
- This is a personal project by a 2-person team, for their CVs.
- It is not a university assignment.
- **Do not use any element of the FPT University template:**
  - No cover page with a logo or "Supervisor".
  - No R7 heading structure.
  - No per-UC "Screen Layout".
  - No per-screen permission matrix.
  - No SDD section.

## 2. Inputs (read in this order)

1. [SRS_TEMPLATE.md](SRS_TEMPLATE.md): structure and writing rules. **Must be followed.**
2. [PROJECT_OVERVIEW.md](PROJECT_OVERVIEW.md): context, actors, misuse cases, scope, sources on the real incident.
3. [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md): tables, state machine, Redis keys, the 8-step purchase flow, API, test and load scenarios.

**When files 2 and 3 disagree:**
- File 3 wins.
- List the differences in the final report.

**Do not edit** these three files.

## 3. Outputs

- **Main file:** `docs/SRS.md` at the repo root (`F:\TicketSpring\docs\SRS.md`).
- **Diagrams:**
  - `docs/img/context.drawio` and `docs/img/use-cases.drawio`, plus exported `.svg` files.
  - If SVG export fails, keep the `.drawio` files, put a placeholder in the SRS and report it.
  - State machines and the conceptual ERD are written in Mermaid inside `SRS.md`.
- **Language:** English, short sentences, active voice.
- **Length:** about 25–40 printed pages. No padding. Do not copy every endpoint; OpenAPI does that.

## 4. Settled Content to Build On

The items below come from files 2 and 3. Rewrite them as requirements in the template's format. **Do not add features beyond this list.**

### 4.1 Actors and Roles

| Actor | Type | Role in the system |
|---|---|---|
| Buyer | Human | `BUYER` |
| Organizer | Human | `ORGANIZER` |
| Check-in Staff | Human | `STAFF` |
| Admin | Human | `ADMIN` |
| Payment Gateway | External system | VNPay sandbox or the mock gateway |
| Email Service | External system | SMTP (Mailpit when running locally) |
| Human Verification Service | External system | Cloudflare Turnstile |
| Scheduler | Time | Scheduled jobs |

The actor names in this table are the only names used throughout the document.

### 4.2 Use Cases (MVP)

| ID | Use Case | Primary Actor |
|---|---|---|
| UC-01 | Browse events | Buyer (including guests who are not signed in) |
| UC-02 | Register an account | Buyer |
| UC-03 | Sign in and sign out | All human actors |
| UC-04 | Join the waiting room | Buyer |
| UC-05 | Reserve tickets | Buyer |
| UC-06 | Pay for an order | Buyer |
| UC-07 | Cancel an unpaid order | Buyer |
| UC-08 | View my tickets | Buyer |
| UC-09 | Receive a payment notification | Payment Gateway |
| UC-10 | Apply for an organizer account | Organizer |
| UC-11 | Create and edit an event | Organizer |
| UC-12 | Publish, pause and resume ticket sales | Organizer |
| UC-13 | Monitor sales in real time | Organizer |
| UC-14 | Export the buyer list | Organizer |
| UC-15 | Assign check-in staff | Organizer |
| UC-16 | Check in a ticket | Check-in Staff |
| UC-17 | Approve an organizer | Admin |
| UC-18 | Lock a user account | Admin |
| UC-19 | View system health | Admin |

**Notes:**
- Merging or splitting UCs is allowed if it is clearly better; explain it in the report.
- Refunds and seat selection are "Later": list them under Out of scope, do not write UCs for them.

### 4.3 System Functions

| ID | Function | Source |
|---|---|---|
| SF-01 | Open ticket sales at the scheduled time | File 2, Scheduler actor |
| SF-02 | Admit the next waiting-room batch | File 3, step 2 |
| SF-03 | Expire unpaid orders | File 3, step 7 |
| SF-04 | Relay outbox events to the message queue | File 3, step 6 |
| SF-05 | Issue tickets and send the ticket email | File 3, step 6 |
| SF-06 | Reconcile cached inventory with the database | File 3, step 8 |
| SF-07 | Load cached inventory on startup | File 3, step 8 |

### 4.4 Known Business Rules

Rewrite each as a "must" sentence; number the BRs in a sensible order.

- Each buyer can hold or buy at most `max_per_user` tickets per event. Held tickets count toward this limit.
- A new order starts in `PENDING_PAYMENT` and expires after 10 minutes.
- A waiting-room pass token is valid for 10 minutes.
- Orders can be placed only when the event is `ON_SALE`.
- The ticket price is fixed into the order at order time (`unit_price`).
- Order status changes only according to the state machine in file 3, section 3. Every transition is conditional.
- Order status becomes `PAID` only through a signature-verified notification from the Payment Gateway. The payment result page only reads status.
- One payment gateway transaction ID creates exactly one payment record.
- Money arriving for an order that is already `EXPIRED` moves the order to `NEEDS_REFUND`; the Admin handles it outside the system.
- Ticket codes are random and unique. A ticket can be checked in only once (`VALID` → `USED`).
- Check-in Staff can check in only tickets for events they are assigned to.
- An Organizer must be approved by an Admin before publishing an event. **This is inferred from file 3 and needs confirmation: open an OI.**
- A `LOCKED` account cannot sign in or place orders.

### 4.5 Known Correctness and Non-Functional Requirements

| Group | Requirement | Verified by |
|---|---|---|
| COR | 1,000 concurrent requests for 100 tickets sell exactly 100 | Concurrency test |
| COR | 5,000 users competing for 500 tickets sell exactly 500, nobody exceeds the limit | Gatling S1 |
| COR | One user sending 20 parallel requests does not exceed `max_per_user` | Concurrency test |
| COR | 5 identical payment notifications sent in parallel create 1 payment and 1 set of tickets | Concurrency test, Gatling S2 |
| COR | When payment and expiry happen at the same time, only one wins | Concurrency test |
| COR | Resending `POST /orders` with the same Idempotency-Key returns the existing order | Integration test |
| COR | A consumer receiving the same message twice issues tickets only once | Integration test |
| CAP | When 30% of users hold and abandon, the tickets are returned and sold again | Gatling S3 |
| PERF | p95 for event browsing, before and after caching | Gatling S4. **Target: TBD, open an OI** |
| AVL | With 2 instances, a scheduled job runs in one place only; a duplicate run is still correct | Integration test |
| AVL | After a Redis restart, inventory is reloaded from the DB; the reconciliation job fixes drift | Integration test |
| SEC | Rate limits per IP and per user; Turnstile when joining the waiting room; payment notification signature verification; server-side authorization | Integration test |
| OBS | Every log line has a `requestId`; metrics exposed for Prometheus | Manual check, dashboard |
| MNT | CI runs all tests (including Testcontainers); red CI blocks merging | GitHub Actions |

**Constraints:**
- No measurements from the free-tier demo.
- All measurements go in `docs/benchmark.md`, run locally with `compose.loadtest.yml`.

### 4.6 Required Open Issues

Do not decide these. Put them in section 11 Open Issues of the SRS, with options:
1. When the Organizer pauses sales, can orders already on hold still be paid?
2. When Redis is unavailable: return a temporary error (503), or fall back to the slower DB path?
3. Waiting-room batch size (K) and admission interval. Is the pass token single-use, or reusable for 10 minutes?
4. A cap on holds to prevent hoarding: what number, counted how?
5. Can the Organizer change ticket quantities after sales open?
6. Does registration require email verification?
7. Concrete rate-limit thresholds, and the p95 target for S4.
8. Must an Organizer be approved before publishing (section 4.4)?
9. Is VNPay sandbox in the MVP, or only the mock gateway?
10. Project name.

If you find other unclear points, add OIs. Do not guess.

## 5. Lessons from the Previous SRS (Arena 3)

**Keep:**
- UC/BR/error-code traceability IDs.
- Numbered flows; coded exceptions that reference error codes.
- Every BR referenced by at least one UC.
- One term per concept; "must" for requirements.
- An Out of scope section.
- Record of Changes.

**Do not repeat:**
- NFRs that describe implementation instead of measurable requirements. Old example: "GET /v1/me issues its independent reads concurrently". Here every NFR has a Target and a Verification.
- The same information (Trigger, Actors) repeated in two blocks.
- Design details (environment variables, npm commands, class diagrams) inside the SRS.
- No state machines and no traceability to tests.

## 6. Checklist Before Handing Over

- [ ] All template sections present, in order. Unused sections are removed with their heading, not left empty.
- [ ] No `> Guidance:` lines and no `<...>` left.
- [ ] Every UC in 4.2 and SF in 4.3 is present, or the report explains the merge/split.
- [ ] Every UC has a Normal Flow, coded Exceptions, and at least 2 acceptance criteria.
- [ ] Every BR is referenced by at least one UC or SF.
- [ ] Every error code in section 9 is referenced by at least one flow, and vice versa.
- [ ] Every NFR has a Target and a Verification. Every `TBD` has a matching OI.
- [ ] Order, Ticket and Event state machines have a Mermaid diagram and a transition table consistent with file 3.
- [ ] The traceability matrix (section 10) covers every NFR-COR.
- [ ] No university name, logo, lecturer or student ID.
- [ ] No personal member information except names under Authors.

## 7. Final Report (in the language the user writes in chat, short)

- Paths of the files created.
- Count table: actors, UCs, SFs, BRs, NFRs by group, error codes, misuse cases, OIs.
- List of OIs the team must decide.
- Differences found between files 2 and 3.
- UCs merged or split, and why.
- Diagrams still using a placeholder.
