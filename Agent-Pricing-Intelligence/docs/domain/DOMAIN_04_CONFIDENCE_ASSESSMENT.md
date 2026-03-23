# **DOMAIN MODEL**

## **Confidence Assessment**

### **Purpose**

The Confidence Assessment entity represents the system’s structured evaluation of how reliable, sufficient, and defensible a pricing recommendation is for a specific session state.

This entity does not measure whether a recommendation is optimistic or conservative.  
 It measures how much trust the system should place in the evidence supporting that recommendation.

The purpose of this model is to ensure that confidence is:

* explicit

* explainable

* computable

* auditable

* behavior-driving

This entity is central to the product’s trust posture.

---

### **Design Philosophy**

The Confidence Assessment model must:

* reflect evidence quality rather than recommendation preference

* be based on structured inputs, not vague intuition

* support both categorical output and detailed explanation

* influence downstream workflow behavior

* support safe degradation in low-confidence scenarios

* preserve calibration data for future refinement

Confidence must be treated as a first-class system artifact rather than a display-only attribute.

---

### **Entity Definition**

**Entity Name:** ConfidenceAssessment  
 **Entity Type:** Trust and Recommendation Governance Entity  
 **Lifecycle:** Calculated → explained → attached to recommendation → reviewed → archived with session

---

### **Core Identity Fields**

* `confidenceAssessmentId`  
   Unique identifier for the confidence assessment.

* `sessionId`  
   Reference to the pricing session.

* `subjectId`  
   Reference to the subject property.

* `recommendationId`  
   Reference to the associated pricing recommendation version.

* `generatedAt`  
   Timestamp of confidence calculation.

* `generatedBy`  
   Source of generation, typically System.

These fields ensure the confidence object is tied to a specific recommendation state.

---

### **Final Confidence Fields**

* `confidenceBand`  
   Enum: `High`, `Moderate`, `Low`

* `confidenceScoreNormalized`  
   Optional normalized numeric score, such as 0.00 to 1.00, used internally for ranking or calibration.

* `confidenceSummary`  
   Plain-language explanation of the overall confidence assessment.

* `confidenceInterpretationMode`  
   Structured signal describing how downstream outputs should behave, such as `Standard`, `Cautious`, `AdvisoryOnly`, or `Blocked`.

These fields control both explanation and system behavior.

---

### **Evidence Quality Component Fields**

* `freshnessScore`  
   Measures how recent the approved comp evidence is.

* `sufficiencyScore`  
   Measures whether enough usable evidence exists.

* `similarityQualityScore`  
   Measures how well the approved comps align with the subject property.

* `marketStabilityScore`  
   Optional measure of how stable or interpretable current market conditions appear.

* `dataCompletenessScore`  
   Measures how complete and usable subject and comp data are.

These components form the structured base of the confidence calculation.

---

### **Penalty and Adjustment Fields**

* `uniquenessPenalty`  
   Penalizes confidence when the subject property is materially unusual relative to the comp set.

* `missingDataPenalty`  
   Penalizes confidence when critical fields are absent or uncertain.

* `overrideDivergencePenalty`  
   Penalizes confidence when agent overrides materially diverge from the system baseline.

* `scarcityPenalty`  
   Penalizes confidence when too few strong comps exist.

* `conflictPenalty`  
   Penalizes confidence when evidence signals are internally inconsistent.

These fields make the model suitable for real-world nuance rather than simplistic scoring.

---

### **Diagnostic Explanation Fields**

* `strongestConfidenceDrivers`  
   Structured list of the factors most supporting confidence.

* `largestConfidenceRisks`  
   Structured list of the factors most weakening confidence.

* `criticalUnknowns`  
   Missing or ambiguous factors that materially affect certainty.

* `caveatFlags`  
   Structured list of warning labels that downstream outputs should respect.

* `recommendedAgentInterpretation`  
   Plain-language advice on how the agent should treat the recommendation.

These fields help make confidence explainable and actionable.

---

### **Behavioral Control Fields**

* `allowStandardRecommendationLanguage`  
   Boolean controlling whether normal recommendation tone is allowed.

* `requireAdvisoryMode`  
   Boolean indicating whether downstream outputs must shift into advisory mode.

* `allowSellerFacingOutput`  
   Boolean controlling whether seller-facing output generation may proceed.

* `requireAdditionalReview`  
   Boolean indicating whether an extra review checkpoint is needed.

* `recommendSessionBlock`  
   Boolean indicating whether the system believes output should be blocked.

These fields make the confidence entity operational, not just descriptive.

---

### **Input Snapshot Fields**

These fields preserve the evidence basis used at calculation time.

* `approvedPrimaryCompCount`  
   Number of approved primary comps.

* `approvedSecondaryCompCount`  
   Number of secondary comps.

* `medianCompRecencyDays`  
   Median recency of approved sold comps.

* `avgSimilarityScore`  
   Average overall similarity score of approved comps.

* `subjectDataMissingFieldCount`  
   Number of material subject fields missing.

* `overrideCount`  
   Number of meaningful overrides applied before confidence calculation.

* `extremeUniquenessFlag`  
   Boolean indicating materially unusual subject profile.

These fields support reproducibility and future analysis.

---

### **Review and Audit Fields**

* `agentReviewedFlag`  
   Indicates whether the agent has reviewed the confidence output.

* `agentDisagreedFlag`  
   Indicates whether the agent materially disagreed with the confidence assessment.

* `agentConfidenceCommentary`  
   Optional agent note on confidence appropriateness.

* `finalizedFlag`  
   Indicates whether this confidence assessment is locked for the current recommendation version.

These fields preserve the human-in-the-loop relationship to confidence.

---

### **Validation Rules**

Required fields for a valid confidence object:

* `confidenceAssessmentId`

* `sessionId`

* `recommendationId`

* `generatedAt`

* `confidenceBand`

* `confidenceSummary`

Validation must enforce:

* confidence band must be present before seller-facing output

* `requireAdvisoryMode` must be true when confidence band is `Low`

* `recommendSessionBlock` cannot be false in hard-block scenarios

* component scores and penalties must be within defined ranges

* explanation fields must not be empty when confidence is `Low`

The system should fail safely if confidence cannot be computed credibly.

---

### **Relationships**

ConfidenceAssessment relates to:

* SubjectProperty

* PricingSession

* PricingRecommendation

* Approved ComparableProperty set

* AgentReview

* SellerOutputArtifact

These relationships ensure confidence is grounded in a specific evidence state and recommendation version.

---

### **Lifecycle Notes**

A confidence assessment is typically created after:

1. subject validation

2. comp approval

3. pricing recommendation generation

It may then be:

4. reviewed by the agent

5. used to control output tone

6. used to activate advisory mode or blocking logic

7. archived with the session

If major overrides occur after confidence generation, a new confidence version should typically be created.

---

### **Example Object (Conceptual)**

{  
 "confidenceAssessmentId": "CONF-9011",  
 "sessionId": "SES-7782",  
 "subjectId": "SUBJ-10293",  
 "recommendationId": "REC-2201",  
 "generatedAt": "2026-03-20T14:36:00Z",  
 "generatedBy": "System",  
 "confidenceBand": "Moderate",  
 "confidenceScoreNormalized": 0.67,  
 "confidenceSummary": "The recommendation is supported by a strong nearby comp set, but confidence is moderated by limited direct matches for the subject’s park-backing micro-location.",  
 "confidenceInterpretationMode": "Cautious",  
 "freshnessScore": 0.82,  
 "sufficiencyScore": 0.74,  
 "similarityQualityScore": 0.78,  
 "dataCompletenessScore": 0.91,  
 "uniquenessPenalty": 0.12,  
 "missingDataPenalty": 0.00,  
 "overrideDivergencePenalty": 0.00,  
 "scarcityPenalty": 0.08,  
 "conflictPenalty": 0.03,  
 "strongestConfidenceDrivers": \[  
   "Three strong recent nearby sold comparables",  
   "Good alignment in size, age, and finish level"  
 \],  
 "largestConfidenceRisks": \[  
   "Limited direct matches for park-backing lots"  
 \],  
 "criticalUnknowns": \[\],  
 "caveatFlags": \[  
   "Micro-location premium may be harder to isolate precisely"  
 \],  
 "recommendedAgentInterpretation": "Use the recommended range confidently, but explain that the subject’s lot orientation introduces some judgment-based premium interpretation.",  
 "allowStandardRecommendationLanguage": true,  
 "requireAdvisoryMode": false,  
 "allowSellerFacingOutput": true,  
 "requireAdditionalReview": false,  
 "recommendSessionBlock": false,  
 "approvedPrimaryCompCount": 3,  
 "approvedSecondaryCompCount": 2,  
 "medianCompRecencyDays": 34,  
 "avgSimilarityScore": 0.81,  
 "subjectDataMissingFieldCount": 0,  
 "overrideCount": 0,  
 "extremeUniquenessFlag": false,  
 "agentReviewedFlag": false,  
 "agentDisagreedFlag": false,  
 "finalizedFlag": false  
}  
---

### **Design Implications**

This model ensures that confidence becomes:

* a structured object

* a system behavior controller

* an audit artifact

* a calibration target

* a trust safeguard

It prevents confidence from being treated as vague decoration.

---

### **Summary**

The Confidence Assessment entity captures the structured basis for how much trust the system should place in a pricing recommendation.

It supports:

* transparent uncertainty handling

* downstream tone control

* advisory mode behavior

* auditability

* future calibration and backtesting

This entity is central to making the product professionally credible.

