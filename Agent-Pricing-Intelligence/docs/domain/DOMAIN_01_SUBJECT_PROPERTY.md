# **DOMAIN MODEL**

## **Subject Property**

### **Purpose**

The Subject Property entity represents the residential property for which a pricing recommendation is being prepared.

This entity forms the central reference point for:

* comparable similarity evaluation

* pricing range generation

* adjustment reasoning

* confidence evaluation

* seller-facing narrative generation

All downstream pricing logic depends on the completeness and quality of this model.

---

### **Design Philosophy**

The Subject Property model must:

* capture decision-relevant characteristics

* balance completeness with usability

* support deterministic comparison logic

* support heuristic reasoning layers

* allow incomplete data with visible penalties

* preserve agent interpretation context

The model should not aim to represent every possible property attribute.  
 It should focus on attributes that materially influence pricing decisions.

---

### **Entity Definition**

**Entity Name:** SubjectProperty  
 **Entity Type:** Core Pricing Context Entity  
 **Lifecycle:** Created at session start → validated → snapshot locked → archived with session

---

### **Core Identity Fields**

* `subjectId`  
   Unique identifier for the subject property within the system.

* `sessionId`  
   Reference to the pricing session.

* `addressFull`  
   Full formatted address string.

* `municipality`  
   Local governing region or city.

* `submarket`  
   Agent-defined or system-defined neighborhood or micro-market.

* `propertyType`  
   Constrained category (e.g., Detached, Townhouse, Condo).

---

### **Structural Attributes**

* `livingAreaSqFt`  
   Interior finished living space.

* `lotSizeSqFt`  
   Land parcel size where applicable.

* `bedroomCount`  
   Total bedrooms.

* `bathroomCount`  
   Total bathrooms (may support half-bath granularity later).

* `yearBuilt`  
   Original construction year.

* `effectiveAge`  
   Adjusted age based on renovations or rebuild.

* `storiesCount`  
   Number of levels.

* `garageType`  
   Enum (None, Detached, Attached, Underground, Carport).

* `parkingSpaces`  
   Total usable parking.

---

### **Condition and Quality Attributes**

* `conditionTier`  
   Ordinal classification (e.g., Poor, Fair, Good, VeryGood, Excellent).

* `renovationLevel`  
   Structured category reflecting modernization scope.

* `interiorFinishQuality`  
   Relative material and workmanship tier.

* `mechanicalUpdates`  
   Structured indicator of major system updates.

* `energyEfficiencyFeatures`  
   Optional structured field.

These attributes inform adjustment reasoning and similarity scoring.

---

### **Layout and Functional Attributes**

* `layoutDesirability`  
   Agent-informed rating or structured indicator.

* `basementStatus`  
   Enum (None, Unfinished, PartiallyFinished, FullyFinished).

* `specialUseSpaces`  
   Structured list (e.g., Office, Suite, Workshop).

* `outdoorAmenityProfile`  
   Structured set (e.g., Deck, Patio, Pool).

These influence buyer perception modeling.

---

### **Location Attributes**

* `microLocationNotes`  
   Agent-provided qualitative context (e.g., backing onto green space).

* `proximityFactors`  
   Structured indicators (e.g., transit access, school proximity).

* `exposureOrientation`  
   Cardinal direction influence where relevant.

* `noiseOrNuisanceFactors`  
   Structured or qualitative.

Location context is often heuristic and must allow narrative interpretation.

---

### **Market Position Attributes**

* `listingIntentTimeline`  
   Desired sale timing constraint.

* `sellerRiskTolerance`  
   Ordinal indicator affecting pricing strategy framing.

* `pricingStrategyPreference`  
   Agent-defined initial strategic bias (e.g., Aggressive, Balanced, Conservative).

These fields influence recommendation framing but do not directly affect similarity scoring.

---

### **Data Completeness Indicators**

* `missingCriticalFieldsFlag`  
   Boolean indicating key missing attributes.

* `dataConfidenceScore`  
   Derived measure of subject profile reliability.

These directly influence the confidence engine.

---

### **Agent Interpretation Layer**

* `agentNotes`  
   Free-form structured notes.

* `agentConditionOverride`  
   Optional override of system-inferred condition tier.

* `agentFeatureHighlights`  
   List of features to emphasize.

This preserves tacit expertise within structured workflows.

---

### **Derived Metrics (System-Generated)**

* `normalizedLivingArea`  
   Standardized size metric for comp comparison.

* `effectiveConditionScore`  
   Combined indicator derived from condition inputs.

* `locationAttractivenessIndex`  
   Future composite metric.

* `uniquenessIndicator`  
   Derived signal for confidence penalty logic.

Derived metrics must remain traceable to source fields.

---

### **Validation Rules**

Minimum required fields:

* addressFull

* propertyType

* livingAreaSqFt

* bedroomCount

* bathroomCount

* conditionTier

* submarket

Soft-required fields may trigger confidence penalties if missing.

Validation must:

* block impossible values

* allow incomplete but flagged records

* preserve agent override capability

---

### **Relationships**

SubjectProperty relates to:

* PricingSession (1:1 per session instance)

* ComparableProperty (1:many comparison context)

* PricingRecommendation (1:1 downstream output)

* ConfidenceAssessment (1:1 derived)

* AgentReview (1:many interactions)

These relationships must be stable and auditable.

---

### **Lifecycle Notes**

Subject property data must:

* be editable during intake phase

* be locked once comp scoring begins

* create version snapshots if major overrides occur

* be archived with final session state

This ensures reproducibility of pricing reasoning.

---

### **Example Object (Conceptual)**

{  
 "subjectId": "SUBJ-10293",  
 "sessionId": "SES-7782",  
 "addressFull": "123 Maple Crescent NW",  
 "submarket": "Northwest Ridge",  
 "propertyType": "Detached",  
 "livingAreaSqFt": 1850,  
 "bedroomCount": 4,  
 "bathroomCount": 3,  
 "conditionTier": "VeryGood",  
 "renovationLevel": "Moderate",  
 "garageType": "Attached",  
 "parkingSpaces": 4,  
 "layoutDesirability": "High",  
 "microLocationNotes": "Backs onto park",  
 "listingIntentTimeline": "60\_days",  
 "sellerRiskTolerance": "Moderate"  
}  
---

### **Design Implications**

This model must:

* support both deterministic scoring and heuristic reasoning

* remain extensible without becoming bloated

* maintain clarity for engineering translation

* enable confidence evaluation penalties

* preserve agent interpretive input

SubjectProperty is the anchor entity of the pricing system.

---

### **Summary**

The Subject Property model captures the structured and contextual attributes necessary to:

* evaluate comparables

* generate pricing guidance

* assess confidence

* construct seller narratives

All pricing intelligence depends on this entity’s completeness and integrity.

