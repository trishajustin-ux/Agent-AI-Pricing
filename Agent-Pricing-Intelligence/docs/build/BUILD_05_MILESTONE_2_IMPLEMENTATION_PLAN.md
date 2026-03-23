# **BUILD**

## **Milestone 2 Implementation Plan**

### **Purpose**

This document defines the implementation plan for Milestone 2 of Agent Pricing Intelligence.

Milestone 2 focuses on building the **Comparable Intelligence Foundation**, which transforms raw comparable inputs into structured, reviewable pricing evidence.

This milestone is critical because it establishes:

* comparable property domain modeling

* comp ingestion pathways

* comp normalization rules

* deterministic filtering logic

* similarity scoring foundations

* outlier flagging

* comp tiering

* comp approval workflow and snapshotting

This milestone does **not** yet complete the pricing engine, but it creates the core evidence base that pricing and confidence logic will depend on.

---

## **Milestone Name**

**Milestone 2 — Comparable Intelligence Foundation**

---

## **Milestone Objective**

Milestone 2 is complete when the system can:

1. accept candidate comparable properties for a pricing session

2. normalize candidate comp data into canonical internal shape

3. apply deterministic eligibility filtering

4. calculate initial similarity scores against the subject property

5. flag likely outliers

6. organize comps into reviewable tiers

7. support agent approval of a comp set

8. store the approved comp set as a stable evidence snapshot

9. record audit events for the comp workflow

This milestone proves the system can transform raw market evidence into structured pricing evidence.

---

## **Strategic Importance**

This milestone is where the product begins to differentiate meaningfully.

Without this layer, the system is just:

* a session manager

* a form-driven database app

* a documentation-heavy shell

With this milestone complete, the product gains:

* evidence structure

* comparable intelligence

* reviewable market reasoning substrate

* foundation for recommendation generation

---

## **Milestone Boundaries**

### **In Scope**

* `ComparableProperty` model

* candidate comp ingestion

* comp normalization

* hard-rule filtering

* initial similarity scoring

* outlier flagging

* comp tier assignment

* agent review and approval flow

* `ComparableSetSnapshot` or equivalent approved evidence representation

* audit logging for comp actions

* tests for comp pipeline behavior

### **Out of Scope**

* pricing recommendation generation

* confidence engine

* low-confidence advisory behavior

* seller-facing outputs

* LLM summarization of comp reasoning

* advanced market trend analysis

* predictive weighting based on historical outcomes

* automated MLS integration at scale

---

## **Milestone Success Criteria**

Milestone 2 is successful when:

* candidate comparables can be added to a session

* invalid comp records are rejected or flagged appropriately

* candidate comps can be normalized into canonical structure

* deterministic filtering removes unusable comps

* eligible comps receive similarity scores

* outlier flags are computed consistently

* comps are grouped into review-ready tiers

* agent can approve a comp set

* approved comp state becomes snapshot-stable

* audit events reflect key comp workflow steps

* tests cover major comp workflow behaviors

---

## **High-Level Build Sequence**

Milestone 2 should be built in the following order:

1. Comparable domain model

2. Comparable persistence layer

3. Comparable Zod schemas

4. Normalization logic

5. Filter logic

6. Similarity scoring logic

7. Outlier flagging logic

8. Tiering logic

9. Approval snapshot logic

10. API/actions and tests

This order matters because tiering and approval must sit on top of canonicalized and scored comps.

---

# **Task Group 1 — Comparable Domain Model**

### **Goal**

Create the core domain representation for comparable properties.

### **Tasks**

* implement `ComparableProperty` Prisma model

* add relationship to `PricingSession`

* add relationship to `SubjectProperty` context where appropriate

* include fields for:

  * address

  * source type

  * listing status

  * price data

  * date data

  * structural fields

  * condition fields

  * location fields

  * normalization status

  * scoring fields

  * review fields

* define whether approved set will use:

  * a separate `ComparableSetSnapshot` model, or

  * versioned approval fields on comp rows plus a snapshot artifact

### **Deliverables**

* comp entity represented in database

* comp entity relationships defined

* migration created and applied

### **Acceptance Criteria**

* comparable records can be persisted

* schema aligns with domain doc

* relationships are stable and queryable

---

# **Task Group 2 — Comparable Module Skeleton**

### **Goal**

Create the code structure for the comparable module.

### **Tasks**

Create:

* `comparable.types.ts`

* `comparable.schema.ts`

* `comparable.service.ts`

* `comparable.normalization.ts`

* `comparable.filters.ts`

* `comparable.scoring.ts`

* `comparable.outliers.ts`

* `comparable.tiering.ts`

* `comparable.repository.ts`

### **Deliverables**

* clear module ownership

* obvious file boundaries for comp logic

### **Acceptance Criteria**

* no comp logic leaked into session or subject modules

* module structure matches architecture and naming docs

---

# **Task Group 3 — Comparable Validation Schemas**

### **Goal**

Define canonical input and stored-shape validation.

### **Tasks**

Create Zod schemas for:

* `ComparablePropertyInput`

* `ComparablePropertyNormalized`

* `ComparablePropertyScored`

* `ComparableApprovalAction`

* optional `ComparableSetSnapshot`

Define required vs optional fields for:

* candidate ingestion

* approved evidence use

### **Deliverables**

* reusable comp validation layer

* schema-to-TypeScript inference

### **Acceptance Criteria**

* invalid candidate payloads fail predictably

* normalized objects conform to canonical internal shape

* approval actions are validated

---

# **Task Group 4 — Candidate Comp Ingestion**

### **Goal**

Allow comps to be attached to a pricing session.

### **Tasks**

Implement service methods for:

* adding a single candidate comp

* bulk adding candidate comps

* listing candidate comps for session

* deleting/removing candidate comps before approval

* attaching source metadata

### **Deliverables**

* candidate comp ingestion path working

### **Acceptance Criteria**

* valid comps persist

* invalid comps rejected

* session linkage preserved

* source metadata retained

---

# **Task Group 5 — Comparable Normalization**

### **Goal**

Transform raw comp inputs into canonical comparable shape.

### **Tasks**

Implement normalization logic for:

* address formatting

* listing status normalization

* numeric coercion

* date coercion

* enum mapping

* missing field counting

* data quality flags

* source freshness metadata

### **Deliverables**

* repeatable comp normalization function

* normalized comp persistence or normalized in-memory processing path

### **Acceptance Criteria**

* raw input produces consistent canonical shape

* malformed fields flagged

* normalization test cases pass

---

# **Task Group 6 — Hard-Rule Filtering**

### **Goal**

Exclude clearly unusable comps before scoring.

### **Tasks**

Implement filter rules for:

* same property class requirement

* required field minimums

* acceptable listing statuses

* recency threshold checks

* geographic threshold checks

* basic structural compatibility checks

Define:

* excluded reason codes

* scarcity behavior when filtering becomes too aggressive

### **Deliverables**

* deterministic filter layer

* excluded comp rationale structure

### **Acceptance Criteria**

* invalid comps are filtered before scoring

* exclusion reasons are preserved

* scarcity conditions are detectable

---

# **Task Group 7 — Similarity Scoring Foundation**

### **Goal**

Assign initial similarity scores to eligible comps.

### **Tasks**

Implement scoring dimensions for:

* recency

* distance

* square footage alignment

* year built alignment

* bed/bath alignment

* parking/garage alignment

* condition/finish alignment

* submarket proximity

Define:

* score ranges

* weighting strategy for MVP

* sub-score structure

* overall score formula

### **Deliverables**

* deterministic scoring engine

* comp score fields populated

### **Acceptance Criteria**

* same input yields same score

* sub-scores are inspectable

* obviously better comps tend to score higher than weaker ones

---

# **Task Group 8 — Outlier Flagging**

### **Goal**

Flag suspicious or distorted comps without necessarily deleting them automatically.

### **Tasks**

Implement outlier detection rules for:

* extreme sold price deviation

* large size mismatch

* severe condition mismatch

* geographic mismatch

* unusual DOM behavior

* missing critical context

Define:

* `outlierFlag`

* `outlierReasonCodes`

### **Deliverables**

* initial outlier logic

* flagged comps visible in review flow

### **Acceptance Criteria**

* outlier candidates are marked consistently

* flagged comps remain reviewable

* outlier reasons are stored

---

# **Task Group 9 — Tiering Logic**

### **Goal**

Organize comps into reviewable tiers.

### **Tasks**

Implement tiering rules for:

* `Primary`

* `Secondary`

* `Watchlist`

* `Excluded`

Tier based on:

* filter status

* score thresholds

* outlier state

* data quality

### **Deliverables**

* review-ready comp tiering

* comp ordering within tiers

### **Acceptance Criteria**

* strong comps appear in primary tier

* weaker but usable comps appear in secondary tier

* excluded comps retain reasons

* tiering is deterministic

---

# **Task Group 10 — Agent Review and Approval of Comp Set**

### **Goal**

Support controlled approval of the evidence set.

### **Tasks**

Implement:

* list ranked comps for agent review

* approve comp set for session

* allow removal/demotion/promotion before approval

* optional manual agent comp addition workflow

* approval action persistence

* audit events for approval or rejection

### **Deliverables**

* comp review workflow

* approved evidence step in pricing session

### **Acceptance Criteria**

* approved comp set can be clearly identified

* approval is explicit, not implied

* changes before approval are logged or traceable

* unapproved sets cannot be used downstream

---

# **Task Group 11 — Approved Snapshot Representation**

### **Goal**

Freeze comp evidence for downstream pricing use.

### **Tasks**

Choose and implement one of these patterns:

### **Option A — Snapshot table**

Create explicit `ComparableSetSnapshot` and linked approved comp snapshot items.

### **Option B — Versioned approval marker**

Persist approved comp states plus a comp-set version artifact.

### **Recommendation**

Prefer a simple snapshot artifact if it keeps downstream logic clearer.

Implement:

* snapshot creation at approval time

* snapshot linkage to session

* snapshot immutability for current version

* invalidation behavior when comp set changes later

### **Deliverables**

* approved comp evidence artifact

### **Acceptance Criteria**

* approved evidence is frozen for downstream use

* later edits do not silently mutate prior evidence state

* pricing engine can later consume this as stable input

---

# **Task Group 12 — Audit Logging for Comp Workflow**

### **Goal**

Maintain full traceability of comp-stage actions.

### **Tasks**

Record audit events for:

* candidate comp created

* bulk comp import completed

* comp normalization completed

* comp filtered/excluded

* comp scoring completed

* comp set approved

* comp set rejected

* agent comp override applied

### **Deliverables**

* comp workflow audit coverage

### **Acceptance Criteria**

* important comp actions create events

* events reference session and actor

* events are useful for reconstruction

---

# **Task Group 13 — Minimal API / Action Layer**

### **Goal**

Expose comp workflow through clean interfaces.

### **Tasks**

Implement thin handlers or server actions for:

* add candidate comps

* list candidate comps

* run normalization/filtering/scoring pipeline

* fetch ranked comps

* approve comp set

* modify comp review decisions

### **Deliverables**

* callable comp workflow interface

### **Acceptance Criteria**

* handlers are thin

* validation enforced at entry

* business logic remains in services

---

# **Task Group 14 — Testing Strategy for Milestone 2**

### **Goal**

Protect comp intelligence behavior from drift.

### **Required Tests**

#### **Validation tests**

* rejects invalid comparable payload

* accepts valid comparable payload

#### **Normalization tests**

* raw data is normalized consistently

* malformed values are flagged

#### **Filter tests**

* different property class is excluded

* missing required fields triggers ineligibility

* stale comp is handled according to rules

#### **Scoring tests**

* strong comp scores higher than weaker comp

* score dimensions are stable

* same input yields same score

#### **Outlier tests**

* severe mismatch is flagged

* outlier reason code recorded

#### **Tiering tests**

* strong comp enters primary tier

* weak but usable comp enters secondary

* excluded comp remains excluded with reason

#### **Approval tests**

* explicit approval required

* approved snapshot created

* changing approved evidence later requires new downstream version path

#### **Audit tests**

* comp approval emits audit event

* comp ingestion emits audit event

### **Acceptance Criteria**

* comp pipeline has meaningful automated coverage

* tests focus on trust-critical logic, not trivial implementation details

---

# **Recommended File Creation Order**

Create files in this order:

1. Prisma model updates

2. `comparable.types.ts`

3. `comparable.schema.ts`

4. `comparable.repository.ts`

5. `comparable.normalization.ts`

6. `comparable.filters.ts`

7. `comparable.scoring.ts`

8. `comparable.outliers.ts`

9. `comparable.tiering.ts`

10. `comparable.service.ts`

11. tests for each comp behavior area

12. API/server action layer

This order matches dependency structure.

---

# **Milestone 2 Exit Criteria**

Milestone 2 is complete when all of the following are true:

* candidate comps can be added to session

* candidate comps normalize into canonical shape

* deterministic filters run

* eligible comps are scored

* outliers are flagged

* tiers are assigned

* agent can review and approve comp set

* approved comp evidence becomes snapshot-stable

* major comp actions emit audit events

* core comp tests pass

All must be true.

---

# **Milestone 2 Failure Indicators**

Do not move to pricing engine work if:

* comp data shape is unstable

* approval is ambiguous

* scored comps mutate silently

* filter reasons are lost

* outliers are hidden or discarded without explanation

* similarity logic is not testable

* comp review workflow is mixed into UI logic

These problems will contaminate recommendation quality later.

---

# **Milestone 2 Demo Scenario**

Milestone 2 should support this demo:

1. create pricing session

2. attach subject property

3. add several candidate comps

4. run normalization/filter/scoring pipeline

5. display ranked comp tiers

6. review and approve comp set

7. inspect approved snapshot and audit trail

If this scenario works cleanly, the milestone is likely complete.

---

# **What This Unlocks Next**

Once Milestone 2 is complete, the next safe milestone becomes:

**Milestone 3 — Pricing Recommendation Engine**

That will include:

* recommendation domain logic

* pricing bands

* strategy framing

* recommendation versioning

Milestone 2 must be stable first.

---

# **Summary**

Milestone 2 establishes the system’s first real evidence intelligence layer by turning raw comparable candidates into:

* structured evidence

* scored evidence

* reviewable evidence

* approved evidence

This milestone is the prerequisite for all trustworthy pricing logic.

