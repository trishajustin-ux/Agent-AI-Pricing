# **BUILD**

## **MVP Implementation Plan**

### **Purpose**

This document defines the structured execution plan for building the MVP of Agent Pricing Intelligence.

It translates:

* product vision

* domain design

* FSM governance

* architectural decisions

into a **clear, staged implementation sequence**.

This plan is intended to:

* reduce build ambiguity

* maintain system coherence

* enforce dependency order

* prevent premature complexity

* guide solo-founder or small-team execution

---

# **MVP Implementation Philosophy**

The MVP must be built:

* domain-first

* workflow-safe

* deterministic-first

* confidence-aware

* LLM-last

This is NOT:

* UI-first

* prompt-first

* AI-first

* growth-hack-first

It is:

👉 **decision-system-first**

---

# **High-Level Build Phases**

The MVP will be built in the following macro phases:

1️⃣ Foundation Setup  
 2️⃣ Core Domain Modeling  
 3️⃣ Pricing Intelligence Engine  
 4️⃣ Confidence Engine  
 5️⃣ FSM Workflow Enforcement  
 6️⃣ Review & Governance Layer  
 7️⃣ Output Generation Layer  
 8️⃣ LLM Integration Layer  
 9️⃣ Pilot Hardening

Each phase has:

* goals

* deliverables

* completion criteria

---

# **Phase 1 — Foundation Setup**

### **Goals**

Establish technical foundation for:

* structured development

* deterministic workflow support

* testing discipline

* domain-first architecture

### **Tasks**

* initialize Next.js \+ TypeScript project

* configure pnpm

* configure Tailwind

* install Prisma

* set up PostgreSQL connection

* create base folder/module structure

* enable TypeScript strict mode

* install Zod

* install Vitest

* create base lint \+ formatting config

* create environment variable structure

### **Deliverables**

* runnable dev environment

* database connection working

* empty modular architecture scaffold

* test runner operational

### **Completion Criteria**

* project builds successfully

* test suite runs

* database migration runs

* repo structure matches architecture doc

---

# **Phase 2 — Core Domain Modeling**

### **Goals**

Establish canonical structured entities.

### **Implement**

* PricingSession

* SubjectPropertySnapshot

* ComparableProperty

* ComparableSetSnapshot

* RecommendationVersion

* ConfidenceAssessment

* ReviewArtifact

* SellerOutputArtifact

* AuditEvent

### **Tasks**

* define Prisma schema

* define Zod schemas

* define TypeScript domain types

* implement persistence services

* create validation tests

### **Deliverables**

* fully defined domain model layer

* validated schema tests

* version-safe persistence patterns

### **Completion Criteria**

* domain entities persist correctly

* validation rules enforced

* schema migrations stable

---

# **Phase 3 — Comparable Intelligence Engine**

### **Goals**

Implement deterministic comp processing.

### **Implement**

* comp normalization

* comp filtering

* similarity scoring

* tier classification

* comp approval snapshot

### **Deliverables**

* ranked comparable set

* comp quality signals

* comp approval workflow

### **Completion Criteria**

* comp ranking deterministic

* comp snapshot immutable

* comp scoring tests passing

---

# **Phase 4 — Pricing Recommendation Engine**

### **Goals**

Generate structured pricing ranges.

### **Implement**

* conservative range logic

* probable range logic

* stretch range logic

* strategy classification

* recommendation versioning

### **Completion Criteria**

* range coherence guaranteed

* recommendation versioning works

* pricing logic unit tested

---

# **Phase 5 — Confidence Engine**

### **Goals**

Translate evidence quality into behavioral signal.

### **Implement**

* sufficiency scoring

* freshness scoring

* uniqueness penalty

* missing-data penalty

* confidence band classification

### **Completion Criteria**

* confidence deterministic

* low-confidence advisory trigger works

* confidence tests passing

---

# **Phase 6 — FSM Workflow Enforcement**

### **Goals**

Ensure safe progression of pricing sessions.

### **Implement**

* session lifecycle FSM

* pricing session FSM

* comp selection FSM

* confidence gating FSM

* output approval FSM

### **Completion Criteria**

* invalid transitions blocked

* FSM tests passing

* audit events linked to transitions

---

# **Phase 7 — Review & Governance Layer**

### **Goals**

Implement human-in-the-loop enforcement.

### **Implement**

* recommendation approval workflow

* override capture logic

* divergence recording

* approval artifacts

### **Completion Criteria**

* approval required for outputs

* override reason mandatory

* review audit complete

---

# **Phase 8 — Output Generation Layer**

### **Goals**

Create safe seller communication outputs.

### **Implement**

* structured output payload

* language policy validator

* confidence-aware tone mapping

* output approval workflow

### **Completion Criteria**

* seller output gated

* unsafe language blocked

* output version linked to recommendation

---

# **Phase 9 — LLM Integration Layer**

### **Goals**

Add narrative generation safely.

### **Implement**

* prompt builder

* prompt versioning

* output validation

* fallback logic

### **Completion Criteria**

* LLM never affects core decision logic

* output validator enforced

* retry/fallback implemented

---

# **Phase 10 — Pilot Hardening**

### **Goals**

Prepare for real-world usage.

### **Implement**

* performance logging

* calibration instrumentation

* usability refinement

* edge-case handling

* data migration tooling

### **Completion Criteria**

* system stable across sessions

* confidence behavior calibrated

* audit reconstruction verified

---

# **Critical Build Order Rule**

Never:

* build LLM before pricing engine

* build UI before domain model

* build outputs before confidence

* build automation before FSM

Correct sequence ensures:

👉 system integrity

---

# **MVP Success Definition**

The MVP is successful when:

* agent can run full pricing session

* recommendation is explainable

* confidence is meaningful

* override workflow works

* seller output is safe

* audit trail reconstructs session

* system degrades gracefully

---

# **Non-Goals for MVP**

Do NOT include:

* automated comp ingestion

* consumer portal

* brokerage dashboards

* predictive listing strategy models

* ML training pipelines

* large-scale analytics infra

* mobile app

* microservices

Focus on:

👉 decision intelligence core

