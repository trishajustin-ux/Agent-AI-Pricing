# **BUILD**

## **Milestone 3 Implementation Plan**

### **Purpose**

This document defines the implementation plan for Milestone 3 of Agent Pricing Intelligence.

Milestone 3 focuses on building the **Pricing Recommendation Engine**, which transforms approved comparable evidence into structured pricing strategy outputs.

This milestone is critical because it establishes:

* recommendation domain modeling

* deterministic pricing band generation

* strategy classification

* recommendation versioning

* evidence linkage to outputs

* downstream readiness for confidence evaluation

This milestone does not yet complete full trust governance, because confidence and low-confidence behavioral control are addressed in the next milestone.

---

## **Milestone Name**

**Milestone 3 — Pricing Recommendation Engine**

---

## **Milestone Objective**

Milestone 3 is complete when the system can:

1. consume an approved subject snapshot and approved comp evidence snapshot

2. generate a structured pricing recommendation artifact

3. produce coherent pricing bands

4. classify a strategy posture

5. attach key evidence drivers to the recommendation

6. version recommendations correctly

7. persist recommendation artifacts safely

8. emit audit events for recommendation lifecycle steps

9. support deterministic regeneration when upstream evidence changes

This milestone proves the system can convert evidence into a structured, reviewable decision object.

---

## **Strategic Importance**

This milestone is where the product moves from:

* evidence processing  
   to

* decision-support generation

Without this milestone, the product can organize comps but cannot produce usable pricing guidance.

With this milestone complete, the system gains:

* actionable decision output

* repeatable pricing logic

* strategy framing substrate

* versioned recommendation artifacts for review and confidence layers

---

## **Milestone Boundaries**

### **In Scope**

* `PricingRecommendation` model

* recommendation generation service

* pricing band computation

* strategy type classification

* evidence driver attachment

* recommendation versioning

* recommendation invalidation and regeneration rules

* audit logging for recommendation actions

* minimal review-readiness support

### **Out of Scope**

* confidence scoring

* advisory mode logic

* seller-facing narrative generation

* LLM explanation

* full override workflow

* output approval

* low-confidence tone suppression

Those are addressed in later milestones.

---

## **Milestone Success Criteria**

Milestone 3 is successful when:

* recommendation can only be generated from approved evidence

* generated recommendation contains coherent pricing bands

* strategy type is assigned deterministically

* recommendation stores evidence references

* regeneration creates a new version instead of silent overwrite

* upstream evidence changes invalidate stale recommendation state

* audit events capture recommendation generation and version changes

* pricing engine tests pass for normal and edge cases

---

## **High-Level Build Sequence**

Milestone 3 should be built in this order:

1. Recommendation domain model

2. Recommendation schema and types

3. Range generation logic

4. Strategy classification logic

5. Evidence driver summarization layer

6. Recommendation persistence and versioning

7. Invalidation and regeneration rules

8. API/actions

9. Tests

This order matters because strategy output must sit on top of stable, coherent numeric range logic.

---

# **Task Group 1 — Recommendation Domain Model**

### **Goal**

Create the core structured recommendation entity.

### **Tasks**

Implement Prisma model(s) for:

* `PricingRecommendation`

* optional `PricingRecommendationVersion` naming pattern if you prefer explicit version semantics

Include fields for:

* session ID

* subject ID

* approved comp snapshot reference

* version number

* probable range low/high

* conservative range low/high

* stretch range low/high

* recommended strategy type

* strategy narrative summary placeholder

* risk indicators

* supporting comp references

* key recommendation drivers

* key uncertainty drivers

* generation metadata

* status fields

### **Deliverables**

* recommendation entity represented in database

* migration created and applied

### **Acceptance Criteria**

* recommendation records can be persisted

* schema matches domain intent

* version fields exist and are usable

---

# **Task Group 2 — Recommendation Module Skeleton**

### **Goal**

Create the pricing module code structure.

### **Tasks**

Create:

* `pricing.types.ts`

* `pricing.schema.ts`

* `pricing.service.ts`

* `pricing.ranges.ts`

* `pricing.strategy.ts`

* `pricing.drivers.ts`

* `pricing.versioning.ts`

* `pricing.repository.ts`

### **Deliverables**

* clear ownership for recommendation generation logic

### **Acceptance Criteria**

* pricing logic is not leaking into comparable or review modules

* file boundaries are clear and aligned with architecture docs

---

# **Task Group 3 — Recommendation Validation Schemas**

### **Goal**

Define canonical validation for generation inputs and stored outputs.

### **Tasks**

Create Zod schemas for:

* recommendation generation input

* pricing ranges

* pricing strategy type

* recommendation artifact

* recommendation regeneration action

### **Deliverables**

* validated recommendation contracts

* schema-to-TypeScript alignment

### **Acceptance Criteria**

* invalid range objects fail validation

* recommendation outputs must satisfy coherence rules

* generation input requires approved evidence references

---

# **Task Group 4 — Recommendation Generation Entry Rules**

### **Goal**

Enforce that recommendations can only be generated from stable upstream evidence.

### **Tasks**

Implement preconditions such as:

* session exists

* subject property snapshot exists

* approved comp snapshot exists

* comp approval state is valid

* recommendation generation is not allowed from raw candidate comps

### **Deliverables**

* safe recommendation entry gate

### **Acceptance Criteria**

* recommendation generation fails if comp set not approved

* recommendation generation fails if subject snapshot missing

* invalid preconditions produce structured errors

---

# **Task Group 5 — Pricing Band Computation**

### **Goal**

Create deterministic logic for generating structured pricing bands.

### **Tasks**

Implement logic for:

* probable range

* conservative range

* stretch range

Use approved comp evidence and adjustment summaries to drive range construction.

Define MVP behavior for:

* central market positioning

* safer range behavior

* more aggressive range behavior

Define coherence rules such as:

* lower bound must never exceed upper bound

* probable range should sit inside overall strategic logic

* extreme narrowness should be prevented when evidence is weak or sparse

### **Deliverables**

* deterministic range generation functions

### **Acceptance Criteria**

* range outputs are coherent

* same evidence produces same result

* obviously weak evidence does not generate false precision

* range generation unit tests pass

---

# **Task Group 6 — Strategy Classification Logic**

### **Goal**

Assign structured pricing posture to the recommendation.

### **Tasks**

Implement deterministic logic for:

* `Conservative`

* `Balanced`

* `Aggressive`

* optional `AdvisoryOnly` placeholder for future compatibility

Strategy assignment should consider:

* comp evidence shape

* relative market positioning

* subject property strengths/constraints

* spread and sensitivity characteristics of generated ranges

### **Deliverables**

* strategy classification function

* structured strategy type stored on recommendation

### **Acceptance Criteria**

* strategy type always assigned

* classification is deterministic

* strategy type aligns with generated range logic

* classification tests pass

---

# **Task Group 7 — Recommendation Driver Extraction**

### **Goal**

Attach explainable support fields to the recommendation artifact.

### **Tasks**

Implement deterministic or rules-assisted extraction of:

* strongest recommendation drivers

* key uncertainty drivers

* supporting comp IDs

* positive adjustment drivers

* negative adjustment drivers

At this milestone, keep this structured and simple.  
 Do not use the LLM yet.

### **Deliverables**

* recommendation includes explanation-ready structured fields

### **Acceptance Criteria**

* recommendation artifact references its supporting evidence

* uncertainty driver fields are present

* driver extraction is stable and testable

---

# **Task Group 8 — Recommendation Versioning**

### **Goal**

Ensure recommendation history is preserved and regenerations are explicit.

### **Tasks**

Implement:

* version numbering

* current active recommendation marker if needed

* immutable historical recommendations

* regeneration path that creates a new version

* stale-version invalidation behavior when upstream evidence changes

### **Deliverables**

* version-safe recommendation lifecycle

### **Acceptance Criteria**

* regeneration never silently overwrites prior recommendation

* old versions remain queryable

* current version can be identified cleanly

* version tests pass

---

# **Task Group 9 — Recommendation Status and Invalidation Rules**

### **Goal**

Make recommendation lifecycle operationally safe.

### **Tasks**

Define statuses such as:

* `Draft`

* `Generated`

* `Stale`

* `Superseded`

* `ReadyForConfidence`

* `Archived`

Implement invalidation rules when:

* approved comp set changes

* subject snapshot changes materially

* adjustment basis changes

* agent modifies pre-confidence assumptions materially

### **Deliverables**

* safe recommendation lifecycle model

### **Acceptance Criteria**

* stale recommendations are detectable

* downstream systems can refuse stale recommendations

* invalidation is explicit and testable

---

# **Task Group 10 — Audit Logging for Recommendation Workflow**

### **Goal**

Preserve traceability of recommendation generation and regeneration.

### **Tasks**

Record audit events for:

* recommendation generated

* recommendation regenerated

* recommendation invalidated

* recommendation version superseded

* recommendation marked ready for confidence evaluation

### **Deliverables**

* recommendation workflow audit coverage

### **Acceptance Criteria**

* major recommendation lifecycle steps emit audit events

* events reference session, recommendation ID, version number, actor, timestamp

---

# **Task Group 11 — Minimal API / Action Layer**

### **Goal**

Expose recommendation generation and retrieval through clean interfaces.

### **Tasks**

Implement thin handlers or server actions for:

* generate recommendation

* fetch active recommendation

* fetch recommendation history

* regenerate recommendation

* mark stale if needed through orchestrated workflow

### **Deliverables**

* callable recommendation workflow

### **Acceptance Criteria**

* handlers are thin

* validation occurs at entry

* recommendation logic stays in pricing service/module

---

# **Task Group 12 — Testing Strategy for Milestone 3**

### **Goal**

Protect pricing recommendation behavior from drift and unsafe outputs.

### **Required Tests**

#### **Validation tests**

* invalid generation input is rejected

* invalid range object fails validation

#### **Entry rule tests**

* recommendation generation blocked without approved comp set

* recommendation generation blocked without subject snapshot

#### **Range tests**

* lower bound does not exceed upper bound

* probable range is coherent

* conservative and stretch ranges are assigned correctly

* identical evidence yields identical range output

#### **Strategy tests**

* strategy type is assigned deterministically

* strategy classification aligns with evidence conditions

#### **Versioning tests**

* regeneration creates a new version

* prior version remains accessible

* stale recommendation cannot masquerade as current

#### **Driver extraction tests**

* supporting comp references preserved

* uncertainty drivers present when expected

#### **Audit tests**

* generation emits audit event

* regeneration emits audit event

* invalidation emits audit event

### **Acceptance Criteria**

* recommendation layer has meaningful automated coverage

* tests protect trust-critical behaviors, not just implementation trivia

---

# **Recommended File Creation Order**

Create files in this order:

1. Prisma recommendation model updates

2. `pricing.types.ts`

3. `pricing.schema.ts`

4. `pricing.repository.ts`

5. `pricing.ranges.ts`

6. `pricing.strategy.ts`

7. `pricing.drivers.ts`

8. `pricing.versioning.ts`

9. `pricing.service.ts`

10. pricing tests

11. API/action layer

This order matches dependency flow.

---

# **Milestone 3 Exit Criteria**

Milestone 3 is complete when all of the following are true:

* recommendation can only be generated from approved evidence

* pricing ranges are coherent and stored

* strategy type is assigned and stored

* recommendation references supporting evidence

* recommendation versioning works

* upstream evidence changes can invalidate stale recommendation

* recommendation lifecycle emits audit events

* core pricing tests pass

All must be true.

---

# **Milestone 3 Failure Indicators**

Do not move to confidence work if:

* pricing bands are unstable or incoherent

* recommendation can be generated from unapproved comps

* versioning silently overwrites history

* driver fields are missing or vague

* stale recommendations are not detectable

* pricing logic is mixed into routes or UI

* tests do not cover range integrity and version safety

These issues will destabilize the trust layer later.

---

# **Milestone 3 Demo Scenario**

Milestone 3 should support this demo:

1. create session

2. attach subject property

3. add and approve comp set

4. generate pricing recommendation

5. view recommendation bands and strategy type

6. regenerate recommendation after upstream evidence change

7. inspect recommendation history and audit trail

If this works cleanly, the milestone is likely complete.

---

# **What This Unlocks Next**

Once Milestone 3 is complete, the next safe milestone becomes:

**Milestone 4 — Confidence Engine and Advisory Governance**

That milestone will include:

* confidence scoring

* penalties

* low-confidence detection

* advisory mode triggers

* behavioral governance flags

Milestone 3 must be stable first.

---

# **Summary**

Milestone 3 establishes the product’s first true decision artifact by converting approved evidence into:

* structured pricing bands

* strategy framing

* versioned recommendation records

* explainable support fields

This milestone is the bridge between evidence handling and trust-governed decision support.

