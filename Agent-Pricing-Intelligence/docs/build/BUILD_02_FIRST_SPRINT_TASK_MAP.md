# **BUILD**

## **First Sprint Task Map**

### **Purpose**

This document translates the MVP implementation plan into a concrete first sprint execution map.

Its purpose is to:

* define the first practical coding sequence

* keep work dependency-aware

* prevent jumping ahead into UI or LLM work too early

* create visible milestones

* make solo-founder execution manageable

This sprint is focused on establishing the **core skeleton and deterministic foundation** of the product.

---

## **Sprint Objective**

The objective of Sprint 1 is to create a working foundation that supports:

* project bootstrapping

* repo discipline

* database setup

* domain scaffolding

* initial schema validation

* session and subject-property groundwork

This sprint is **not** intended to complete the full product.

It is intended to produce a stable starting point for all downstream work.

---

## **Sprint Success Criteria**

Sprint 1 is successful when:

* the repo is initialized and runnable

* TypeScript, validation, and testing are configured

* Prisma is connected to Postgres

* base domain entities are scaffolded

* at least one domain entity is fully modeled end-to-end

* the session and subject modules have initial working structure

* tests run successfully

* the folder structure matches the architecture docs

---

## **Sprint Boundaries**

### **In Scope**

* initial app setup

* database connection

* Prisma schema bootstrapping

* Zod setup

* Vitest setup

* module scaffolding

* initial session entity

* initial subject property entity

* initial audit event entity

* first migrations

* first validation tests

### **Out of Scope**

* comp scoring logic

* pricing calculations

* confidence engine

* LLM integration

* seller-facing output generation

* advanced UI polish

* auth hardening beyond basic setup

* export features

---

## **Sprint Work Sequence**

Work should be done in this order.

---

## **Task Group 1 — Project Bootstrap**

### **Goal**

Initialize the project and toolchain.

### **Tasks**

* create Next.js app with TypeScript

* configure pnpm

* install Tailwind CSS

* configure basic linting

* configure strict TypeScript settings

* create `.env.example`

* create root README if not already present

### **Deliverables**

* running local app

* reproducible install command

* clean project baseline

### **Acceptance Criteria**

* `pnpm install` works

* `pnpm dev` runs

* TypeScript build passes

---

## **Task Group 2 — Repo and Module Structure**

### **Goal**

Align codebase structure with architecture docs.

### **Tasks**

* create `docs/` subfolders if not already complete

* create `src/modules/`

* create `src/shared/`

* create module folders:

  * session

  * subject

  * comparable

  * pricing

  * confidence

  * review

  * output

  * audit

  * llm

* create shared folders:

  * types

  * utils

  * config

### **Deliverables**

* stable repo layout

* empty module skeleton ready for implementation

### **Acceptance Criteria**

* folder layout matches architecture decisions

* no major ambiguity about where new code belongs

---

## **Task Group 3 — Database and Prisma Setup**

### **Goal**

Establish the primary persistence foundation.

### **Tasks**

* install Prisma

* initialize Prisma

* configure Postgres connection

* create first `schema.prisma`

* define initial models for:

  * PricingSession

  * SubjectPropertySnapshot

  * AuditEvent

* run first migration

* verify DB tables created

### **Deliverables**

* connected Postgres database

* initial migration checked in

* Prisma client generation working

### **Acceptance Criteria**

* migration runs successfully

* Prisma client can read/write initial entities

---

## **Task Group 4 — Zod and Domain Schema Foundation**

### **Goal**

Create runtime validation layer aligned with domain-first design.

### **Tasks**

* install Zod

* define initial Zod schemas for:

  * PricingSession

  * SubjectProperty input

  * SubjectProperty snapshot

  * AuditEvent payload

* define shared enums/constants where needed

* ensure schemas map cleanly to TypeScript types

### **Deliverables**

* canonical validation layer started

* first reusable domain contracts

### **Acceptance Criteria**

* invalid payloads fail validation

* schemas infer usable TypeScript types

---

## **Task Group 5 — Session Module Skeleton**

### **Goal**

Create the first orchestration-aware module.

### **Tasks**

* create `session.types.ts`

* create `session.schema.ts`

* create `session.service.ts`

* define minimal session states

* implement `createSession`

* implement `getSessionById`

* implement basic session status persistence

* emit first audit event on session creation

### **Deliverables**

* functioning session creation flow

* first domain service implemented

### **Acceptance Criteria**

* session can be created in DB

* session status stored correctly

* audit event written on creation

---

## **Task Group 6 — Subject Module Skeleton**

### **Goal**

Create the first complete domain entity flow.

### **Tasks**

* create `subject.types.ts`

* create `subject.schema.ts`

* create `subject.service.ts`

* implement subject property input validation

* implement subject property create/update behavior

* implement required field checks

* implement subject snapshot persistence

* link subject to session

### **Deliverables**

* working subject property module

* subject data can be saved and retrieved

### **Acceptance Criteria**

* valid subject payload persists

* invalid payload is rejected

* subject record links correctly to session

---

## **Task Group 7 — Audit Module Skeleton**

### **Goal**

Create structured audit logging from day one.

### **Tasks**

* create `audit.types.ts`

* create `audit.schema.ts`

* create `audit.service.ts`

* define core audit event types

* implement generic `recordAuditEvent`

* record events for:

  * session created

  * subject created

  * subject updated

### **Deliverables**

* reusable audit recording mechanism

### **Acceptance Criteria**

* audit entries are written consistently

* event payload includes actor, session ID, timestamp, and event type

---

## **Task Group 8 — Testing Foundation**

### **Goal**

Ensure the project is test-ready before more logic is added.

### **Tasks**

* install and configure Vitest

* create test setup file if needed

* add tests for:

  * session creation

  * subject validation

  * subject persistence

  * audit event creation

* add at least one negative validation test

### **Deliverables**

* baseline automated test suite

* first trust-critical tests in place

### **Acceptance Criteria**

* `pnpm test` runs

* all initial tests pass

* tests fail correctly for invalid input cases

---

## **Task Group 9 — Minimal Internal API Surface**

### **Goal**

Create the thinnest usable interface for working with initial modules.

### **Tasks**

* create minimal API routes or server actions for:

  * create session

  * create/update subject property

  * fetch session with subject

* validate inbound payloads through Zod

* return structured responses

### **Deliverables**

* minimal functional backend interface

* app can begin to support UI work later

### **Acceptance Criteria**

* endpoints execute successfully

* validation errors are returned predictably

* no business logic lives directly in route handlers

---

## **Task Group 10 — Minimal Working Screen (Optional in Sprint 1\)**

### **Goal**

Create one simple developer-facing page to prove end-to-end flow.

### **Tasks**

* add a basic page or internal form

* create a session

* enter subject property fields

* save to DB

* display saved result

### **Deliverables**

* basic proof that foundation works end-to-end

### **Acceptance Criteria**

* subject workflow functions through UI

* no advanced styling required

### **Note**

This is optional if backend/domain work consumes full sprint capacity.

---

## **Recommended File Creation Order**

Create files in this order:

1. `prisma/schema.prisma`

2. `src/modules/session/session.types.ts`

3. `src/modules/session/session.schema.ts`

4. `src/modules/session/session.service.ts`

5. `src/modules/subject/subject.types.ts`

6. `src/modules/subject/subject.schema.ts`

7. `src/modules/subject/subject.service.ts`

8. `src/modules/audit/audit.types.ts`

9. `src/modules/audit/audit.schema.ts`

10. `src/modules/audit/audit.service.ts`

11. tests for each module

12. minimal route handlers

This order follows dependency flow.

---

## **Suggested Sprint Deliverables Checklist**

* Next.js app initialized

* pnpm configured

* Tailwind installed

* Prisma installed and connected

* Postgres running

* first migration created

* session model defined

* subject model defined

* audit model defined

* Zod schemas created

* session service implemented

* subject service implemented

* audit service implemented

* test runner configured

* first tests passing

* minimal API path working

---

## **Risks in Sprint 1**

### **1\. Starting UI too early**

This may create shallow velocity but weak architecture.

### **2\. Over-modeling every future entity immediately**

Focus on session, subject, and audit first.

### **3\. Skipping validation setup**

This creates downstream rework.

### **4\. Deferring audit logging**

This weakens the product’s trust foundation.

### **5\. Mixing Prisma logic with route logic**

Keep the service boundary clean from day one.

---

## **De-Scoping Options if Sprint Gets Heavy**

If needed, defer:

* optional UI page

* advanced enum coverage

* extra convenience utilities

* non-critical metadata fields

* auth integration beyond placeholder support

Do **not** defer:

* validation

* Prisma setup

* session entity

* subject entity

* audit entity

* tests

---

## **Recommended End-of-Sprint Review**

At the end of Sprint 1, review:

* does the repo structure still feel clean?

* are schemas clear and reusable?

* are services separated from routes?

* does audit logging already feel useful?

* does session → subject flow feel deterministic?

* are tests easy to extend?

If the answer is yes, Sprint 2 can move into:

* comparable module

* comp normalization

* comp filtering

* initial comp scoring groundwork

---

## **Summary**

Sprint 1 establishes the system foundation by building:

* the project shell

* the persistence foundation

* the first domain modules

* the validation layer

* the first audit trail

* the first real test coverage

This is the correct starting point for a trustworthy decision-support product.

