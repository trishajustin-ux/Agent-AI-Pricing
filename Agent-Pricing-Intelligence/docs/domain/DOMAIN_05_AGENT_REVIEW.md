# **DOMAIN MODEL**

## **Agent Review**

### **Purpose**

The Agent Review entity represents the structured human review process applied to a pricing session’s system-generated outputs.

This entity exists to preserve the product’s human-in-the-loop design principle.  
 It records how the agent interacted with:

* comparable selection

* pricing recommendation

* confidence assessment

* seller-facing draft outputs

The purpose of this entity is to ensure that agent judgment is:

* explicit

* auditable

* structured

* version-aware

* usable for downstream system calibration

This entity formalizes the fact that the final pricing recommendation remains under professional human control.

---

### **Design Philosophy**

The Agent Review model must:

* preserve agent authority

* capture review outcomes explicitly

* distinguish between acceptance and override

* require reasoning for material deviations

* support multiple review events within one session

* maintain traceability across recommendation versions

This model should not treat review as a simple approval checkbox.  
 It is a structured collaboration layer between the agent and the system.

---

### **Entity Definition**

**Entity Name:** AgentReview  
 **Entity Type:** Human Validation and Override Entity  
 **Lifecycle:** Created when review begins → updated through override actions → finalized at approval or rejection → archived with session

---

### **Core Identity Fields**

* `agentReviewId`  
   Unique identifier for the review record.

* `sessionId`  
   Reference to the pricing session.

* `subjectId`  
   Reference to the subject property.

* `recommendationId`  
   Reference to the pricing recommendation version under review.

* `confidenceAssessmentId`  
   Reference to the associated confidence assessment version.

* `reviewStartedAt`  
   Timestamp when review began.

* `reviewFinalizedAt`  
   Timestamp when review concluded.

* `reviewerUserId`  
   Identifier for the reviewing agent.

These fields tie the review artifact to a precise session and recommendation state.

---

### **Review Status Fields**

* `reviewStatus`  
   Enum such as `Pending`, `InProgress`, `AcceptedAsIs`, `Modified`, `Rejected`, `Blocked`, `ApprovedForOutput`.

* `finalApprovalGranted`  
   Boolean indicating whether the agent has granted final approval.

* `sellerOutputApproved`  
   Boolean indicating whether seller-facing material is approved for use.

* `additionalReviewRequired`  
   Boolean indicating whether unresolved concerns remain.

These fields define the high-level lifecycle state of the review.

---

### **Recommendation Alignment Fields**

* `acceptedSystemRecommendationAsIs`  
   Boolean indicating whether the recommendation was accepted without change.

* `materialDivergenceFlag`  
   Boolean indicating whether the final approved recommendation materially differs from the system baseline.

* `divergenceSummary`  
   Human-readable explanation of the main differences between the system recommendation and final approved version.

* `agentConfidenceAgreement`  
   Enum such as `Agree`, `PartiallyAgree`, `Disagree`.

These fields help the product understand how closely agent judgment aligns with system logic.

---

### **Comparable Override Fields**

* `compOverrideApplied`  
   Boolean indicating whether the agent changed the approved comparable set.

* `compAddedIds`  
   List of comp IDs manually added by the agent.

* `compRemovedIds`  
   List of comp IDs removed by the agent.

* `compTierChanges`  
   Structured list of tier promotions or demotions.

* `compOverrideReason`  
   Narrative summary of why comp changes were made.

These fields capture one of the most important sources of expert intervention.

---

### **Assumption Override Fields**

* `assumptionOverrideApplied`  
   Boolean indicating whether reasoning assumptions were changed.

* `assumptionChanges`  
   Structured list of assumption modifications, such as condition reinterpretation or micro-location premium adjustments.

* `assumptionOverrideReason`  
   Explanation of why assumption changes were necessary.

These fields preserve nuanced expert judgment that may not be fully modeled by deterministic logic.

---

### **Pricing Override Fields**

* `priceOverrideApplied`  
   Boolean indicating whether the agent modified system-generated price bands or strategy.

* `originalProbableRangeLow`  
   Snapshot of original system value.

* `originalProbableRangeHigh`  
   Snapshot of original system value.

* `finalProbableRangeLow`  
   Final agent-approved value.

* `finalProbableRangeHigh`  
   Final agent-approved value.

* `originalRecommendedStrategyType`  
   Original system strategy.

* `finalRecommendedStrategyType`  
   Final agent-approved strategy.

* `priceOverrideReason`  
   Explanation of pricing changes.

These fields preserve the most direct human intervention on the core product output.

---

### **Confidence Review Fields**

* `confidenceReviewedFlag`  
   Boolean indicating whether the confidence assessment was actively reviewed.

* `confidenceOverrideRequested`  
   Boolean indicating whether the agent believed the confidence framing should be reconsidered.

* `confidenceReviewCommentary`  
   Agent notes regarding confidence appropriateness.

These fields help distinguish disagreement with recommendation content from disagreement with trust framing.

---

### **Seller Output Review Fields**

* `sellerNarrativeEditedFlag`  
   Boolean indicating whether seller-facing language was edited.

* `sellerNarrativeEditSummary`  
   Short explanation of substantive edits.

* `sellerOutputApprovalCommentary`  
   Optional notes on why seller-facing output was approved, rejected, or modified.

These fields support safe communication workflows and tone refinement.

---

### **Reason Capture Fields**

* `overrideReasonRequiredFlag`  
   Boolean indicating whether the system required explicit justification for changes.

* `overrideReasonCompletenessStatus`  
   Enum such as `Complete`, `Partial`, `Missing`.

* `reviewNotes`  
   General review notes.

These fields support defensibility and future calibration.

---

### **Process Metrics Fields**

* `reviewCycleCount`  
   Number of review-edit cycles in the session.

* `timeInReviewSeconds`  
   Duration of review activity.

* `regenerationCount`  
   Number of times the agent requested updated outputs during review.

These fields are useful for UX tuning and identifying friction points.

---

### **Validation Rules**

Required fields for a valid finalized review object:

* `agentReviewId`

* `sessionId`

* `recommendationId`

* `reviewStatus`

* `reviewStartedAt`

Required fields for approval state:

* `finalApprovalGranted`

* `reviewFinalizedAt`

Validation must enforce:

* material overrides require reason capture

* `ApprovedForOutput` cannot occur without explicit final approval

* seller-facing approval cannot occur before recommendation review

* rejected review states must include commentary or reason code

* review must be tied to a specific recommendation version

---

### **Relationships**

AgentReview relates to:

* PricingSession

* SubjectProperty

* PricingRecommendation

* ConfidenceAssessment

* ComparableProperty set

* SellerOutputArtifact

These relationships ensure that human review can be reconstructed against the exact system state that was reviewed.

---

### **Lifecycle Notes**

An AgentReview typically progresses through:

1. review creation when recommendation enters review stage

2. one or more override actions

3. reason capture for material changes

4. optional regenerated recommendation review

5. final approval, rejection, or block

6. archival with session

A session may include more than one review artifact if recommendation versions change substantially.

---

### **Example Object (Conceptual)**

{  
 "agentReviewId": "REV-4402",  
 "sessionId": "SES-7782",  
 "subjectId": "SUBJ-10293",  
 "recommendationId": "REC-2201",  
 "confidenceAssessmentId": "CONF-9011",  
 "reviewStartedAt": "2026-03-20T14:40:00Z",  
 "reviewFinalizedAt": "2026-03-20T14:51:00Z",  
 "reviewerUserId": "AGENT-11",  
 "reviewStatus": "Modified",  
 "finalApprovalGranted": true,  
 "sellerOutputApproved": true,  
 "acceptedSystemRecommendationAsIs": false,  
 "materialDivergenceFlag": true,  
 "divergenceSummary": "Agent widened upper probable range slightly due to stronger-than-usual park-backing appeal in this micro-market.",  
 "agentConfidenceAgreement": "PartiallyAgree",  
 "compOverrideApplied": false,  
 "assumptionOverrideApplied": true,  
 "assumptionChanges": \[  
   "Increased weight assigned to park-backing lot premium"  
 \],  
 "assumptionOverrideReason": "Local buyer demand for park-backing lots has been stronger than reflected by the available direct comp set.",  
 "priceOverrideApplied": true,  
 "originalProbableRangeLow": 679000,  
 "originalProbableRangeHigh": 699000,  
 "finalProbableRangeLow": 679000,  
 "finalProbableRangeHigh": 705000,  
 "originalRecommendedStrategyType": "Balanced",  
 "finalRecommendedStrategyType": "Balanced",  
 "priceOverrideReason": "Slight upward expansion justified by micro-location premium judgment.",  
 "confidenceReviewedFlag": true,  
 "confidenceOverrideRequested": false,  
 "sellerNarrativeEditedFlag": true,  
 "sellerNarrativeEditSummary": "Added stronger explanation of lot positioning advantage.",  
 "overrideReasonRequiredFlag": true,  
 "overrideReasonCompletenessStatus": "Complete",  
 "reviewNotes": "System recommendation was directionally correct; final range adjusted modestly for local nuance.",  
 "reviewCycleCount": 2,  
 "timeInReviewSeconds": 660,  
 "regenerationCount": 1  
}  
---

### **Design Implications**

This model ensures that human review becomes:

* a formal product artifact

* an audit record

* a trust safeguard

* a calibration signal

* a future learning source

It prevents agent judgment from disappearing into undocumented edits.

---

### **Summary**

The Agent Review entity captures how the agent:

* evaluated the system

* accepted or changed recommendations

* approved client-facing outputs

* documented professional reasoning

This closes the loop between system intelligence and human authority.

