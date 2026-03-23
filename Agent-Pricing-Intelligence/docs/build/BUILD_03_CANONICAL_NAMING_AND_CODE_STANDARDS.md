# **BUILD**

## **Canonical Naming and Code Standards**

### **Purpose**

This document defines the canonical naming conventions and code standards for the MVP of Agent Pricing Intelligence.

Its purpose is to ensure that:

* code remains consistent across modules

* domain concepts are named predictably

* files are easy to locate

* generated code follows stable patterns

* architecture boundaries stay clear

* future refactoring burden is reduced

This document applies to:

* folders

* files

* TypeScript types

* Zod schemas

* Prisma models

* services

* utility functions

* events

* tests

* prompt identifiers

---

## **Guiding Principles**

### **1\. Prefer clarity over cleverness**

Names should be obvious and descriptive.

### **2\. Keep domain terms stable**

If a concept is defined in docs, reuse the same term in code.

### **3\. Use one concept \= one name**

Do not call the same thing “session” in one place and “job” or “run” elsewhere.

### **4\. Separate entity names from workflow names**

Entities represent stored state. Workflows represent behavior.

### **5\. Keep naming machine-friendly and human-readable**

The code should be easy for both developers and GPT to follow.

---

## **Canonical Domain Terms**

These terms should be treated as official system vocabulary.

* `PricingSession`

* `SubjectProperty`

* `ComparableProperty`

* `ComparableSetSnapshot`

* `PricingRecommendation`

* `ConfidenceAssessment`

* `AgentReview`

* `SellerOutputArtifact`

* `AuditEvent`

Do not create alternative synonyms unless there is a very strong reason.

### **Avoid synonyms like:**

* `PropertyProfile` when you mean `SubjectProperty`

* `Comp` as the primary entity name instead of `ComparableProperty`

* `Valuation` when you mean `PricingRecommendation`

* `ConfidenceScorecard` when you mean `ConfidenceAssessment`

Shortened internal variables are acceptable, but canonical entity names should remain stable.

---

## **Folder Naming Standards**

Use **lowercase kebab-case** for documentation folders and **lowercase simple names** for code module folders.

### **Docs folders**

docs/  
 product/  
 fsm/  
 domain/  
 architecture/  
 adr/  
 build/

### **Code module folders**

src/modules/  
 session/  
 subject/  
 comparable/  
 pricing/  
 confidence/  
 review/  
 output/  
 audit/  
 llm/

### **Shared folders**

src/shared/  
 types/  
 utils/  
 config/

Do not use inconsistent folder names like:

* `SessionModule`

* `pricing-engine`

* `CompLogic`

* `misc`

---

## **File Naming Standards**

### **Documentation files**

Use uppercase category prefix \+ descriptive snake-style title.

Examples:

* `FSM_02_PRICING_SESSION.md`

* `DOMAIN_04_CONFIDENCE_ASSESSMENT.md`

* `ARCH_03_DATA_FLOW_AND_STATE_BOUNDARIES.md`

* `ADR_005_MODULAR_MONOLITH_MVP_ARCHITECTURE.md`

* `BUILD_02_FIRST_SPRINT_TASK_MAP.md`

### **Code files**

Use lowercase dot-separated naming.

Examples:

* `session.types.ts`

* `session.schema.ts`

* `session.service.ts`

* `session.repository.ts`

* `session.transitions.ts`

* `comparable.scoring.ts`

* `confidence.policy.ts`

* `output.validator.ts`

### **Test files**

Mirror the code file name and append `.test.ts`

Examples:

* `session.service.test.ts`

* `subject.schema.test.ts`

* `comparable.scoring.test.ts`

Do not use vague names like:

* `helpers.ts`

* `stuff.ts`

* `logic.ts`

* `temp.ts`

---

## **TypeScript Naming Standards**

### **Types and interfaces**

Use **PascalCase**.

Examples:

* `PricingSession`

* `SubjectPropertyInput`

* `ComparablePropertyRecord`

* `PricingRecommendationVersion`

* `ConfidenceBand`

* `AuditEventPayload`

### **Type aliases**

Use PascalCase and prefer meaningful suffixes where useful.

Examples:

* `SessionStatus`

* `ReviewStatus`

* `OutputToneProfile`

* `CompTier`

* `PricingStrategyType`

### **Enums**

Prefer string unions or Zod enums for most app-level logic.  
 If using TypeScript enums, keep names PascalCase.

Examples:

* `SessionStatus`

* `ConfidenceBand`

---

## **Variable and Function Naming Standards**

### **Variables**

Use **camelCase**.

Examples:

* `sessionId`

* `subjectSnapshot`

* `approvedCompSet`

* `confidenceBand`

* `overrideReason`

### **Functions**

Use **camelCase** and begin with a verb.

Examples:

* `createSession`

* `getSessionById`

* `validateSubjectInput`

* `scoreComparable`

* `generatePricingRecommendation`

* `calculateConfidenceAssessment`

* `recordAuditEvent`

* `approveSellerOutput`

### **Boolean variables**

Use names that read clearly as true/false.

Examples:

* `isApproved`

* `isBlocked`

* `hasMissingCriticalFields`

* `requiresAdvisoryMode`

* `allowSellerFacingOutput`

Avoid unclear booleans like:

* `done`

* `flag`

* `statusOk`

---

## **Schema Naming Standards**

### **Zod schemas**

Use **PascalCase** variable names ending in `Schema`.

Examples:

* `PricingSessionSchema`

* `SubjectPropertyInputSchema`

* `ComparablePropertySchema`

* `ConfidenceAssessmentSchema`

### **Input vs stored entity schema distinction**

When relevant, separate:

* `SubjectPropertyInputSchema`

* `SubjectPropertySnapshotSchema`

This prevents confusion between:

* incoming form/API payloads

* stored versioned artifacts

### **Prisma models**

Use PascalCase singular nouns.

Examples:

* `PricingSession`

* `SubjectPropertySnapshot`

* `ComparableProperty`

* `PricingRecommendation`

* `ConfidenceAssessment`

* `AgentReview`

* `SellerOutputArtifact`

* `AuditEvent`

---

## **Service Naming Standards**

Each module should prefer a small set of clear service files.

Examples:

* `session.service.ts`

* `subject.service.ts`

* `comparable.service.ts`

* `pricing.service.ts`

* `confidence.service.ts`

If a module grows, split by responsibility:

Examples:

* `comparable.scoring.ts`

* `comparable.normalization.ts`

* `comparable.filters.ts`

* `output.validator.ts`

* `output.generator.ts`

Do not create files with overlapping unclear ownership.

---

## **Repository and Persistence Naming Standards**

If using a repository/data-access layer, use:

* `session.repository.ts`

* `subject.repository.ts`

* `audit.repository.ts`

Repository functions should be persistence-oriented, not business-logic-oriented.

Examples:

* `insertSession`

* `findSessionById`

* `updateSessionStatus`

* `insertAuditEvent`

Avoid putting business intent in repository names like:

* `approveSessionRecommendation`

* `calculateCompScore`

Those belong in services, not repositories.

---

## **Event Naming Standards**

Audit and workflow events should use stable uppercase snake-case strings.

Examples:

* `SESSION_CREATED`

* `SUBJECT_CREATED`

* `SUBJECT_UPDATED`

* `COMP_SET_APPROVED`

* `RECOMMENDATION_GENERATED`

* `CONFIDENCE_GENERATED`

* `OVERRIDE_APPLIED`

* `SELLER_OUTPUT_APPROVED`

* `SESSION_ARCHIVED`

### **Event payload type names**

Use PascalCase ending in `EventPayload`.

Examples:

* `SessionCreatedEventPayload`

* `SubjectUpdatedEventPayload`

---

## **Status Naming Standards**

Statuses should be explicit and finite.

### **Session status examples**

* `SESSION_CREATED`

* `SUBJECT_INTAKE_IN_PROGRESS`

* `SUBJECT_VALIDATED`

* `COMP_SET_APPROVED`

* `REVIEW_PENDING`

* `OUTPUT_APPROVED`

* `SESSION_ARCHIVED`

### **Review status examples**

* `Pending`

* `InProgress`

* `AcceptedAsIs`

* `Modified`

* `Rejected`

* `ApprovedForOutput`

Do not use vague statuses like:

* `Open`

* `Done`

* `Readyish`

* `State3`

---

## **Snapshot and Version Naming Standards**

Because versioning matters in this system, use `Snapshot` and `Version` intentionally.

### **Use `Snapshot` for evidence-state captures**

Examples:

* `SubjectPropertySnapshot`

* `ComparableSetSnapshot`

### **Use `Version` for generated artifacts that may evolve**

Examples:

* `PricingRecommendationVersion`

* `SellerOutputVersion`

If you choose not to include `Version` in the model name itself, still use it in field names and logic consistently.

Examples:

* `versionNumber`

* `sourceRecommendationVersionId`

---

## **API and Handler Naming Standards**

If using route handlers or server actions, keep names aligned to business actions.

Examples:

* `createPricingSession`

* `saveSubjectProperty`

* `approveComparableSet`

* `generatePricingRecommendation`

* `calculateConfidence`

* `submitAgentReview`

* `approveSellerOutput`

Avoid route action names like:

* `handleData`

* `runAnalysis`

* `submitThing`

---

## **UI Component Naming Standards**

Use PascalCase for React components.

Examples:

* `SubjectPropertyForm`

* `ComparableReviewTable`

* `PricingRecommendationCard`

* `ConfidenceSummaryPanel`

* `AgentReviewForm`

* `SellerOutputPreview`

### **Component naming rule**

Name components after what they render, not where they live.

Avoid:

* `PageBody`

* `ContainerOne`

* `MainThing`

---

## **Constants Naming Standards**

Use **UPPER\_SNAKE\_CASE** for static constants.

Examples:

* `MIN_PRIMARY_COMP_COUNT`

* `MAX_ALLOWED_COMP_DISTANCE_KM`

* `LOW_CONFIDENCE_THRESHOLD`

* `DEFAULT_RECOMMENDATION_TONE`

For grouped config objects, use PascalCase type \+ camelCase variable.

Examples:

* `sessionConfig`

* `confidencePolicyConfig`

---

## **Prompt Naming Standards**

Prompt contracts should use uppercase snake-case with version suffix.

Examples:

* `AGENT_SUMMARY_V1`

* `SELLER_PRICING_RATIONALE_V1`

* `ADJUSTMENT_EXPLANATION_V1`

* `MISSING_INFORMATION_CAVEAT_V1`

Prompt builder functions should be verb-based.

Examples:

* `buildAgentSummaryPrompt`

* `buildSellerPricingRationalePrompt`

---

## **Error Naming Standards**

Use clear error names that describe the actual failure.

Examples:

* `InvalidSessionTransitionError`

* `SubjectValidationError`

* `ComparableNormalizationError`

* `ConfidenceCalculationError`

* `SellerOutputPolicyError`

Avoid generic errors like:

* `BadRequestError` everywhere

* `GeneralError`

* `OopsError`

---

## **Test Naming Standards**

Test descriptions should describe behavior, not implementation trivia.

Good examples:

* `creates a session and records an audit event`

* `rejects a subject property with missing required fields`

* `prevents seller output before confidence assessment exists`

* `requires an override reason for material pricing changes`

Bad examples:

* `works correctly`

* `test session service`

* `should pass`

---

## **Commenting Standards**

Use comments sparingly and only when they add meaning not obvious from code.

### **Good uses of comments**

* explain non-obvious guard logic

* explain why a constraint exists

* explain trust-critical behavior

* link implementation choice to architecture rule

### **Avoid comments that restate code**

Bad:

// Increment count  
count++

Good:

// Recommendation versions must never be overwritten in place to preserve auditability.  
---

## **Code Organization Standards**

### **Preferred order inside files**

1. imports

2. constants

3. types/interfaces if local

4. schemas or helpers

5. main exported functions/classes

6. internal helpers

### **Function size guidance**

Prefer small to medium functions with clear names.  
 If a function is doing multiple distinct tasks, split it.

### **File size guidance**

When a file begins mixing:

* validation

* persistence

* business logic

* orchestration

split it.

---

## **Import Standards**

Prefer absolute or alias imports if configured cleanly.  
 If not, use relative imports carefully.

Keep imports grouped:

1. external libraries

2. internal shared imports

3. internal module imports

Avoid deep tangled relative imports where possible.

---

## **Anti-Patterns to Avoid**

Do not:

* invent alternate names for the same domain concept

* abbreviate critical entity names too aggressively

* mix singular and plural inconsistently

* create “misc” or “helpers” dumping-ground files

* blur service vs repository naming

* allow prompt names to be ad hoc

* use vague status strings

* hide version concepts in ambiguous field names

---

## **Naming Examples by Module**

### **Session module**

* `PricingSession`

* `SessionStatus`

* `createSession`

* `updateSessionStatus`

* `session.service.ts`

### **Subject module**

* `SubjectPropertyInput`

* `SubjectPropertySnapshot`

* `validateSubjectPropertyInput`

* `saveSubjectPropertySnapshot`

### **Comparable module**

* `ComparableProperty`

* `CompTier`

* `normalizeComparableProperty`

* `scoreComparableProperty`

* `approveComparableSet`

### **Pricing module**

* `PricingRecommendation`

* `PricingStrategyType`

* `generatePricingRecommendation`

### **Confidence module**

* `ConfidenceAssessment`

* `ConfidenceBand`

* `calculateConfidenceAssessment`

* `requiresAdvisoryMode`

### **Review module**

* `AgentReview`

* `ReviewStatus`

* `submitAgentReview`

* `recordOverrideReason`

### **Output module**

* `SellerOutputArtifact`

* `OutputToneProfile`

* `generateSellerOutputDraft`

* `validateSellerOutputPolicy`

---

## **Summary**

Agent Pricing Intelligence should use naming and code standards that are:

* explicit

* stable

* domain-aligned

* architecture-friendly

* easy to test

* easy for GPT to extend consistently

Consistency now will save major cleanup later.

