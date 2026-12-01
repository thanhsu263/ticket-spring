# SRS Template for a Personal Backend Project

This template is for a personal or small-team project meant for a CV. It is not tied to any university or course.

**Sources:**
- Structure follows the spirit of ISO/IEC/IEEE 29148 (SRS).
- Measurable quality attributes follow the Volere "fit criterion" style.
- The use case specification keeps what worked in an earlier project SRS (Arena 3): UC/BR/error-code traceability, numbered flows, coded exceptions.

**How to use:**
- Copy everything below "--- TEMPLATE START ---" into `docs/SRS.md` in the project repo.
- Replace every `<...>` with real content.
- Delete every `> Guidance:` line when done.
- Write in **English**: the repo is public, recruiters can read it, and terms match the code.

**General rules:**
1. **Do not invent.** If something is not decided, add it to section 11 Open Issues instead of choosing for the team.
2. **Every requirement must be verifiable.** Every NFR has a number and a verification method. Every UC has acceptance criteria.
3. **One concept, one name** throughout the document, matching the name in code (enum, table, endpoint).
4. Requirements use **"must"**. Do not use "should", "may", "etc.", "fast", "user-friendly" in requirement sentences.
5. **The SRS says what the system must do, not how.**
   - Class diagrams, packages, internal sequences and library choices belong in `docs/architecture.md` and `docs/adr/`.
   - The SRS mentions a technology only when it is a real constraint (section 2.4).
6. **Diagrams:**
   - Mermaid for state machines and flows, because GitHub renders it directly.
   - draw.io, exported to SVG in `docs/img/`, for the context and use case diagrams, because Mermaid lacks that notation.
   - Every figure has the caption `Figure N. <Title>` and is referenced in the text before it appears.
7. **ID scheme:**

   | Kind | Format | Example |
   |---|---|---|
   | Use case | `UC-nn` | UC-05 |
   | System function without a human trigger (job, consumer) | `SF-nn` | SF-03 |
   | Business rule | `BR-nn` | BR-07 |
   | Non-functional requirement | `NFR-<CAT>-nn` | NFR-COR-01 |
   | Error/message code returned to the client | `<AREA>_<NAME>` | `ORDER_SOLD_OUT` |
   | Misuse case | `MC-nn` | MC-02 |
   | Open issue | `OI-nn` | OI-04 |

--- TEMPLATE START ---

# <Project Name> — Software Requirements Specification

| | |
|---|---|
| Version | <0.1> |
| Status | <Draft / Reviewed / Baseline> |
| Authors | <Member names> |
| Last updated | <YYYY-MM-DD> |
| Repository | <URL> |

## Record of Changes

| Date | Version | Author | Change |
|---|---|---|---|
| <YYYY-MM-DD> | 0.1 | <Name> | Initial draft |

> Guidance: newest row on top. Every requirement change adds a row naming the changed IDs (e.g. "Changed BR-04 hold time from 15 to 10 min").

## Table of Contents

> Guidance: GitHub generates a table of contents for Markdown files. Write one by hand only when exporting to PDF.

---

## 1. Introduction

### 1.1 Purpose
<One paragraph: what this document describes and who reads it (team, reviewers, recruiters).>

### 1.2 Problem Statement
<2–4 sentences on the real problem the system solves. Cite figures or real incidents in 1.5.>

### 1.3 Scope

**In scope:**
- <Feature>

**Out of scope:**
- <Feature> — <short reason>

> Guidance: list explicitly what is not built. Reviewers ask about this most.

### 1.4 Definitions and Acronyms

| Term | Definition |
|---|---|
| <Hold> | <Definition used consistently in this document> |

> Guidance: include domain terms (hold, pass token) and acronyms (IPN, QR, SSE). Every acronym used in the body must appear here.

### 1.5 References
- <Internal documents: overview, plan, architecture.md, ADRs>
- <Standards or external documents: RFCs, payment gateway API docs>
- <Articles about the real incident, if cited in 1.2>

---

## 2. Overall Description

### 2.1 Product Context
<One paragraph on where the system sits and who it talks to.>

Figure 1 shows the system and the external parties it exchanges data with.

![Figure 1. Context diagram](img/context.svg)

*Figure 1. Context diagram*

| External party | Data in | Data out |
|---|---|---|
| <Payment gateway> | <Payment notification> | <Payment request> |

### 2.2 Actors

| Actor | Type | Description | Main goals |
|---|---|---|---|
| <Buyer> | Human | <...> | <...> |
| <Payment Gateway> | External system | <...> | <...> |
| <Scheduler> | Time | <...> | <...> |

> Guidance: Type ∈ {Human, External system, Time}. The "Time" actor stands for scheduled jobs; its functions go in 3.3 (SF-nn).

### 2.3 Misuse Cases

| ID | Misuser | Threat | Required countermeasure | Related |
|---|---|---|---|---|
| MC-01 | <Bot> | <Floods requests when sales open> | <Rate limit, human verification> | <NFR-SEC-02, BR-xx> |

> Guidance: state countermeasures at requirement level ("must reject more than N requests per minute per IP"). Do not name libraries.

### 2.4 Constraints
- <Real constraints: zero budget, free services only, 8 weeks, 2 people, required language/stack if that is a project goal>

### 2.5 Assumptions and Dependencies
- <Assumption: e.g. "The payment gateway may deliver the same notification more than once and out of order.">
- <Dependency: external services, sandboxes, free-tier quotas>

---

## 3. Functional Requirements

### 3.1 Use Case Overview

Figure 2 shows the use cases grouped by actor.

![Figure 2. Use case diagram](img/use-cases.svg)

*Figure 2. Use case diagram*

| ID | Use Case | Primary Actor | Priority | Release |
|---|---|---|---|---|
| UC-01 | <Verb phrase> | <Actor> | <Must / Should / Could> | <MVP / Later> |

> Guidance:
> - A use case name is a verb phrase stating a goal, identical in the diagram, this table and the 3.2.x heading.
> - Priority uses MoSCoW. Release matches the scope in 1.3.

### 3.2 Use Case Specifications

#### 3.2.1 UC-01 <Use Case Name>

| Field | Detail |
|---|---|
| Primary Actor | <Actor> |
| Secondary Actors | <Actor or None> |
| Trigger | <Action or event that starts the use case> |
| Preconditions | PRE-1 <...><br>PRE-2 <...> |
| Postconditions | POST-1 (success) <...><br>POST-2 (failure) <...> |
| Business Rules | <BR-xx, BR-yy> |
| Related NFRs | <NFR-COR-01, ...> |
| Interface | <`POST /api/...`> ; <Screen, if any> |

**Normal Flow**
1. <What the actor does.>
2. <The system ...> (see E1)
3. ...

**Alternative Flows**
- **A1 — <name>:** at step <k>, <condition>. <Steps>. Return to step <k+1>.

**Exceptions**
- **E1 — <name>:** <condition>. The system returns `<ERROR_CODE>` and <state after the error>.

**Acceptance Criteria**
- AC-1: Given <...>, when <...>, then <...>.
- AC-2: ...

> Guidance:
> - Every error in a flow must reference a code from section 9 or a BR. No free-text messages.
> - Write acceptance criteria so they translate directly into tests.
> - Do not put screenshots in each UC. If UI is needed, list screens in 6.1.

### 3.3 System Functions (no human trigger)

| ID | Function | Trigger | Description | Business Rules |
|---|---|---|---|---|
| SF-01 | <Expire unpaid orders> | <Every 30 s> | <...> | <BR-xx> |

> Guidance: scheduled jobs, queue consumers, startup processing. Every SF must state what happens when it runs twice or is rerun (idempotent or not).

### 3.4 Authorization Matrix

| Capability / Endpoint | <Role 1> | <Role 2> | <Role 3> | Notes |
|---|---|---|---|---|
| <`POST /api/orders`> | ✓ | | | <Only own orders> |

> Guidance: the matrix is by capability or endpoint, not by screen. An empty cell means no access and the server returns 403.

---

## 4. Data Requirements

### 4.1 Domain Model

Figure 3 shows the main entities and their relationships.

<Conceptual ERD: Mermaid `erDiagram` or SVG.>

*Figure 3. Domain model*

| Entity | Description | Key attributes | Invariants |
|---|---|---|---|
| <Order> | <...> | <status, expires_at, total> | <total = Σ qty × unit_price> |

> Guidance: the Invariants column states what must always hold (e.g. "reserved quantity never exceeds total quantity"). Physical table and column names belong in `docs/architecture.md` or the migrations.

### 4.2 State Machines

<For each entity with a lifecycle: one Mermaid `stateDiagram-v2` diagram and one transition table.>

*Figure 4. <Entity> lifecycle*

| From | Event | Guard | To | Side effects |
|---|---|---|---|---|
| <PENDING_PAYMENT> | <Payment confirmed> | <Not expired> | <PAID> | <Emit OrderPaid> |

> Guidance: any transition not in the table is forbidden. State which transitions can race each other and which one wins.

### 4.3 Data Retention and Privacy
- <What data is kept and for how long; which personal data; who can see it>

---

## 5. Consistency and Concurrency Requirements

> Guidance: use this section for systems where many concurrent requests compete for one resource. Delete it otherwise.

| ID | Situation | Required outcome |
|---|---|---|
| NFR-COR-01 | <N concurrent requests for the last unit> | <Exactly one succeeds; others receive `<CODE>`> |
| NFR-COR-02 | <Same request retried with the same idempotency key> | <Returns the first result; no second side effect> |

> Guidance: NFR-COR IDs here share one sequence with section 7. Every row must have a matching test in section 10.

---

## 6. External Interface Requirements

### 6.1 User Interfaces

| Screen | Actor | Purpose | Use cases |
|---|---|---|---|
| <Event detail> | <Buyer> | <...> | <UC-01, UC-04> |

> Guidance: a functional list of screens. No screenshots in the SRS; put them in the README.

### 6.2 API Conventions
- <Base path, versioning>
- <Common error format (e.g. RFC 9457 Problem Details), required fields>
- <Required headers (Idempotency-Key, Authorization)>
- <Detailed API docs: link to OpenAPI; the SRS does not copy every endpoint>

### 6.3 External Systems

| System | Direction | Protocol | Contract requirements |
|---|---|---|---|
| <Payment gateway> | <Inbound + outbound> | <HTTPS redirect, server callback> | <Signature must be verified; duplicate and late callbacks must be handled> |

### 6.4 Asynchronous Messages

| Message | Producer | Consumer | Delivery guarantee required | Idempotency key |
|---|---|---|---|---|
| <OrderPaid> | <...> | <...> | <At least once> | <order id> |

---

## 7. Quality Attributes

> Guidance: every row needs a measurable Target and a Verification method. If there is no number yet, write `TBD` and open an OI in section 11. Keep implementation details out of the Requirement column.

| ID | Category | Requirement | Target | Verification |
|---|---|---|---|---|
| NFR-PERF-01 | Performance | <...> | <p95 ≤ X ms at Y req/s> | <Load scenario S4> |
| NFR-CAP-01 | Capacity | <...> | <...> | <...> |
| NFR-AVL-01 | Availability / Resilience | <Behaviour when a dependency is down> | <...> | <Integration test with the container stopped> |
| NFR-SEC-01 | Security | <...> | <...> | <...> |
| NFR-OBS-01 | Observability | <...> | <...> | <...> |
| NFR-MNT-01 | Maintainability | <...> | <...> | <CI check> |
| NFR-USE-01 | Usability | <...> | <...> | <...> |

Category codes: COR (correctness, section 5), PERF, CAP, AVL, SEC, OBS, MNT, USE.

### 7.1 Test Environment for Measurements
<Machine, number of instances, service configuration used for measurements. State clearly that local measurements differ from the free-tier demo.>

---

## 8. Business Rules

| ID | Rule | Rationale | Referenced by |
|---|---|---|---|
| BR-01 | <A verifiable statement> | <Why the rule exists> | <UC-05, SF-01> |

> Guidance: every BR must be referenced by at least one UC or SF. For configurable values (hold time, limits), include the parameter name.

---

## 9. Messages and Error Codes

| Code | HTTP | Message (shown to user) | Trigger | Related |
|---|---|---|---|---|
| <`ORDER_SOLD_OUT`> | <409> | <"..."> | <...> | <UC-05 E1, BR-xx> |

> Guidance: Code is the machine-readable value, identical to the field in the error response. Message is a sentence the user can read that tells them what to do next.

---

## 10. Traceability Matrix

| Requirement | Source (UC/SF/MC) | Business Rules | Verified by |
|---|---|---|---|
| <NFR-COR-01> | <UC-05> | <BR-03> | <`OrderConcurrencyTest`, scenario S1> |

> Guidance: "Verified by" names the test class or load scenario. If there is no test yet, write `Planned (week N)`. This table links the SRS to the code; update it as tests are written.

---

## 11. Open Issues

| ID | Question | Options | Owner | Decide by |
|---|---|---|---|---|
| OI-01 | <...> | <A / B> | <Name> | <YYYY-MM-DD> |

> Guidance: every `TBD` in the document must have a matching OI. When an issue is settled, remove the OI, update the affected requirements and add a Record of Changes row.

---

## Appendix A. Glossary of Domain States
<Optional: list every status enum value and its meaning, if section 4.2 is not enough.>
