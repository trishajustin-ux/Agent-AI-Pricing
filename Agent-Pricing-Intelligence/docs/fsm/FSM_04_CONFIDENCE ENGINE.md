# **FSM — CONFIDENCE ENGINE**

## **Agent Pricing Intelligence**

### **Purpose**

This finite state machine defines how the system evaluates and assigns confidence to a pricing recommendation.

Confidence reflects the strength, sufficiency, and reliability of available evidence supporting a pricing strategy.

The purpose of this FSM is to ensure that:

* pricing recommendations are appropriately calibrated to evidence quality

* uncertainty is explicitly surfaced to the agent

* low-evidence scenarios trigger conservative system behavior

* output tone aligns with confidence level

* unsafe overconfidence is prevented

This FSM governs the transformation from structured pricing inputs into a confidence-qualified recommendation state.

---

### **Scope**

This FSM covers:

* evidence quality evaluation

* data sufficiency assessment

* freshness analysis

* similarity distribution assessment

* uniqueness penalties

* missing-data penalties

* assignment of confidence bands

* generation of confidence rationale

This FSM does not:

* generate pricing ranges

* modify comparable selection

* produce final seller-facing outputs

It evaluates the **strength of the recommendation**, not the recommendation itself.

---

### **Inputs**

Primary inputs include:

* approved comp set snapshot

* comp similarity score distribution

* comp count

* comp recency metrics

* subject property uniqueness indicators

* missing subject data indicators

* override intensity signals

* market stability indicators (if available)

---

### **Outputs**

Primary outputs include:

* confidence band (High / Moderate / Low)

* confidence rationale summary

* strongest evidence drivers

* weakest evidence areas

* caveat flags

* downstream tone-control signals

These outputs influence both system behavior and language generation.

---

### **State Definitions**

#### **CONFIDENCE\_PENDING**

Confidence evaluation has not yet begun.

Entry conditions:

* pricing ranges generated

* approved comp set available

System responsibilities:

* verify required evidence inputs exist

Exit conditions:

* freshness evaluation begins

---

#### **FRESHNESS\_SCORED**

The system evaluates how recent the comparable evidence is.

Key considerations:

* median recency of comps

* distribution of recency

* presence of stale evidence clusters

* time gap relative to current market phase

System responsibilities:

* assign freshness score

* flag stale data conditions

Exit conditions:

* sufficiency evaluation begins

---

#### **SUFFICIENCY\_SCORED**

The system evaluates whether enough comparable evidence exists.

Key considerations:

* number of primary comps

* number of secondary comps

* evidence density relative to property type

* geographic coverage of comps

System responsibilities:

* assign sufficiency score

* detect scarcity scenarios

Exit conditions:

* similarity quality evaluation begins

---

#### **SIMILARITY\_QUALITY\_SCORED**

The system evaluates how well comps align with the subject property.

Key considerations:

* average similarity score

* variance in similarity scores

* concentration of strong matches

* reliance on marginal comps

System responsibilities:

* assign similarity quality score

* detect overreliance on weak-fit comps

Exit conditions:

* uniqueness penalty assessment begins

---

#### **UNIQUENESS\_PENALTY\_APPLIED**

The system evaluates whether the subject property deviates significantly from typical comparables.

Indicators may include:

* unusual architectural style

* atypical lot characteristics

* extreme renovation profile

* rare micro-location attributes

* luxury or distressed outlier positioning

System responsibilities:

* apply uniqueness penalty factor

* adjust confidence trajectory

Exit conditions:

* missing-data penalty assessment begins

---

#### **MISSING\_DATA\_PENALTY\_APPLIED**

The system evaluates the impact of incomplete subject or comp data.

Examples:

* unknown renovation quality

* missing structural attributes

* unclear condition tier

* incomplete transaction context

System responsibilities:

* apply missing-data penalty

* flag critical unknowns

Exit conditions:

* override intensity evaluation begins

---

#### **OVERRIDE\_INTENSITY\_EVALUATED**

The system evaluates the degree to which the agent has overridden system suggestions.

Signals may include:

* multiple comp overrides

* significant pricing range changes

* manual inclusion of low-similarity comps

* rejection of high-similarity comps

System responsibilities:

* detect strong divergence from system baseline

* adjust confidence downward where appropriate

Exit conditions:

* confidence band assignment begins

---

#### **CONFIDENCE\_BAND\_ASSIGNED**

The system assigns a categorical confidence level.

Possible bands:

* HIGH

* MODERATE

* LOW

Assignment must reflect:

* cumulative evidence strength

* penalty adjustments

* override intensity

System responsibilities:

* determine final confidence band

* store confidence drivers

Exit conditions:

* confidence explanation generated

---

#### **CONFIDENCE\_EXPLAINED**

The system produces a structured explanation of the assigned confidence level.

Explanation must include:

* strongest supporting factors

* primary uncertainty drivers

* recommended interpretation guidance

* caveat requirements

System responsibilities:

* generate agent-readable rationale

* prepare downstream tone-control signals

This is the terminal state for the confidence FSM.

---

#### **CONFIDENCE\_BLOCKED**

Confidence cannot be safely calculated.

Blocking conditions include:

* insufficient comp evidence

* severe data incompleteness

* contradictory pricing signals

* extreme subject uniqueness

System responsibilities:

* flag inability to assign reliable confidence

* trigger low-confidence handling mode

Exit conditions:

* remediation or session degradation

---

### **Transition Rules**

Key transitions include:

* `CONFIDENCE_PENDING -> FRESHNESS_SCORED` when recency metrics available

* `FRESHNESS_SCORED -> SUFFICIENCY_SCORED` when comp count confirmed

* `SUFFICIENCY_SCORED -> SIMILARITY_QUALITY_SCORED` when similarity distribution known

* `SIMILARITY_QUALITY_SCORED -> UNIQUENESS_PENALTY_APPLIED` always

* `UNIQUENESS_PENALTY_APPLIED -> MISSING_DATA_PENALTY_APPLIED` always

* `MISSING_DATA_PENALTY_APPLIED -> OVERRIDE_INTENSITY_EVALUATED` if overrides exist

* `OVERRIDE_INTENSITY_EVALUATED -> CONFIDENCE_BAND_ASSIGNED` when penalty aggregation complete

* `CONFIDENCE_BAND_ASSIGNED -> CONFIDENCE_EXPLAINED` always

Any state may transition to `CONFIDENCE_BLOCKED` if minimum evaluability conditions fail.

---

### **Business Rules**

#### **1\. Confidence must reflect evidence, not system preference**

Confidence is derived from data quality, not from recommendation strength.

#### **2\. Confidence affects system tone**

High confidence allows stronger language; low confidence requires caution.

#### **3\. Confidence is independent of agent optimism**

Agent overrides do not automatically increase confidence.

#### **4\. Confidence must be visible**

Hidden confidence is equivalent to misleading certainty.

#### **5\. Low confidence suppresses aggressive pricing framing**

The system must not encourage high-risk pricing in weak-evidence scenarios.

---

### **Failure / Edge Cases**

Potential edge conditions include:

* strong comp similarity but extremely stale data

* sufficient comp count but highly divergent pricing signals

* agent overrides masking weak evidence

* unique luxury or distressed properties

* rapidly shifting market conditions

The system must err on the side of conservatism.

---

### **Telemetry and Audit Needs**

The system should log:

* freshness score

* sufficiency score

* similarity quality score

* uniqueness penalty magnitude

* missing-data penalty magnitude

* override intensity indicator

* final confidence band

* explanation text snapshot

This supports:

* future calibration

* model validation

* trust auditing

* product improvement

---

### **Design Implications**

This FSM ensures that:

* the product behaves responsibly in uncertain conditions

* confidence is treated as a first-class system state

* recommendation tone is controlled by evidence quality

* trust failures due to overconfidence are minimized

Confidence is a governance mechanism, not a cosmetic feature.

---

### **Summary**

Confidence evaluation progresses through:

freshness → sufficiency → similarity quality → uniqueness → missing data → override intensity → band assignment → explanation.

This structured evaluation enables safe, transparent pricing guidance.

