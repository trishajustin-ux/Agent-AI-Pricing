# **BUILD**

## **First Milestone Acceptance Criteria**

### **Purpose**

This document defines the acceptance criteria for the first major implementation milestone of Agent Pricing Intelligence.

Its purpose is to make “foundation complete” explicit and testable.

This milestone exists to confirm that the product has a stable technical and structural base before moving into:

* comparable intelligence

* pricing recommendation logic

* confidence logic

* review workflows

* LLM-assisted outputs

This milestone is focused on foundational correctness, not feature completeness.

---

## **Milestone Name**

**Milestone 1 — Foundation and First Domain Flow**

---

## **Milestone Objective**

Milestone 1 is complete when the system can support a clean, validated, auditable flow for:

1. creating a pricing session

2. creating and updating a subject property

3. persisting both correctly

4. recording audit events for those actions

5. validating inputs and rejecting invalid data

6. running baseline automated tests successfully

This milestone proves that the project is no longer just scaffolding.  
 It proves the product has its first working domain backbone.

---

## **What This Milestone Must Establish**

By the end of this milestone, the codebase must demonstrate:

* a working repo structure

* a running app environment

* a connected database

* implemented initial domain entities

* validation discipline

* service layer discipline

* audit logging foundation

* test foundation

* predictable module ownership

This milestone is not about polish.  
 It is about **structural integrity**.

---

## **In-Scope Deliverables**

Milestone 1 includes the following deliverables:

### **Project foundation**

* Next.js project initialized

* TypeScript configured

* pnpm configured

* Tailwind configured

* environment variable structure created

### **Persistence foundation**

* PostgreSQL connected

* Prisma configured

* initial migrations applied successfully

### **Domain implementation**

* `PricingSession` model implemented

* `SubjectProperty` or `SubjectPropertySnapshot` model implemented

* `AuditEvent` model implemented

### **Validation layer**

* Zod schemas for initial entities created

* validation errors handled predictably

### **Application layer**

* session service created

* subject service created

* audit service created

### **Minimal API layer**

* create session endpoint or server action

* create/update subject endpoint or server action

* fetch session \+ subject endpoint or server action

### **Testing**

* initial Vitest setup complete

* tests exist for key happy-path and failure-path cases

---

## **Out-of-Scope for This Milestone**

The following are explicitly not required for Milestone 1:

* comparable ingestion

* comp scoring

* comp approval workflows

* pricing recommendation logic

* confidence engine

* low-confidence handling

* review and override workflows

* seller-facing output generation

* LLM integration

* export or PDF generation

* advanced auth flows

* production-ready UI polish

If those are started early, they do not count toward Milestone 1 completion unless the foundation criteria are already satisfied.

---

## **Acceptance Criteria by Area**

---

## **1\. Repo and Project Structure Criteria**

### **Required**

* repo folder structure matches documented architecture

* `docs/`, `src/`, and `tests/` exist

* module folders exist under `src/modules/`

* shared folders exist under `src/shared/`

### **Acceptance Standard**

A new contributor should be able to inspect the repo and immediately understand:

* where docs live

* where services live

* where schemas live

* where tests live

### **Fail Conditions**

* unclear folder ownership

* major logic stored in random files

* routes and services mixed without boundary

* architecture-doc structure not reflected in repo

---

## **2\. Local Development Environment Criteria**

### **Required**

* project installs successfully with pnpm

* local dev server starts successfully

* TypeScript compiles without unresolved structural issues

* environment variables are documented in `.env.example`

### **Acceptance Standard**

A clean local setup should be possible without manual guesswork.

### **Fail Conditions**

* setup depends on undocumented steps

* app does not start consistently

* missing environment variable definitions

* TS config too loose or broken

---

## **3\. Database and Prisma Criteria**

### **Required**

* Postgres connection working

* Prisma configured and generating client

* initial migration created and applied

* initial tables exist for session, subject, and audit entities

### **Acceptance Standard**

The database layer must support real persistence, not mocked-only logic.

### **Fail Conditions**

* migration fails

* schema not aligned with initial domain intent

* Prisma setup incomplete

* entities only exist in memory, not persistently

---

## **4\. Session Domain Criteria**

### **Required**

* session model exists

* session types and validation exist

* session service can create a session

* session service can fetch a session by ID

* session has a valid initial status

* session creation emits an audit event

### **Acceptance Standard**

The product can create a real pricing session as a first-class persisted artifact.

### **Example Passing Behaviors**

* valid session create request persists to DB

* created session receives expected initial state

* audit record stored for session creation

### **Fail Conditions**

* session exists only as UI state

* no explicit status stored

* no audit event emitted

* invalid session payloads are silently accepted

---

## **5\. Subject Property Domain Criteria**

### **Required**

* subject property schema exists

* required field validation exists

* subject service can create subject data for a session

* subject service can update subject data

* subject data is linked to the correct session

* invalid payloads are rejected

### **Acceptance Standard**

A valid subject property flow exists end-to-end.

### **Example Passing Behaviors**

* user submits subject property input

* payload validated with Zod

* record saved to DB

* session linkage preserved

* update path works deterministically

### **Fail Conditions**

* subject data saved without validation

* session linkage missing or inconsistent

* update overwrites fields unpredictably

* invalid values persist successfully

---

## **6\. Audit Logging Criteria**

### **Required**

* audit event model exists

* audit service exists

* session creation emits audit event

* subject creation emits audit event

* subject update emits audit event

### **Acceptance Standard**

The system already shows traceability discipline from milestone one.

### **Required Audit Fields**

* event type

* timestamp

* actor or system source

* session ID

* payload or metadata sufficient for reconstruction

### **Fail Conditions**

* business actions occur with no audit record

* audit payloads too vague to be useful

* audit service not reusable

* timestamps or event names inconsistent

---

## **7\. Validation Layer Criteria**

### **Required**

* Zod schemas exist for initial entities

* schemas are used in real code paths

* validation failures produce structured error handling

* TypeScript types align with schema intent

### **Acceptance Standard**

Validation is not just declared — it is enforced.

### **Fail Conditions**

* schemas exist but are not used

* routes trust raw request bodies directly

* invalid data reaches persistence layer

* domain types and schemas contradict each other

---

## **8\. Service Layer Discipline Criteria**

### **Required**

* session logic lives in session service

* subject logic lives in subject service

* audit logic lives in audit service

* route handlers or server actions are thin

* persistence access is not mixed directly into UI code

### **Acceptance Standard**

The codebase already reflects modular monolith discipline.

### **Fail Conditions**

* route files contain business logic

* UI components write directly to DB

* services are bypassed

* logic duplicated across routes and services

---

## **9\. Minimal API / Action Layer Criteria**

### **Required**

At minimum, the system must support working interfaces for:

* create session

* create subject

* update subject

* fetch session with subject context

### **Acceptance Standard**

The foundation is usable through a minimal interface, even if UI is basic.

### **Fail Conditions**

* no callable entry points exist

* actions are incomplete or inconsistent

* error handling is missing

* response contracts are unstable

---

## **10\. Testing Criteria**

### **Required**

Automated tests must exist for:

* session creation happy path

* subject validation happy path

* subject validation failure path

* subject persistence

* audit event generation for key actions

### **Acceptance Standard**

`pnpm test` should pass and demonstrate real system protection.

### **Strongly Preferred**

* one negative test for invalid session state or invalid subject payload

* one test proving audit event write occurs

### **Fail Conditions**

* no tests

* tests only cover trivial utilities

* tests pass but do not validate real domain behavior

* critical validation paths untested

---

## **11\. Code Quality Criteria**

### **Required**

* canonical naming standards followed

* TypeScript strict mode respected

* no large ambiguous “misc” files

* no dead prototype code in core modules

* module files named consistently

### **Acceptance Standard**

The codebase should already feel organized enough to scale into Sprint 2\.

### **Fail Conditions**

* file naming drift

* type looseness in domain flows

* random helper dumping grounds

* inconsistent module conventions

---

## **12\. Documentation Alignment Criteria**

### **Required**

* implemented code roughly aligns with:

  * build plan

  * architecture docs

  * domain docs

  * naming standards

### **Acceptance Standard**

The repo is no longer drifting away from the documentation foundation.

### **Fail Conditions**

* code naming contradicts docs

* architecture boundaries ignored

* undocumented implementation shortcuts in core workflow code

---

## **Milestone Demo Scenario**

Milestone 1 should be demoable through a simple scenario:

1. create a new pricing session

2. save a subject property to that session

3. update one or more subject property fields

4. retrieve the session and subject data

5. inspect stored audit events showing those actions

6. run tests and confirm pass

If this scenario works cleanly, the milestone is likely complete.

---

## **Milestone Exit Checklist**

Use this checklist before declaring Milestone 1 complete:

* project boots locally

* database connected

* Prisma migration works

* session entity implemented

* subject entity implemented

* audit event entity implemented

* Zod validation active in real code paths

* session service implemented

* subject service implemented

* audit service implemented

* minimal create/fetch/update paths work

* audit events written for key actions

* baseline tests passing

* repo structure clean and stable

All boxes should be checked.

---

## **Milestone Failure Indicators**

Do not move to Milestone 2 if any of the following are true:

* validation is mostly theoretical

* audit logging is missing or weak

* services and routes are already tangled

* subject/session persistence is fragile

* tests are missing

* naming conventions are drifting

* DB schema is unstable or unclear

These issues will compound badly when comp logic begins.

---

## **What Unlocks After Milestone 1**

Once Milestone 1 is complete, the next safe build target becomes:

**Milestone 2 — Comparable Ingestion and Comp Selection Foundation**

That work will include:

* comparable entity modeling

* normalization

* filtering

* scoring groundwork

* comp approval flow

Milestone 1 must be stable first.

---

## **Summary**

Milestone 1 is complete when the system proves it can support a clean, validated, auditable first domain workflow centered on:

* sessions

* subject properties

* audit events

This milestone is the foundation that all pricing intelligence will depend on.

