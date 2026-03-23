# **DOMAIN MODEL**

## **Comparable Property**

### **Purpose**

The Comparable Property entity represents a candidate or approved market reference property used to help evaluate the subject property’s pricing position.

A comparable property is not merely a listing record.  
 Within this system, it is a structured evidence object that contributes to:

* market positioning

* subject-vs-comp reasoning

* comp ranking and tiering

* pricing recommendation generation

* confidence evaluation

This entity must support both raw market data storage and system-derived evaluative fields.

---

### **Design Philosophy**

The Comparable Property model must:

* preserve raw market facts

* support normalization into a canonical structure

* allow system scoring and tiering

* allow agent review and override

* retain inclusion or exclusion rationale

* support auditability across the pricing session lifecycle

The model should distinguish clearly between:

* source facts

* normalized values

* derived similarity metrics

* review outcomes

This separation is critical for trust and system debugging.

---

### **Entity Definition**

**Entity Name:** ComparableProperty  
 **Entity Type:** Pricing Evidence Entity  
 **Lifecycle:** Ingested → normalized → filtered → scored → reviewed → approved/rejected → archived with session snapshot

---

### **Core Identity Fields**

* `compId`  
   Unique identifier for the comparable within the system.

* `sessionId`  
   Reference to the pricing session.

* `subjectId`  
   Reference to the subject property being evaluated.

* `sourceRecordId`  
   Identifier from external or imported listing source, if available.

* `sourceType`  
   Origin of comp data. Example values may include MLS, manual entry, import, or external feed.

* `addressFull`  
   Full comparable property address.

* `municipality`  
   City or governing region.

* `submarket`  
   Neighborhood or micro-market label.

---

### **Market Status Fields**

* `listingStatus`  
   Enum indicating state such as Sold, Active, Pending, Expired, Withdrawn.

* `listPrice`  
   Original or current listing price, depending on status.

* `soldPrice`  
   Final sale price if available.

* `closeDate`  
   Closing date for sold properties.

* `daysOnMarket`  
   Market exposure duration.

* `priceReductionCount`  
   Number of meaningful listing price reductions, if available.

* `priceReductionAmount`  
   Total reduction magnitude, if available.

These fields support market evidence interpretation and recommendation context.

---

### **Structural Attribute Fields**

* `propertyType`  
   Must align with subject property class for primary comp use.

* `livingAreaSqFt`  
   Finished living area.

* `lotSizeSqFt`  
   Parcel size where applicable.

* `bedroomCount`  
   Total bedrooms.

* `bathroomCount`  
   Total bathrooms.

* `yearBuilt`  
   Original construction year.

* `effectiveAge`  
   Adjusted age if known.

* `storiesCount`  
   Number of levels.

* `garageType`  
   Parking structure category.

* `parkingSpaces`  
   Number of usable spaces.

These fields drive similarity scoring and comp suitability evaluation.

---

### **Condition and Quality Fields**

* `conditionTier`  
   Ordinal condition classification.

* `renovationLevel`  
   Category for modernization scope.

* `interiorFinishQuality`  
   Relative quality of finishes.

* `mechanicalUpdates`  
   Structured update signals.

* `basementStatus`  
   Enum for basement completion state.

These are important for adjustment reasoning and outlier detection.

---

### **Location and Context Fields**

* `distanceFromSubjectKm`  
   Computed geographic distance from the subject property.

* `microLocationNotes`  
   Qualitative notes about specific siting or local context.

* `proximityFactors`  
   Structured access or amenity indicators.

* `exposureOrientation`  
   Relevant directional feature if available.

* `noiseOrNuisanceFactors`  
   Known negative locational attributes.

These fields support localized nuance in comp relevance.

---

### **Source Quality and Data Integrity Fields**

* `isNormalized`  
   Boolean indicating whether raw record has been transformed to canonical format.

* `missingFieldCount`  
   Count of non-trivial missing fields.

* `dataQualityFlag`  
   Structured quality status such as Valid, Partial, Weak, or Invalid.

* `manualEntryFlag`  
   Indicates whether the comp was manually entered.

* `sourceFreshnessDate`  
   Date associated with source freshness or import freshness.

These fields help confidence logic and auditability.

---

### **Derived Similarity and Scoring Fields**

* `similarityScoreOverall`  
   Composite system-generated similarity score.

* `similarityScoreSize`  
   Sub-score for square footage alignment.

* `similarityScoreAge`  
   Sub-score for age alignment.

* `similarityScoreLocation`  
   Sub-score for geographic and submarket alignment.

* `similarityScoreCondition`  
   Sub-score for condition and finish alignment.

* `similarityScoreLayout`  
   Sub-score for layout and functional similarity where supported.

* `recencyScore`  
   Score reflecting how recent the comp is.

* `outlierFlag`  
   Boolean indicating anomaly suspicion.

* `outlierReasonCodes`  
   Structured reason list for flagged outliers.

These must remain clearly marked as system-derived rather than source facts.

---

### **Review and Workflow Fields**

* `compTier`  
   Enum such as Primary, Secondary, Watchlist, Excluded.

* `inclusionStatus`  
   Enum such as Suggested, Approved, Rejected, AgentAdded, AgentRemoved.

* `inclusionReasonSummary`  
   Short explanation for why the comp is useful.

* `exclusionReasonSummary`  
   Reason for exclusion when applicable.

* `agentReviewNotes`  
   Agent comments about comp relevance.

* `agentOverrideFlag`  
   Indicates whether the comp’s workflow status differs from the system baseline.

These fields support human-in-the-loop review and explainability.

---

### **Adjustment Context Fields**

* `keyDifferences`  
   Structured list of subject-vs-comp differences.

* `adjustmentDrivers`  
   Structured list of pricing-relevant deltas such as larger lot, upgraded kitchen, inferior location, finished basement, and so on.

* `adjustmentDirectionSummary`  
   Narrative indication of whether the comp likely supports upward, downward, or neutral pricing interpretation relative to subject.

These are critical for turning raw comps into reasoning inputs.

---

### **Validation Rules**

Minimum fields required for usable comp evaluation:

* addressFull

* listingStatus

* propertyType

* livingAreaSqFt

* bedroomCount

* bathroomCount

* submarket or usable proximity reference

For sold comps intended as primary evidence, the following are also strongly required:

* soldPrice

* closeDate

Validation must allow incomplete comps to exist in the candidate pool, but weak data must reduce eligibility and confidence.

---

### **Relationships**

ComparableProperty relates to:

* SubjectProperty (many-to-one comparison context)

* PricingSession (many-to-one session scope)

* PricingRecommendation (many comps contribute to one recommendation)

* ConfidenceAssessment (approved comp set quality influences confidence)

* AgentReview (comp-specific review actions)

These relationships must support snapshotting and audit logs.

---

### **Lifecycle Notes**

A comparable property may move through several workflow stages:

1. Raw candidate ingestion

2. Canonical normalization

3. Rule-based filtering

4. Similarity scoring

5. Outlier review

6. Tier assignment

7. Agent approval or rejection

8. Session archival

A comp’s final approved or rejected status must be preserved in session history.

---

### **Example Object (Conceptual)**

{  
 "compId": "COMP-4882",  
 "sessionId": "SES-7782",  
 "subjectId": "SUBJ-10293",  
 "sourceType": "MLS",  
 "addressFull": "145 Maple Crescent NW",  
 "submarket": "Northwest Ridge",  
 "listingStatus": "Sold",  
 "listPrice": 689900,  
 "soldPrice": 682500,  
 "closeDate": "2026-02-14",  
 "daysOnMarket": 18,  
 "propertyType": "Detached",  
 "livingAreaSqFt": 1795,  
 "bedroomCount": 4,  
 "bathroomCount": 3,  
 "yearBuilt": 2012,  
 "conditionTier": "VeryGood",  
 "garageType": "Attached",  
 "parkingSpaces": 4,  
 "distanceFromSubjectKm": 0.6,  
 "similarityScoreOverall": 0.88,  
 "compTier": "Primary",  
 "inclusionStatus": "Approved",  
 "inclusionReasonSummary": "Strong nearby recent sale with similar size, age, and finish level.",  
 "keyDifferences": \[  
   "Slightly smaller lot",  
   "No park backing"  
 \],  
 "adjustmentDirectionSummary": "Supports slightly higher positioning for the subject."  
}  
---

### **Design Implications**

This model must support:

* evidence quality analysis

* transparent comp ranking

* human override tracking

* structured pricing reasoning

* future ML feature extraction

It is not enough to store comp data as a simple imported row.  
 The product needs a comp-as-evidence model.

---

### **Summary**

The Comparable Property entity captures both:

* raw market facts

* system interpretation state

This dual structure allows the system to transform market listings into defensible pricing evidence.

