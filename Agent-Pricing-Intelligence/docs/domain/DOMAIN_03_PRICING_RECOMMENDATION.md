# **DOMAIN MODEL**

## **Pricing Recommendation**

### **Purpose**

The Pricing Recommendation entity represents the structured pricing guidance produced by the system for a given subject property and approved comparable set.

This entity is the formal output of the pricing reasoning workflow.  
 It is not intended to represent a guaranteed market value or exact expected sale price.

Instead, it captures a defensible, confidence-aware pricing strategy recommendation based on:

* subject property characteristics

* approved comparable evidence

* adjustment reasoning

* market positioning logic

* risk framing

This entity must support both internal decision workflows and client-safe communication workflows.

---

### **Design Philosophy**

The Pricing Recommendation model must:

* represent strategy, not just valuation

* avoid false precision

* preserve traceability to supporting evidence

* support multiple pricing bands

* support confidence-aware communication

* remain reviewable and overrideable by the agent

* support future backtesting against actual outcomes

The entity should be designed as a structured recommendation object rather than a single numeric field.

---

### **Entity Definition**

**Entity Name:** PricingRecommendation  
 **Entity Type:** Core Decision Output Entity  
 **Lifecycle:** Generated → reviewed → optionally overridden → approved → archived with session

---

### **Core Identity Fields**

* `recommendationId`  
   Unique identifier for the pricing recommendation.

* `sessionId`  
   Reference to the pricing session.

* `subjectId`  
   Reference to the subject property.

* `versionNumber`  
   Version index for recommendation revisions within the same session.

* `generatedAt`  
   Timestamp when the recommendation was produced.

* `generatedBy`  
   Source of recommendation generation, such as System, AgentAdjusted, or AgentManual.

These fields support versioning, auditability, and override tracking.

---

### **Core Pricing Band Fields**

* `probableRangeLow`  
   Lower bound of the most defensible pricing range.

* `probableRangeHigh`  
   Upper bound of the most defensible pricing range.

* `conservativeRangeLow`  
   Lower anchor for a safer pricing strategy.

* `conservativeRangeHigh`  
   Upper anchor for a safer pricing strategy.

* `stretchRangeLow`  
   Lower anchor for a more aggressive or aspirational strategy.

* `stretchRangeHigh`  
   Upper anchor for a more aggressive or aspirational strategy.

These fields allow the system to frame strategy options rather than a single point estimate.

---

### **Strategy Framing Fields**

* `recommendedStrategyType`  
   Enum such as Conservative, Balanced, Aggressive, AdvisoryOnly.

* `recommendedListBand`  
   Suggested band within the overall pricing structure for initial listing posture.

* `strategyNarrativeSummary`  
   Short explanation of why the strategy is appropriate.

* `positioningIntent`  
   Narrative label such as attract attention, maximize early activity, test upper demand, or reduce stagnation risk.

These fields help translate numeric output into agent-usable strategy.

---

### **Risk and Outcome Framing Fields**

* `stagnationRiskLevel`  
   Ordinal indicator such as Low, Moderate, High.

* `multipleOfferPotential`  
   Ordinal or probability band indicating potential for competitive offer activity.

* `negotiationFlexibilityIndicator`  
   Structured signal about expected room for negotiation.

* `pricingSensitivityFlag`  
   Indicates whether small pricing shifts may materially impact response.

These fields help the agent understand not only where to price, but how the market may react.

---

### **Evidence Support Fields**

* `supportingPrimaryCompIds`  
   List of approved primary comparable IDs.

* `supportingSecondaryCompIds`  
   List of approved secondary comparable IDs.

* `keyRecommendationDrivers`  
   Structured list of the strongest reasons supporting the recommendation.

* `keyUncertaintyDrivers`  
   Structured list of the main reasons the recommendation may be less stable.

These fields maintain evidence linkage and support explainability.

---

### **Adjustment Reasoning Fields**

* `adjustmentSummary`  
   Structured summary of major subject-vs-comp differences that influenced recommendation framing.

* `positiveAdjustmentDrivers`  
   Features supporting stronger pricing relative to comps.

* `negativeAdjustmentDrivers`  
   Features constraining stronger pricing relative to comps.

* `neutralOrMixedDrivers`  
   Features with ambiguous or limited pricing impact.

These fields preserve the reasoning layer rather than only the conclusion.

---

### **Communication Control Fields**

* `confidenceBand`  
   High, Moderate, or Low, copied from the confidence engine snapshot.

* `confidenceSummary`  
   Plain-language explanation of recommendation confidence.

* `languageToneProfile`  
   Structured output tone control such as AssertiveMeasured, BalancedCautious, AdvisoryOnly.

* `sellerSafeNarrativeApproved`  
   Boolean indicating whether client-facing narrative may proceed.

These fields link the recommendation to trust-safe output generation.

---

### **Review and Override Fields**

* `agentReviewedFlag`  
   Indicates whether the recommendation has been reviewed by the agent.

* `agentApprovedFlag`  
   Indicates whether final recommendation has been approved.

* `overrideAppliedFlag`  
   Indicates whether the final recommendation differs from the original system-generated recommendation.

* `overrideSummary`  
   High-level explanation of changes made by the agent.

* `finalRecommendationStatus`  
   Enum such as Draft, Reviewed, Approved, Blocked, Archived.

These fields support human-in-the-loop control.

---

### **Outcome Tracking Fields**

These may be optional in early MVP but should be designed now for future backtesting:

* `actualListPrice`  
   Final listing price used in market.

* `actualSalePrice`  
   Final sale price if applicable.

* `actualDaysOnMarket`  
   Final market time.

* `actualOutcomeCapturedAt`  
   Timestamp of outcome entry.

These fields support product improvement and calibration.

---

### **Validation Rules**

Required fields for a valid recommendation object:

* recommendationId

* sessionId

* subjectId

* probableRangeLow

* probableRangeHigh

* recommendedStrategyType

* confidenceBand

* generatedAt

Validation must enforce:

* lower bounds cannot exceed upper bounds

* pricing ranges must be internally coherent

* confidence band must exist before seller-safe output

* strategy type must align with trust rules in low-confidence cases

The system should block recommendation approval if required coherence checks fail.

---

### **Relationships**

PricingRecommendation relates to:

* SubjectProperty (many-to-one over time, one active per session version)

* PricingSession (one-to-many versions possible within a session)

* ComparableProperty (many supporting evidence links)

* ConfidenceAssessment (one recommendation tied to one confidence snapshot)

* AgentReview (review and override workflow)

* SellerOutputArtifact (downstream communication object)

These relationships must support versioning and audit traceability.

---

### **Lifecycle Notes**

A recommendation may pass through several stages:

1. Initial generation

2. Internal review

3. Possible override

4. Regeneration or version increment

5. Final approval

6. Seller output enablement

7. Archival

8. Outcome attachment for backtesting

Version history must be preserved so the system can distinguish:

* original system recommendation

* modified recommendation

* final approved recommendation

---

### **Example Object (Conceptual)**

{  
 "recommendationId": "REC-2201",  
 "sessionId": "SES-7782",  
 "subjectId": "SUBJ-10293",  
 "versionNumber": 1,  
 "generatedAt": "2026-03-20T14:35:00Z",  
 "generatedBy": "System",  
 "probableRangeLow": 679000,  
 "probableRangeHigh": 699000,  
 "conservativeRangeLow": 669000,  
 "conservativeRangeHigh": 684000,  
 "stretchRangeLow": 699000,  
 "stretchRangeHigh": 715000,  
 "recommendedStrategyType": "Balanced",  
 "recommendedListBand": "679000-689000",  
 "strategyNarrativeSummary": "Evidence supports a balanced launch strategy that remains competitive while protecting against early stagnation.",  
 "stagnationRiskLevel": "Moderate",  
 "multipleOfferPotential": "Moderate",  
 "supportingPrimaryCompIds": \["COMP-4882", "COMP-4920", "COMP-5011"\],  
 "keyRecommendationDrivers": \[  
   "Strong nearby recent sold evidence",  
   "Subject benefits from superior lot positioning",  
   "Condition and finish align with upper comp tier"  
 \],  
 "keyUncertaintyDrivers": \[  
   "Limited number of fully comparable park-backing homes"  
 \],  
 "confidenceBand": "Moderate",  
 "confidenceSummary": "The evidence is strong but not perfect due to subject micro-location advantages with limited direct matches.",  
 "languageToneProfile": "BalancedCautious",  
 "agentReviewedFlag": false,  
 "agentApprovedFlag": false,  
 "overrideAppliedFlag": false,  
 "finalRecommendationStatus": "Draft"  
}  
---

### **Design Implications**

This model ensures that pricing guidance is represented as:

* a structured strategy object

* an auditable recommendation

* a confidence-qualified output

* a reviewable and overrideable artifact

This is much stronger than storing a single recommended price field.

---

### **Summary**

The Pricing Recommendation entity captures the system’s strategic pricing output in a form that supports:

* agent decision-making

* seller communication

* auditability

* override workflows

* future performance calibration

It is the central decision artifact of the product.

