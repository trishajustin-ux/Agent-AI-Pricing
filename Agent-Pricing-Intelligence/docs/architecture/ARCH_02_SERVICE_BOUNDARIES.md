# **ARCHITECTURE**

## **Service Boundaries**

### **Purpose**

This document defines the logical service and module boundaries for the MVP of Agent Pricing Intelligence.

Its purpose is to clarify:

* which responsibilities should be isolated

* which concerns should remain grouped

* what should be implemented as internal modules vs separate services

* how to avoid both under-structured and over-engineered implementation

* where future extraction points may exist as the product matures

For MVP, the goal is not distributed systems complexity.  
 The goal is clean ownership, clear interfaces, and maintainable evolution.

---

### **Architectural Position**

The MVP should be built as a **modular monolith**.

This means:

* one deployable backend application

* one primary database

* clearly separated internal modules

* stable contracts between modules

* no premature microservice decomposition

This approach is preferred because it:

* reduces operational overhead

* improves development speed

* keeps debugging simpler

* makes stateful workflow coordination easier

* preserves the option to extract services later if warranted

The product does not yet need independent infrastructure for each subsystem.  
 It does need strong conceptual boundaries.

---

### **Boundary Design Principles**

#### **1\. Separate by ownership of business logic**

Modules should be split based on what logic they own, not on UI screens.

#### **2\. Keep workflow orchestration centralized**

State transitions should not be scattered across many unrelated modules.

#### **3\. Separate deterministic decision logic from narrative generation**

The LLM should not be embedded inside core pricing or confidence logic.

#### **4\. Preserve auditability at module boundaries**

Each major module should emit meaningful events or state changes.

#### **5\. Optimize for coding speed now, extraction later**

The MVP should be easy to build, test, and reason about.

---

### **Recommended MVP Module Boundaries**

The system should be organized into the following internal modules.

---

## **1\. Session Management Module**

### **Responsibility**

Own the lifecycle of a pricing session.

### **Owns**

* session creation

* session status

* FSM transition enforcement

* workflow gating

* session archival

* session-level metadata

### **Does Not Own**

* comp scoring details

* pricing calculations

* seller narrative generation

### **Why it should exist**

The product is stateful.  
 A dedicated session module keeps workflow control explicit and prevents invalid state transitions from leaking across the system.

---

## **2\. Subject Property Module**

### **Responsibility**

Own subject property intake, validation, versioning, and storage.

### **Owns**

* subject property schema

* required field validation

* field normalization

* snapshot locking rules

* subject version history

### **Does Not Own**

* comp ranking

* pricing output generation

* confidence assignment

### **Why it should exist**

The subject property is a central domain entity and must remain stable and auditable once downstream logic begins.

---

## **3\. Comparable Module**

### **Responsibility**

Own comparable ingestion, normalization, filtering, scoring, and approval state.

### **Owns**

* comparable schema

* raw comp ingestion

* field normalization

* hard-rule filtering

* similarity scoring

* outlier detection

* comp tiering

* comp approval state

### **Does Not Own**

* final pricing band generation

* seller-facing narrative generation

### **Why it should exist**

Comparable logic is core to product credibility and should not be spread across multiple subsystems.

---

## **4\. Pricing Module**

### **Responsibility**

Own structured pricing recommendation generation.

### **Owns**

* pricing band computation

* strategy type selection

* key recommendation drivers

* risk framing fields

* recommendation versioning

### **Does Not Own**

* comp ingestion

* confidence scoring

* seller-facing communications

### **Why it should exist**

Pricing is a distinct domain concern and should be testable independently from comp selection and narrative logic.

---

## **5\. Confidence Module**

### **Responsibility**

Own recommendation confidence computation and downstream behavior flags.

### **Owns**

* freshness scoring

* sufficiency scoring

* similarity quality scoring

* penalties

* confidence band assignment

* advisory mode flags

* block recommendations

### **Does Not Own**

* pricing band generation

* agent output approval

* seller output wording

### **Why it should exist**

Confidence is a governance layer and should remain isolated from recommendation generation so it can independently challenge weak outputs.

---

## **6\. Review and Override Module**

### **Responsibility**

Own agent review workflows, override capture, and approval status.

### **Owns**

* review lifecycle state

* override logging

* reason capture

* final approval

* recommendation divergence records

* seller-output approval flags

### **Does Not Own**

* initial recommendation generation

* comp scoring internals

* narrative drafting logic

### **Why it should exist**

Human review is central to trust and should not be treated as a thin UI action.

---

## **7\. Output Generation Module**

### **Responsibility**

Own the creation of agent-facing and seller-facing artifacts from approved system state.

### **Owns**

* internal summary composition

* seller narrative drafting

* language policy enforcement

* disclaimer inclusion

* export preparation

* output version records

### **Does Not Own**

* core pricing truth

* session state gating

* confidence calculation

### **Why it should exist**

Outputs should be downstream projections of structured state, not places where core logic gets re-invented.

---

## **8\. Audit and Events Module**

### **Responsibility**

Own event recording and reconstruction support across the system.

### **Owns**

* event schema

* state-change logging

* recommendation version events

* override events

* approval events

* export events

### **Does Not Own**

* business decisions themselves

### **Why it should exist**

Auditability is a first-class product requirement. Centralizing event capture simplifies trust and debugging.

---

## **9\. LLM Integration Module**

### **Responsibility**

Own all model-assisted text generation and summarization tasks.

### **Owns**

* prompt construction from structured state

* output drafting

* explanation summarization

* language transformations

* response validation hooks

### **Does Not Own**

* approval decisions

* pricing math

* similarity scoring

* confidence scoring

* workflow transitions

### **Why it should exist**

This creates a hard boundary between deterministic system logic and generative assistance.

---

## **10\. Persistence Module**

### **Responsibility**

Own database access patterns, transactional consistency, and entity storage.

### **Owns**

* repositories or data access layer

* persistence contracts

* entity snapshot writes

* version storage

* query interfaces

### **Does Not Own**

* business rules

* pricing logic

* text generation logic

### **Why it should exist**

Keeping persistence separate reduces business logic leakage into database code.

---

### **Recommended MVP Deployment Shape**

For MVP:

* one frontend application

* one backend application

* one primary relational database

* one LLM provider integration

* one file/document storage layer if needed for exports

This is sufficient.

No separate deployed scoring service, no separate LLM microservice, and no separate event pipeline are required initially.

---

### **What Should Stay Together in MVP**

To avoid premature complexity, the following should remain inside the same backend application:

* session management

* subject module

* comparable module

* pricing module

* confidence module

* review module

* output module

* audit module

These should be **internally separated by code boundaries**, not deployed independently.

---

### **What Must Be Hard-Bounded Even in MVP**

Even though the backend remains a modular monolith, the following boundaries must be explicit:

#### **Deterministic pricing logic vs LLM generation**

Never allow narrative generation code to calculate pricing truths.

#### **Confidence logic vs output wording**

The output generator consumes confidence state; it does not invent it.

#### **Review approval vs recommendation generation**

Approval must remain a distinct step and distinct persisted state.

#### **Persistence vs business rules**

Repositories should store and retrieve state, not decide product logic.

These boundaries are crucial.

---

### **Suggested Internal Package / Folder Boundaries**

A good backend structure may look like:

src/  
 application/  
   session/  
   review/  
   output/  
 domain/  
   subject/  
   comparable/  
   pricing/  
   confidence/  
 infrastructure/  
   persistence/  
   llm/  
   events/  
 interfaces/  
   api/  
   jobs/

---

### **Cross-Module Interaction Rules**

To prevent coupling problems, use the following rules.

#### **1\. Session module orchestrates, not computes**

It calls into other modules but should not own their core algorithms.

#### **2\. Pricing module depends on approved subject \+ comp state**

It should not pull raw, unapproved comps directly.

#### **3\. Confidence module evaluates recommendation state, not raw candidate chaos**

It should operate on the approved evidence snapshot.

#### **4\. Output module only works from approved structured inputs**

It should never inspect raw form state and invent final messaging from scratch.

#### **5\. Review module can trigger recalculation but should not own calculation logic**

Overrides may cause reruns, but rerun logic belongs to pricing/confidence workflows.

---

### **Future Extraction Points**

If the product grows, the most likely future extraction candidates are:

#### **1\. LLM Integration Module**

If prompts, generation volume, or provider orchestration grow significantly.

#### **2\. Comparable Intelligence Module**

If comp scoring becomes sufficiently complex or reused across multiple workflows.

#### **3\. Output Generation Module**

If document generation becomes its own substantial subsystem.

#### **4\. Analytics / Calibration Module**

If recommendation backtesting and performance measurement become a core product layer.

These are future possibilities, not MVP requirements.

---

### **Anti-Patterns to Avoid**

Do not:

* split into microservices before real usage pressure exists

* let the frontend own pricing workflow state

* let prompt logic define recommendation truth

* mix database writes directly into UI handlers without application boundaries

* put approval logic inside presentation components

* hide recommendation recalculation behind uncontrolled side effects

These patterns create fast technical debt in stateful systems.

---

### **Testing Implications**

These module boundaries support cleaner testing:

* subject validation tests

* comp scoring tests

* pricing engine tests

* confidence engine tests

* review workflow tests

* output policy tests

* orchestrator state transition tests

A modular monolith makes these much easier than distributed services.

---

### **Summary**

For MVP, Agent Pricing Intelligence should be built as a **modular monolith with strict internal service boundaries**.

The product should separate:

* session orchestration

* subject intake

* comparable intelligence

* pricing logic

* confidence logic

* review and override logic

* output generation

* audit logging

* LLM assistance

* persistence

This creates a system that is:

* faster to build

* easier to test

* easier to debug

* easier to trust

* easier to evolve

