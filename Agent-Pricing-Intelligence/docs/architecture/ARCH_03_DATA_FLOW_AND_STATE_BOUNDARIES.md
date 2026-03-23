# **ARCHITECTURE**

## **Data Flow and State Boundaries**

### **Purpose**

This document defines how data moves through Agent Pricing Intelligence and where key state boundaries exist across the pricing session lifecycle.

Its purpose is to ensure that:

* workflow progression is explicit

* mutable vs locked state is clearly defined

* recommendation reproducibility is preserved

* recalculation triggers are deterministic

* versioning rules are understood before implementation

* auditability is built into system flow from the beginning

This document should guide both backend workflow implementation and frontend interaction design.

---

### **Architectural Principle**

The system is not a free-form workspace.  
 It is a **stateful decision-support workflow**.

That means data must move through controlled stages:

* intake

* validation

* approval

* recommendation

* confidence evaluation

* review

* output generation

* archival

At each stage, the system must know:

* what data is editable

* what data is frozen

* what downstream artifacts depend on it

* whether a change requires recalculation

* whether a new version must be created

---

### **High-Level Data Flow**

The core data flow of the MVP is:

1. Session created

2. Subject property data entered

3. Subject property validated

4. Candidate comps loaded

5. Candidate comps normalized

6. Candidate comps filtered and scored

7. Agent reviews and approves comp set

8. Adjustment reasoning generated

9. Pricing recommendation generated

10. Confidence assessment generated

11. Agent reviews recommendation and may override

12. Seller-facing output drafted

13. Agent approves seller-facing output

14. Session archived

This sequence must be controlled by the Session Orchestrator.

---

## **Core State Categories**

The system should recognize five major categories of state.

### **1\. Draft Input State**

Data is still being entered or edited.

Examples:

* subject property form values

* raw candidate comp set

* agent notes during intake

This state is mutable.

---

### **2\. Validated Working State**

Data is structurally usable but not yet approved for recommendation generation.

Examples:

* validated subject profile

* normalized comp candidates

* scored but unapproved comp list

This state is still revisable, but changes may invalidate downstream work.

---

### **3\. Approved Evidence State**

The system has an approved evidence snapshot suitable for pricing logic.

Examples:

* approved subject property snapshot

* approved comp set snapshot

* reviewed adjustment basis

This state should be locked for the current recommendation version.

---

### **4\. Generated Decision State**

The system has created decision artifacts based on approved evidence.

Examples:

* pricing recommendation

* confidence assessment

* internal pricing summary

This state must be versioned if regenerated.

---

### **5\. Approved Output State**

Client-facing or final-use outputs are approved and locked.

Examples:

* final approved recommendation

* approved seller-facing narrative

* exported artifacts

This state should be immutable except through explicit revision workflows.

---

## **Data Flow by Stage**

### **Stage 1 — Session Creation**

#### **Inputs**

* agent creates a new pricing session

* optional address or property identifier entered

#### **Created State**

* `PricingSession`

* initial audit event

* session status \= `SESSION_CREATED`

#### **Mutability**

* session metadata editable

* no downstream artifacts exist yet

#### **Lock Rule**

* none yet

---

### **Stage 2 — Subject Property Intake**

#### **Inputs**

* property characteristics

* condition notes

* renovation notes

* micro-location notes

* seller objective context

#### **Created / Updated State**

* `SubjectProperty` draft record

#### **Mutability**

* fully editable during intake

#### **Validation Boundary**

Before moving forward, subject property must satisfy required field rules.

#### **Lock Rule**

Once comp scoring begins, a **subject snapshot** should be created for the current recommendation cycle.

---

### **Stage 3 — Comparable Candidate Ingestion**

#### **Inputs**

* manual comp entries

* imported comp records

* source metadata

#### **Created / Updated State**

* raw comparable records

* normalized comparable records

* comp ingestion audit events

#### **Mutability**

* candidate pool can be refreshed or expanded until comp approval

#### **Lock Rule**

No comp should be treated as approved evidence before review.

---

### **Stage 4 — Comparable Filtering and Scoring**

#### **Inputs**

* validated subject snapshot

* normalized comp candidates

* market-specific rule configuration

#### **Created / Updated State**

* filtered comp candidates

* similarity scores

* outlier flags

* ranked comp tiers

#### **Mutability**

* scored comp results may be regenerated if subject profile or comp pool changes

#### **Recalculation Rule**

Any material change to:

* subject core attributes

* comp candidate set

* filter parameters

must invalidate the previous scoring result.

#### **Lock Rule**

Scored results are not locked until agent approval of comp set.

---

### **Stage 5 — Comparable Review and Approval**

#### **Inputs**

* ranked comp list

* inclusion/exclusion explanations

* agent comp decisions

#### **Created / Updated State**

* approved comp set snapshot

* excluded comp log

* agent review notes

#### **Mutability**

* editable until agent approval

* after approval, current comp set becomes evidence-locked

#### **Lock Rule**

Once approved, the comp set must be snapshotted as the official evidence base for the current recommendation version.

#### **Versioning Rule**

If the approved comp set changes after recommendation generation, the recommendation and confidence outputs must be invalidated and regenerated as a new version.

---

### **Stage 6 — Adjustment Reasoning Generation**

#### **Inputs**

* subject property snapshot

* approved comp set snapshot

#### **Created / Updated State**

* structured adjustment summary

* key differences by comp

* pricing-relevant driver lists

#### **Mutability**

* generated reasoning may be regenerated if evidence base changes

#### **Lock Rule**

Adjustment reasoning is tied to the evidence snapshot and should not drift independently.

#### **Versioning Rule**

New evidence snapshot \= new adjustment reasoning version.

---

### **Stage 7 — Pricing Recommendation Generation**

#### **Inputs**

* subject snapshot

* approved comp snapshot

* adjustment reasoning snapshot

#### **Created / Updated State**

* `PricingRecommendation` version

* pricing bands

* strategy framing

* risk indicators

#### **Mutability**

* recommendation is mutable only through explicit review/regeneration workflow

* direct silent mutation is not allowed

#### **Lock Rule**

Generated recommendation becomes version-locked once created.

#### **Versioning Rule**

Any material change to:

* approved comp set

* subject snapshot

* adjustment assumptions

* pricing strategy logic inputs

must create a new recommendation version rather than overwriting the existing one.

---

### **Stage 8 — Confidence Assessment Generation**

#### **Inputs**

* approved comp snapshot

* pricing recommendation version

* evidence quality metrics

* penalty signals

#### **Created / Updated State**

* `ConfidenceAssessment` version

* downstream behavior flags

* confidence rationale

#### **Mutability**

* confidence is mutable only through regeneration

* direct editing should be disallowed except for agent commentary fields

#### **Lock Rule**

Confidence must be tied to a specific recommendation version.

#### **Versioning Rule**

Any material recommendation or evidence change must invalidate prior confidence and generate a new confidence version.

---

### **Stage 9 — Agent Review and Override**

#### **Inputs**

* recommendation version

* confidence version

* approved comp snapshot

* seller output eligibility state

#### **Created / Updated State**

* `AgentReview`

* override metadata

* approval state

* divergence records

#### **Mutability**

* review record remains mutable while review is in progress

* once final approval is granted, review artifact becomes locked

#### **Recalculation Rule**

If the agent changes:

* comp set

* core assumptions

* pricing bands materially

the system should either:

* regenerate downstream artifacts

* or explicitly mark the final output as agent-adjusted against the existing system baseline

This behavior must be consistent and policy-driven.

---

### **Stage 10 — Seller Output Drafting**

#### **Inputs**

* approved or review-ready recommendation version

* associated confidence version

* override state

* trust policy constraints

#### **Created / Updated State**

* agent-facing summary draft

* seller-facing narrative draft

* output compliance flags

#### **Mutability**

* output drafts may be regenerated before approval

* output must not mutate silently after approval

#### **Lock Rule**

Seller-facing drafts remain draft-state until explicit agent approval.

#### **Versioning Rule**

If recommendation or confidence changes, seller-facing output must be regenerated as a new draft version.

---

### **Stage 11 — Seller Output Approval and Export**

#### **Inputs**

* approved seller-facing draft

* final review status

#### **Created / Updated State**

* approved output snapshot

* export metadata

* final approval audit event

#### **Mutability**

* approved output must be immutable

* any later change requires new version / revised output path

#### **Lock Rule**

Exported artifacts must always reference the exact approved recommendation and confidence versions used to generate them.

---

### **Stage 12 — Session Archival**

#### **Inputs**

* finalized session artifacts

* final approval states

* exported outputs if any

#### **Created / Updated State**

* archived session snapshot

* full audit trail

* calibration-ready historical record

#### **Mutability**

* archived sessions should be read-only except for optional post-outcome fields such as actual list price or sale result

---

## **State Locking Rules**

The following locking rules are essential.

### **Subject Property Lock**

Once comp scoring begins, the current subject profile must be snapshotted.  
 Further edits should either:

* be disallowed until review reset

* or trigger a new working version

### **Approved Comp Lock**

Once the comp set is approved, it becomes the evidence base for downstream calculations.

### **Recommendation Lock**

A recommendation version must never be silently overwritten after generation.

### **Confidence Lock**

Confidence must remain attached to the recommendation version it evaluated.

### **Output Lock**

Approved seller-facing output must never mutate after approval.

These locks are essential for auditability and debugging.

---

## **Recalculation Triggers**

The following changes must trigger recalculation.

### **Must trigger comp rescoring**

* living area change

* property type change

* submarket change

* major condition reinterpretation

* candidate comp pool change

* filtering parameter change

### **Must trigger recommendation regeneration**

* approved comp set changed

* adjustment assumptions changed

* material subject snapshot changed

### **Must trigger confidence regeneration**

* recommendation regenerated

* comp evidence changed

* missing-data state changed materially

* override divergence changed significantly

### **Must trigger output regeneration**

* recommendation version changed

* confidence version changed

* seller narrative policy flags changed

* material override applied after draft generation

---

## **Versioning Rules**

The system should version at least the following:

* subject property snapshot

* approved comp snapshot

* pricing recommendation

* confidence assessment

* seller-facing output artifact

Not every keystroke needs a version.  
 Versioning should occur at **meaningful decision boundaries**.

Recommended model:

* Draft working state can mutate

* Approved evidence states create snapshots

* Generated outputs create versioned artifacts

* Final approvals lock versions

---

## **Invalid State Prevention Rules**

The system must prevent these invalid situations:

* seller output generated before confidence exists

* recommendation generated from unapproved comp set

* confidence attached to the wrong recommendation version

* approval granted for a stale output draft

* agent edits approved output without creating a revision

* archived session re-entering draft state without explicit reopen workflow

These guards belong in the Session Orchestrator and application layer.

---

## **Audit Requirements by Boundary**

Each major boundary should emit an audit event.

### **Required audit events**

* session created

* subject validated

* comp candidates loaded

* comp set scored

* comp set approved

* recommendation generated

* confidence generated

* override applied

* output drafted

* output approved

* output exported

* session archived

Each event should reference:

* session ID

* actor

* timestamp

* source version(s)

* resulting state

---

## **Frontend Implications**

The UI should reflect state boundaries clearly.

Examples:

* editable forms during intake

* read-only approved evidence snapshot after comp approval

* visible “out of date” warning when upstream changes invalidate downstream artifacts

* approval banners before seller output use

* regeneration prompts when version conflicts occur

The UI should not hide state invalidation from the agent.

---

## **Backend Implications**

The backend must enforce:

* state transitions

* snapshot creation

* recalculation invalidation

* version linkage

* approval gating

* audit writes

These must not rely solely on frontend discipline.

---

## **MVP Simplicity Guidance**

For MVP, keep the following simple:

* one active recommendation version at a time per session, plus historical versions

* one active confidence version tied to current recommendation

* clear invalidation rather than complex branching version graphs

* explicit regenerate actions instead of hidden background recalculations

This keeps the workflow understandable and testable.

---

### **Summary**

Agent Pricing Intelligence is a controlled decision workflow, not a loose document editor.

Its architecture depends on clear distinctions between:

* editable draft data

* approved evidence snapshots

* versioned recommendations

* versioned confidence assessments

* locked outputs

These boundaries are what make the system:

* reproducible

* trustworthy

* auditable

* safe to build on

