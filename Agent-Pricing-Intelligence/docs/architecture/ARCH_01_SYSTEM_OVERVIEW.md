# **ARCHITECTURE**

## **System Overview**

### **Purpose**

This document defines the high-level architecture of Agent Pricing Intelligence.

Its purpose is to establish:

* the major system components

* their responsibilities

* the boundaries between deterministic logic and AI-assisted generation

* the core data flow through the pricing session lifecycle

* the trust and audit requirements that must shape implementation

This document is intended to guide MVP system design and reduce ambiguity during coding.

---

### **Architectural Goals**

The system architecture must support the following goals:

#### **1\. Trustworthy pricing support**

The system must produce structured, evidence-based pricing guidance without behaving like a black-box oracle.

#### **2\. Deterministic workflow control**

Core workflow progression must be governed by explicit state transitions and validation rules.

#### **3\. Human-in-the-loop approval**

No seller-facing output may bypass agent review and approval.

#### **4\. Confidence-aware behavior**

Confidence must drive both recommendation posture and communication tone.

#### **5\. Auditability**

Every important recommendation must be reconstructable from source inputs, approved comps, system logic, and agent actions.

#### **6\. MVP simplicity**

The architecture must be narrow enough to build efficiently while remaining extensible.

---

### **Architectural Constraints**

The MVP must assume:

* one primary workflow: pricing preparation for listing appointments

* one primary user: residential listing agent

* one market at a time

* one property class at a time

* manual or semi-manual data ingestion is acceptable

* deterministic logic should anchor core decisions

* LLM usage should be limited to explanation and narrative generation

* perfect market data availability should not be assumed

---

### **High-Level System Components**

The MVP architecture should be organized into the following core components.

---

## **1\. Session Orchestrator**

### **Purpose**

Controls the lifecycle of a pricing session.

### **Responsibilities**

* create and initialize sessions

* manage session state transitions

* enforce FSM progression rules

* prevent invalid workflow jumps

* coordinate component execution order

* persist session snapshots and status

### **Notes**

This is the system’s control layer.  
 It should be deterministic and highly auditable.

---

## **2\. Subject Property Intake Module**

### **Purpose**

Captures and validates the subject property profile.

### **Responsibilities**

* collect structured subject property data

* validate required fields

* support agent notes and context fields

* flag missing critical information

* lock subject snapshot when downstream workflows begin

### **Notes**

This module creates the central pricing context entity.

---

## **3\. Comparable Ingestion and Normalization Module**

### **Purpose**

Transforms raw comp inputs into canonical comparable records.

### **Responsibilities**

* ingest candidate comp data from manual input or import

* normalize fields into internal schema

* detect malformed or incomplete records

* assign source metadata

* prepare comp data for filtering and scoring

### **Notes**

This module is a translation layer between raw listing evidence and usable internal objects.

---

## **4\. Comparable Selection Engine**

### **Purpose**

Converts candidate comps into an approved comp set.

### **Responsibilities**

* apply hard filters

* compute similarity scores

* detect outliers

* rank comps into tiers

* surface inclusion and exclusion rationale

* support agent review and override

### **Notes**

This is one of the product’s core intelligence components.  
 It should be deterministic-first, with clear scoring logic.

---

## **5\. Adjustment Reasoning Layer**

### **Purpose**

Identify and summarize the major pricing-relevant differences between the subject property and approved comparables.

### **Responsibilities**

* analyze subject-vs-comp deltas

* identify positive and negative pricing drivers

* group meaningful differences

* prepare structured adjustment summaries

* avoid unsupported exact adjustments

### **Notes**

This layer can combine deterministic comparisons with LLM-assisted summarization.

---

## **6\. Pricing Recommendation Engine**

### **Purpose**

Generate structured pricing strategy outputs from approved evidence.

### **Responsibilities**

* convert comp evidence and adjustment logic into pricing bands

* produce conservative, probable, and stretch ranges

* assign strategy framing

* identify stagnation or sensitivity risk

* maintain evidence linkage to recommendation outputs

### **Notes**

This should be rules/scoring-based in MVP, not purely generative.

---

## **7\. Confidence Engine**

### **Purpose**

Determine how strongly the system should stand behind its recommendation.

### **Responsibilities**

* score evidence freshness

* score sufficiency

* score similarity quality

* apply uniqueness and missing-data penalties

* generate confidence band

* trigger advisory or blocked behavior when necessary

### **Notes**

This is a governance component, not a cosmetic layer.

---

## **8\. Human Review and Override Module**

### **Purpose**

Capture how the agent interacts with system recommendations.

### **Responsibilities**

* support comp overrides

* support assumption overrides

* support pricing overrides

* require reason capture for material changes

* store approval state

* record alignment or divergence from system baseline

### **Notes**

This preserves agent authority and generates valuable calibration data.

---

## **9\. Seller Output Generator**

### **Purpose**

Transform internal pricing intelligence into client-safe narrative outputs.

### **Responsibilities**

* generate agent-facing summaries

* generate seller-facing explanations

* align narrative tone with confidence band

* enforce language policy

* require final approval before export

### **Notes**

This is the primary LLM-facing user communication layer.

---

## **10\. Audit and Event Log Layer**

### **Purpose**

Maintain a reconstructable history of all meaningful actions and outputs.

### **Responsibilities**

* capture session state changes

* capture comp decisions

* capture recommendation versions

* capture confidence snapshots

* capture override actions

* capture approval events

* support debugging and backtesting

### **Notes**

This should be treated as core infrastructure, not a secondary feature.

---

## **11\. Persistence Layer**

### **Purpose**

Store all entities, snapshots, and audit events.

### **Responsibilities**

* persist core domain entities

* persist recommendation versions

* persist confidence assessments

* persist review artifacts

* persist exported output metadata

* support future analytics and calibration workflows

### **Notes**

The persistence layer must support versioning and reproducibility.

---

## **12\. LLM Assistance Layer**

### **Purpose**

Provide controlled natural-language generation and structured explanation support.

### **Responsibilities**

* convert structured reasoning into readable summaries

* draft seller-facing language

* draft agent-facing explanations

* summarize adjustment reasoning

* highlight missing information or caveats

### **Strict Boundaries**

The LLM layer must not be the source of truth for:

* comp filtering

* price band calculation

* confidence calculation

* approval state

* workflow sequencing

### **Notes**

The LLM interprets structured outputs.  
 It does not decide core truth.

---

### **Logical Architecture Diagram (Conceptual)**

The high-level flow is:

**Session Orchestrator**  
 → Subject Property Intake  
 → Comparable Ingestion and Normalization  
 → Comparable Selection Engine  
 → Adjustment Reasoning Layer  
 → Pricing Recommendation Engine  
 → Confidence Engine  
 → Human Review and Override  
 → Seller Output Generator  
 → Export / Archive

Throughout the flow:

* Persistence Layer stores state

* Audit Layer records all key actions

* LLM Assistance Layer supports explanation and narrative generation where permitted

---

### **Core Data Flow**

#### **Step 1: Session creation**

The agent initiates a pricing session.  
 The Session Orchestrator creates a session record and enters `SESSION_CREATED`.

#### **Step 2: Subject intake**

The Subject Property Intake Module captures the structured subject profile and validates it.

#### **Step 3: Comp ingestion**

Candidate comps are entered or imported and normalized into canonical comparable objects.

#### **Step 4: Comp selection**

The Comparable Selection Engine filters, scores, ranks, and prepares a comp set for agent review.

#### **Step 5: Adjustment reasoning**

The system identifies the most important differences between the subject property and approved comps.

#### **Step 6: Recommendation generation**

The Pricing Recommendation Engine creates structured pricing bands and strategy framing.

#### **Step 7: Confidence evaluation**

The Confidence Engine evaluates how reliable the recommendation is and sets operational confidence behavior.

#### **Step 8: Human review**

The agent reviews the recommendation, modifies inputs if needed, and approves or rejects outputs.

#### **Step 9: Seller output generation**

The system drafts seller-facing materials only after recommendation and confidence logic are complete and reviewed.

#### **Step 10: Archival**

The full session, including recommendation versions and review history, is stored for reproducibility and future learning.

---

### **State Boundaries**

The system must enforce strong boundaries between the following states:

#### **Input state**

Subject property and comp records are editable.

#### **Locked evidence state**

Approved subject and comp snapshots are fixed for the current recommendation version.

#### **Recommendation state**

Pricing outputs exist but are not yet final.

#### **Confidence-qualified state**

Recommendation has been evaluated for reliability and may trigger advisory or blocked behavior.

#### **Review state**

Agent may accept, modify, or reject outputs.

#### **Approved output state**

Seller-facing generation and export may proceed.

These boundaries protect auditability and prevent hidden mutation of decision logic.

---

### **Deterministic vs AI Responsibilities**

This separation is critical.

#### **Deterministic / rules-driven responsibilities**

* session state management

* schema validation

* required field enforcement

* comp filtering

* similarity scoring

* outlier detection

* recommendation band calculation

* confidence scoring

* advisory/block logic

* approval gating

* audit logging

#### **AI-assisted responsibilities**

* summarizing reasoning

* drafting pricing narrative

* simplifying technical reasoning for sellers

* highlighting key evidence patterns in plain language

* drafting review notes or rationale text

This separation protects trust and reduces hallucination risk.

---

### **Failure Boundaries**

The architecture must explicitly handle the following failure modes:

#### **Data failure**

Missing or malformed subject or comp data.

#### **Evidence failure**

Too few usable comps or poor similarity distribution.

#### **Confidence failure**

System cannot assign reliable confidence.

#### **Review failure**

Agent does not complete required approval steps.

#### **Output failure**

Seller-facing language violates trust policy.

Each failure type must either:

* trigger remediation guidance

* shift to advisory mode

* or block progression entirely

---

### **Audit and Logging Requirements**

At minimum, the system must log:

* session creation and state transitions

* subject property versions

* comp ingestion and normalization results

* filter and scoring outputs

* approved comp set snapshot

* recommendation version history

* confidence assessment version history

* override actions and reasons

* final approval events

* seller output generation and export events

This logging is essential for:

* debugging

* product improvement

* backtesting

* professional defensibility

---

### **Security and Trust Considerations**

The architecture must be designed to prevent:

* invisible post-hoc changes to approved outputs

* bypass of human review

* seller-facing outputs generated from unapproved recommendations

* LLM-generated narrative that contradicts structured recommendation state

* stale or incomplete evidence being treated as strong

Trust must be enforced through system structure, not just UI wording.

---

### **MVP Tradeoffs**

To keep the MVP buildable, the architecture should intentionally avoid:

* real-time MLS integrations at first

* fully automated data ingestion pipelines

* generalized multi-market scoring logic

* multi-property-type pricing models

* predictive training-heavy ML before evidence workflows are stable

* complex multi-user collaboration features

The MVP should optimize for:

* correctness

* clarity

* auditability

* narrow utility

---

### **Future Extensions**

This architecture is intentionally extensible.  
 Later versions may add:

* stronger market trend modules

* automated comp ingestion connectors

* backtesting and calibration dashboards

* recommendation performance analytics

* brokerage-level reporting

* multi-market configuration layers

* buyer-side or investor-side decision workflows

These should be layered on only after the pricing core is stable.

---

### **Summary**

Agent Pricing Intelligence should be built as a **deterministic, stateful decision-support system** with tightly controlled AI assistance.

The architecture is centered on:

* structured evidence handling

* explicit workflow states

* confidence-aware governance

* mandatory human review

* auditable recommendation history

The product’s strength will come not from flashy AI behavior, but from disciplined system design.

