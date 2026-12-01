# TicketSpring: Agent Instructions

This is the repo for the high-load event ticketing project. "TicketSpring" is the folder name; the team has not chosen the product name yet.

## Language

- **Everything in this project is in English:** code, identifiers, comments, commit messages, PR descriptions, docs, ADRs, diagram labels, file and folder names.
- **Chat with the user** may be in any language. Reply in the language the user writes in.
- Never add non-English text to a file. Vietnamese source titles and URLs in a references list are the only exception.

## Context

- Personal project by a team of 2 students, built for their CVs when applying for Java/Spring Boot Backend Intern and Fresher roles.
- **Not a university assignment.** Do not use any FPT University template, logo, lecturer name or student ID.
- Duration: 8 weeks. Free tools and services only.
- Two members, A and B, split work as in `docs/plan/IMPLEMENTATION_PLAN.md`.
  - **A:** purchase flow, payment, load handling.
  - **B:** organizer side, tickets, email, check-in, admin, frontend.
- **Status on 2026-12-01:**
  - The team has accepted the idea.
  - No code yet.
  - Next task: write the SRS following `docs/plan/SRS_BRIEF.md`.

## Read Before Working (in order)

1. `docs/plan/PROJECT_OVERVIEW.md`: why this topic, actors, misuse cases, scope, technology.
2. `docs/plan/IMPLEMENTATION_PLAN.md`: data, state machine, purchase flow, API, 8-week roadmap, tests and load testing.
3. The brief for the current task. For the SRS, read `docs/plan/SRS_BRIEF.md` and `docs/plan/SRS_TEMPLATE.md`.

**Precedence when documents conflict:**
1. The user's words in chat.
2. The brief for the current task.
3. `IMPLEMENTATION_PLAN.md`.
4. `PROJECT_OVERVIEW.md`.

Report conflicts; do not silently pick one.

Do not edit files in `docs/plan/` unless the user asks.

## General Rules

- **Do not invent.** If something is not decided, ask, or add it to Open Issues when writing a document. Do not decide for the team.
- **Writing style:**
  - Short sentences, active voice, straight to the point.
  - No AI-style prose: no hedging intros, no inflated adjectives ("robust", "seamless", "cutting-edge").
- **Do not change scope.** Anything outside "In scope (MVP)" in `PROJECT_OVERVIEW.md` goes into a "later" issue, not into the work.

## Pending Decisions (week 1)

These are the proposed values in `IMPLEMENTATION_PLAN.md` section 0, awaiting team confirmation:
- Java 25 LTS.
- Spring Boot 4.x.
- RabbitMQ.
- React + Vite + TypeScript.
- Public repo.
- Project name.

Before creating the skeleton or choosing versions, ask the user whether these are settled.

## Architecture (mandatory when writing code)

- **Modular monolith:** one Spring Boot application that can run as several instances. **No microservices, no Kubernetes.**
- **Package by feature** in `backend/`:
  - `auth`, `event`, `inventory`, `waitingroom`, `order`, `payment`, `ticket`, `checkin`, `notification`, `admin`, `common`.
- **Layers inside each module:**
  - `api`: controllers, DTOs.
  - `application`: services, use cases.
  - `domain`: entities, enums, business rules.
  - `infra`: repositories, external clients.
- **Module boundaries:**
  - Modules call each other only through the other module's public service.
  - Never access another module's repository or internal entities directly.
  - Boundaries are checked in CI with Spring Modulith: `ApplicationModules.of(App.class).verify()`.
- **Interfaces (ports) only where the implementation must be swappable:**
  - `PaymentGateway`: two implementations, `VnPayGateway` and `MockGateway`.
  - `Inventory`: three implementations, selected by a config flag for benchmark comparison:
    - v0: read then write, deliberately wrong.
    - v1: conditional update in the DB.
    - v2: Lua script in Redis.
  - Do not add ports elsewhere without a reason.
- **Data principles:**
  - The DB is the source of truth; Redis is the gate in front.
  - Every order status change is a conditional update.
  - Messages go through the outbox; consumers must be idempotent.
- Every significant design decision gets a short ADR in `docs/adr/`. The first ADR is "why not microservices".

## Git and Security

- **Do not commit, push or open a PR unless the user asks.**
- **Git conventions when asked:**
  - One branch per task: `feat/`, `fix/`, `test/`, `docs/`.
  - Conventional Commits.
  - Small PRs, under about 400 lines.
- **Never commit:**
  - `.env`, keys, passwords, tokens.
  - VNPay sandbox, Turnstile or SMTP secrets.
  - Use `.env.example` with fake values instead.
- **No personal member information in the repo:** student ID, phone number, personal email, national ID number. Only full names under Authors when needed.
- **The repo will be public.**
  - Before the first push, ask the user whether `docs/plan/` (internal planning docs) stays in the public repo.
- Do not install global software or sign up for external services on the user's behalf.

## Diagrams

- State machines, conceptual ERD, sequences: **Mermaid** in Markdown, because GitHub renders it directly.
- Context and use case diagrams: **draw.io**. Save `.drawio` and `.svg` files in `docs/img/`.
- Every figure has the caption `Figure N. <Title>`.

## Expected Repo Structure

```
backend/              Spring Boot
frontend/             React
loadtest/             Gatling scenarios
docs/
  plan/               Planning documents (internal)
  SRS.md              Requirements specification
  architecture.md     Architecture, purchase flow, state machines
  adr/                Design decisions
  benchmark.md        Load test results for v0/v1/v2
  img/                Diagrams
compose.yml           Postgres, Redis, RabbitMQ, Mailpit, backend, frontend
compose.loadtest.yml  2 backend instances behind Nginx, Prometheus, Grafana
```

## Load Testing

- Measure only locally with `compose.loadtest.yml`. **Never load test the free-tier demo** (Render, Neon, Upstash, CloudAMQP, Vercel).
- Record every measurement in `docs/benchmark.md`, with the machine spec and number of instances.
