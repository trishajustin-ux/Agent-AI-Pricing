# **ARCHITECTURE**

## **Testing and Quality Strategy**

### **Purpose**

This document defines the testing and quality strategy for the MVP of Agent Pricing Intelligence.

Its purpose is to ensure that the system is:

* behaviorally correct

* state-transition safe

* auditable

* confidence-aware

* resistant to invalid inputs

* trustworthy in low-confidence and edge-case scenarios

This strategy is designed specifically for a high-trust, workflow-driven, decision-support product.

---

### **Quality Philosophy**

The product should not be considered “working” merely because:

* forms submit

* screens render

* outputs appear

The product is only high quality if it also:

* enforces the correct workflow order

* prevents invalid transitions

* preserves version integrity

* handles weak data safely

* keeps deterministic logic separate from LLM output

* produces seller-safe communication

* remains auditable

Correctness is both **technical** and **behavioral**.

---

### **Primary Quality Goals**

The testing strategy must validate the following:

#### **1\. Workflow correctness**

The FSM-defined flow must be enforced.

#### **2\. Data integrity**

Structured entities must validate and persist correctly.

#### **3\. Recommendation safety**

Pricing outputs must be coherent and confidence-aware.

#### **4\. Trust posture**

Low-confidence and edge-case scenarios must degrade safely.

#### **5\. Review governance**

Agent approval and override behavior must be explicit and logged.

#### **6\. Output safety**

Seller-facing outputs must be grounded, policy-compliant, and approval-gated.

---

## **Testing Layers**

The MVP should use multiple testing layers, each with a specific purpose.

---

### **1\. Unit Tests**

#### **Purpose**

Validate small, isolated logic units.

#### **Best for**

* scoring functions

* validation helpers

* state transition guards

* penalty calculations

* range coherence checks

* prompt payload builders

* language policy validators

#### **Examples**

* comp similarity scoring returns expected result

* confidence penalty is applied when required field is missing

* invalid price range throws or fails validation

* banned phrase detector catches prohibited wording

#### **Why it matters**

This is the fastest way to protect core decision logic.

---

### **2\. Module / Service Tests**

#### **Purpose**

Validate behavior of a domain module as a whole.

#### **Best for**

* subject module

* comparable module

* pricing module

* confidence module

* review module

* output module

#### **Examples**

* comp module turns raw comps into ranked tiers correctly

* pricing module creates coherent recommendation bands from approved evidence

* confidence module shifts to advisory mode under scarcity conditions

* review module requires reason capture on material override

#### **Why it matters**

Most product behavior lives at this layer.

---

### **3\. FSM / Workflow Tests**

#### **Purpose**

Validate that state transitions are allowed only when rules permit them.

#### **Best for**

* session progression

* comp approval sequencing

* confidence-before-output enforcement

* final approval gating

* blocked-session handling

#### **Examples**

* cannot generate recommendation before comp set is approved

* cannot create seller output before confidence exists

* cannot approve seller output before agent review

* session moves to blocked state when evidence minimum is not met

#### **Why it matters**

The product is fundamentally stateful.  
 FSM tests are a first-class requirement.

---

### **4\. Integration Tests**

#### **Purpose**

Validate that multiple modules work together correctly.

#### **Best for**

* subject \+ comp \+ pricing chain

* pricing \+ confidence \+ review chain

* recommendation \+ output generation chain

* persistence \+ audit logging chain

#### **Examples**

* changing approved comp set invalidates recommendation and confidence versions

* seller output generator uses the correct approved recommendation version

* override action creates a review artifact and audit event

* recommendation regeneration preserves prior version history

#### **Why it matters**

This product is built from linked artifacts.  
 Integration failures are high-risk.

---

### **5\. End-to-End Tests**

#### **Purpose**

Validate full user workflows from UI to persisted result.

#### **Best for**

* complete pricing session

* review and override flow

* seller output approval flow

* low-confidence advisory flow

#### **Examples**

* agent creates session, enters subject, approves comps, reviews recommendation, approves output

* low-confidence session routes into advisory-safe output

* stale evidence produces warnings and blocks unsafe tone

#### **Why it matters**

This confirms the product behaves correctly in real usage, not just in isolated logic.

---

### **6\. Prompt and LLM Output Validation Tests**

#### **Purpose**

Validate that LLM-integrated outputs remain policy-compliant and grounded.

#### **Best for**

* prompt payload formatting

* banned phrase detection

* confidence-tone alignment

* narrative grounding against structured inputs

* disclaimer presence

#### **Examples**

* seller rationale never invents unsupported pricing numbers

* low-confidence prompt output uses advisory wording

* output fails validation if confidence caveat is omitted

* generated text does not claim guaranteed outcomes

#### **Why it matters**

The LLM is downstream, but its output still affects trust.

---

## **What Must Be Tested First**

The MVP should prioritize tests around the most trust-critical behavior.

### **Highest priority**

1. subject validation

2. comp filtering and scoring

3. recommendation range coherence

4. confidence band assignment

5. low-confidence handling

6. human review and approval gating

7. seller output policy enforcement

These tests should exist before polishing UI behavior.

---

## **Domain-Specific Testing Priorities**

---

### **Subject Property Testing**

Test that:

* required fields are enforced

* invalid property values are rejected

* missing critical fields trigger penalties or blocks

* version locking happens when downstream workflows start

Example cases:

* negative square footage rejected

* unsupported property type rejected

* subject snapshot created before comp scoring

---

### **Comparable Module Testing**

Test that:

* normalization works correctly

* hard filters remove invalid comps

* same-property-type enforcement works

* similarity scoring behaves consistently

* outliers are flagged without being silently erased

* agent comp approval creates a snapshot

Example cases:

* condo comp excluded from detached workflow

* stale comp triggers recency weakness

* high-distance comp is deprioritized unless scarcity logic applies

---

### **Pricing Recommendation Testing**

Test that:

* ranges are internally coherent

* probable range stays between conservative and stretch logic as designed

* strategy type is assigned correctly

* weak evidence does not produce overly narrow outputs

Example cases:

* lower bound cannot exceed upper bound

* advisory-only mode prevents aggressive strategy framing

* range version increments after evidence change

---

### **Confidence Engine Testing**

Test that:

* freshness affects confidence

* sufficiency affects confidence

* uniqueness penalty reduces confidence

* missing-data penalty reduces confidence

* low confidence triggers behavioral flags correctly

Example cases:

* strong comp quality \+ stale data \= not high confidence

* unique subject \+ few comps \= advisory mode

* low confidence disables standard recommendation language

---

### **Review and Override Testing**

Test that:

* material overrides require reason capture

* approval cannot be granted implicitly

* divergence from system baseline is recorded

* seller output approval remains separate from recommendation review

Example cases:

* price override without reason fails validation

* recommendation can be accepted as-is

* review artifact tied to specific recommendation version

---

### **Output Module Testing**

Test that:

* seller output is blocked without approval

* language policy checks run

* disclaimers appear when required

* output reflects the correct confidence band

* output versions are regenerated when upstream state changes

Example cases:

* low-confidence output must include cautionary framing

* seller draft based on stale recommendation version is rejected

* banned phrases are detected and blocked

---

## **FSM Testing Strategy**

Each FSM should have explicit transition tests.

### **For every FSM, test:**

* valid transitions succeed

* invalid transitions fail

* blocked states trigger correctly

* terminal states lock correctly

* remediation paths work as intended

### **Example FSM assertions**

* `SESSION_CREATED -> SUBJECT_INTAKE_IN_PROGRESS` is valid

* `SESSION_CREATED -> OUTPUT_APPROVED` is invalid

* `COMP_SET_APPROVED` must exist before pricing generation

* `LOW_CONFIDENCE_DETECTED` leads to advisory behavior

FSM tests should be treated as product-governance tests.

---

## **Versioning and Snapshot Tests**

Because the product is audit-driven, versioning must be tested carefully.

Test that:

* changing evidence creates a new recommendation version

* confidence is tied to the correct recommendation version

* seller output references the approved recommendation version used

* approved artifacts do not mutate silently

Example cases:

* new comp approval invalidates old recommendation

* output export includes correct version references

* archived session remains read-only except approved outcome fields

---

## **Auditability Tests**

The system must be tested for reconstructability.

Test that important events are recorded when:

* session created

* subject validated

* comp set approved

* recommendation generated

* confidence generated

* override applied

* output approved

* output exported

Example assertions:

* each event includes session ID, actor, timestamp, and resulting state

* audit event order matches actual workflow order

* missing audit event causes test failure

---

## **LLM Testing Strategy**

The LLM should not be trusted directly.  
 Test the system around it.

### **Test categories**

#### **Prompt builder tests**

* correct structured payload is built

* forbidden fields are excluded

* tone profile is passed correctly

#### **Output validator tests**

* detects banned phrases

* detects unsupported numeric claims

* detects confidence mismatch

* requires disclaimer presence when applicable

#### **Fallback behavior tests**

* invalid LLM output is rejected

* system can retry or fall back safely

* unsafe output is never auto-approved

### **Important principle**

Do not test the LLM for “being smart.”  
 Test the system for **containing and validating** the LLM.

---

## **Test Data Strategy**

The product should use a curated set of test fixtures.

Recommended fixture categories:

* standard clean subject \+ strong comp set

* weak comp set with stale evidence

* unique subject property

* incomplete subject profile

* comp scarcity market case

* heavy override case

* low-confidence advisory case

* approval workflow case

These fixtures should be reusable across module and integration tests.

---

## **Manual QA Strategy for MVP**

In addition to automated tests, manually review:

* complete happy-path pricing session

* comp review and rejection flow

* override flow with reason capture

* low-confidence advisory flow

* seller output language quality

* session invalidation after upstream edits

Manual QA is especially important early for:

* UX clarity

* wording quality

* approval friction

* trust perception

---

## **Recommended Testing Tools**

### **Primary**

* **Vitest** for unit and service tests

### **API / integration**

* your existing TypeScript test harness around service layers

* optional database test setup with isolated test DB

### **End-to-end later**

* **Playwright**

### **Static quality**

* TypeScript strict mode

* linting

* schema validation through Zod

---

## **Release Quality Gates for MVP**

Before pilot use, the system should meet these minimum gates:

* critical FSM transitions covered by tests

* core domain schemas validated

* pricing recommendation coherence tested

* confidence engine tested across normal and weak-evidence cases

* approval gating tested

* seller output validation tested

* audit event generation tested

A feature is not truly done until its trust-critical behavior is tested.

---

## **Anti-Patterns to Avoid**

Do not:

* rely only on manual testing

* test only UI rendering

* skip low-confidence scenarios

* trust LLM output without validation

* ignore versioning behavior

* let audit logging remain untested

* treat review approval as a trivial click path

These are exactly where decision-support products fail.

---

## **MVP Testing Sequence**

Recommended order:

1. schema and validation tests

2. comp scoring tests

3. pricing logic tests

4. confidence logic tests

5. FSM transition tests

6. review and override tests

7. output policy tests

8. integration tests

9. end-to-end tests later

This sequence mirrors system dependency order.

---

## **Summary**

Testing for Agent Pricing Intelligence must prove more than basic software correctness.

It must prove that the product is:

* state-safe

* recommendation-safe

* confidence-aware

* review-governed

* output-safe

* auditable

That is the standard required for a trustworthy decision-support MVP.

