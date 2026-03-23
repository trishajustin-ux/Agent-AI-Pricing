# **BUILD**

## **Milestone 5 Implementation Plan**

### **Purpose**

This document defines the implementation plan for Milestone 5 of Agent Pricing Intelligence.

Milestone 5 focuses on building the **Seller Output Generation and Controlled Narrative Layer**, which converts internal pricing recommendations and confidence assessments into structured, safe, client-facing communication artifacts.

This milestone is critical because it establishes:

* seller output artifact modeling

* narrative structure rules

* tone governance tied to confidence

* evidence-based explanation scaffolding

* controlled exposure of uncertainty

* output approval gating

* safe regeneration and versioning

This milestone transforms the product from an internal decision engine into a **client-usable pricing communication system.**

---

## **Milestone Name**

**Milestone 5 — Seller Output and Controlled Narrative Layer**

---

## **Milestone Objective**

Milestone 5 is complete when the system can:

1. generate a structured seller-facing pricing output artifact

2. translate pricing bands into client-appropriate framing

3. express recommendation rationale in controlled narrative form

4. reflect confidence-dependent tone adjustments

5. surface uncertainty responsibly

6. support agent review and approval of output

7. version seller outputs safely

8. restrict output generation in unsafe confidence conditions

9. emit audit events for output lifecycle actions

This milestone proves the system can communicate decisions responsibly.

---

## **Strategic Importance**

This milestone enables:

* real-world agent adoption

* client meeting usability

* listing presentation integration

* trust-preserving communication

Without this layer, the system is:

* analytically powerful but operationally incomplete

With this layer complete, the product becomes:

* actionable in seller conversations

* safer in how certainty is expressed

* structured in how evidence is communicated

---

## **Milestone Boundaries**

### **In Scope**

* `SellerOutputArtifact` model

* seller narrative generation logic

* tone governance rules

* confidence-aware messaging controls

* output approval workflow

* output versioning

* audit logging for output lifecycle

* minimal output rendering format (text structured artifact)

### **Out of Scope**

* polished UI export formats (PDF templates etc.)

* deep LLM conversational reasoning

* automated listing marketing copy

* visual chart generation

* negotiation strategy modules

* long-term outcome learning loops

---

## **Milestone Success Criteria**

Milestone 5 is successful when:

* seller output can only be generated from valid recommendation \+ confidence artifacts

* narrative is structured and evidence-linked

* tone varies appropriately with confidence band

* uncertainty is expressed responsibly

* agent must approve output before use

* output versioning prevents silent overwrites

* low-confidence governance restricts unsafe output

* audit events capture output lifecycle

---

## **High-Level Build Sequence**

Milestone 5 should be built in this order:

1. Seller output domain model

2. Output schemas and types

3. Narrative scaffolding logic

4. Tone governance logic

5. Confidence-aware narrative variation

6. Output approval workflow

7. Output versioning

8. Output regeneration rules

9. API/actions

10. Tests

---

# **Task Group 1 — Seller Output Domain Model**

### **Goal**

Create structured representation of seller-facing pricing communication.

### **Tasks**

Implement Prisma model:

* `SellerOutputArtifact`

Include fields such as:

* session ID

* recommendation ID \+ version

* confidence ID \+ version

* output version number

* pricing band summary

* recommended positioning summary

* key strengths narrative

* key risk narrative

* uncertainty disclosure section

* recommended next steps

* tone classification metadata

* approval status

* generation metadata

### **Deliverables**

* output artifact persisted

* migration created and applied

### **Acceptance Criteria**

* output artifacts stored independently of recommendation

* output versioning fields usable

---

# **Task Group 2 — Output Module Skeleton**

### **Goal**

Create clear ownership for communication layer logic.

### **Tasks**

Create:

* `output.types.ts`

* `output.schema.ts`

* `output.service.ts`

* `output.narrative.ts`

* `output.tone.ts`

* `output.approval.ts`

* `output.versioning.ts`

* `output.repository.ts`

### **Deliverables**

* structured output module

### **Acceptance Criteria**

* narrative logic not leaking into pricing or confidence modules

---

# **Task Group 3 — Output Validation Schemas**

### **Goal**

Define canonical contracts for output generation and storage.

### **Tasks**

Create Zod schemas for:

* output generation input

* narrative sections

* tone metadata

* approval actions

### **Deliverables**

* validated output artifacts

### **Acceptance Criteria**

* output cannot be persisted without required narrative sections

---

# **Task Group 4 — Output Generation Preconditions**

### **Goal**

Ensure seller communication only occurs from safe upstream state.

### **Tasks**

Implement checks:

* recommendation exists and is current

* confidence exists and is current

* advisory restrictions evaluated

* output generation blocked in unsafe scenarios

### **Deliverables**

* safe output generation gate

### **Acceptance Criteria**

* output generation fails if confidence missing

* low-confidence governance respected

---

# **Task Group 5 — Narrative Scaffolding Logic**

### **Goal**

Convert structured recommendation into explainable communication.

### **Tasks**

Implement deterministic scaffolding for:

* pricing band explanation

* strategy framing

* evidence summary

* subject strengths narrative

* uncertainty explanation

* next-step guidance

At this milestone, keep logic rule-based or templated.  
 LLM-driven narrative can be layered later.

### **Deliverables**

* structured narrative builder

### **Acceptance Criteria**

* narrative sections populated predictably

* evidence references preserved

---

# **Task Group 6 — Tone Governance Logic**

### **Goal**

Ensure messaging tone aligns with confidence level.

### **Tasks**

Implement tone rules:

* High confidence → assertive but not absolute

* Moderate confidence → balanced framing

* Low confidence → cautious advisory framing

Define tone metadata for:

* certainty language suppression

* range emphasis adjustments

* advisory recommendation language

### **Deliverables**

* tone classification engine

### **Acceptance Criteria**

* tone varies deterministically by confidence band

---

# **Task Group 7 — Confidence-Aware Output Restrictions**

### **Goal**

Prevent unsafe communication.

### **Tasks**

Implement governance:

* block automated output when confidence below threshold

* require explicit agent override acknowledgement

* inject stronger uncertainty disclosures

* suppress certain language patterns

### **Deliverables**

* confidence-driven output safety layer

### **Acceptance Criteria**

* unsafe outputs cannot be generated silently

---

# **Task Group 8 — Output Approval Workflow**

### **Goal**

Ensure agent remains decision authority.

### **Tasks**

Implement:

* draft output generation

* agent review action

* approval state persistence

* rejection \+ regeneration path

### **Deliverables**

* explicit output approval lifecycle

### **Acceptance Criteria**

* output must be approved before marked usable

---

# **Task Group 9 — Output Versioning and Regeneration**

### **Goal**

Preserve communication history and prevent silent mutation.

### **Tasks**

Implement:

* output version numbering

* regeneration creates new version

* invalidation when recommendation or confidence changes

### **Deliverables**

* version-safe output lifecycle

### **Acceptance Criteria**

* previous outputs remain queryable

---

# **Task Group 10 — Audit Logging for Output Workflow**

### **Goal**

Ensure client communication traceability.

### **Tasks**

Emit audit events for:

* output generated

* output approved

* output rejected

* output regenerated

### **Deliverables**

* output workflow audit coverage

---

# **Task Group 11 — Minimal API / Action Layer**

### **Goal**

Expose seller output workflow safely.

### **Tasks**

Implement interfaces for:

* generate output

* fetch output

* approve output

* regenerate output

---

# **Task Group 12 — Testing Strategy**

### **Required Tests**

* output blocked without confidence

* tone varies by confidence band

* approval required before output usable

* regeneration creates new version

* advisory flags affect narrative

* audit events emitted

---

# **Recommended File Creation Order**

1. Prisma output model

2. `output.types.ts`

3. `output.schema.ts`

4. `output.repository.ts`

5. `output.narrative.ts`

6. `output.tone.ts`

7. `output.versioning.ts`

8. `output.service.ts`

9. tests

10. API/actions

---

# **Milestone 5 Exit Criteria**

* seller output artifact generated

* tone reflects confidence

* approval workflow functional

* output versioning works

* unsafe output blocked

* audit events emitted

* tests pass

---

# **Milestone 5 Demo Scenario**

1. generate recommendation

2. compute confidence

3. generate seller output

4. review \+ approve output

5. change comp evidence → regenerate full chain

---

# **What This Unlocks Next**

**Milestone 6 — Agent Override and Decision Accountability Layer**

---

# **Summary**

Milestone 5 enables the system to communicate pricing recommendations safely by introducing:

* controlled narrative generation

* tone governance

* confidence-aware messaging

* approval workflows

This milestone transforms internal intelligence into real-world usable outputs.

