# **FSM — PRICING SESSION**

## **Agent Pricing Intelligence**

### **Purpose**

This finite state machine defines the lifecycle of a single pricing session from initial creation through final approval and archival.

A pricing session represents the structured process an agent follows when preparing a pricing recommendation for a specific property.

This FSM ensures that:

* all required reasoning steps occur in the correct sequence

* confidence is evaluated before outputs are finalized

* agent review is mandatory

* unsafe or incomplete sessions are blocked

* system behavior is deterministic and auditable

This FSM governs the primary runtime workflow of the MVP.

---

### **State Definitions**

#### **SESSION\_CREATED**

A new pricing session has been initiated.

Entry conditions:

* agent creates session

* subject property identifier provided

System responsibilities:

* initialize session state

* create audit trail record

Exit conditions:

* subject intake begins

---

#### **SUBJECT\_INTAKE\_IN\_PROGRESS**

Agent inputs structured details about the subject property.

Required data categories include:

* structural attributes

* condition and renovation notes

* unique features

* micro-location context

System responsibilities:

* validate required fields

* flag missing critical data

Exit conditions:

* minimum required subject profile completed

---

#### **SUBJECT\_VALIDATED**

Subject property data has passed validation thresholds.

Validation checks include:

* required field completion

* basic plausibility checks

* internal consistency checks

System responsibilities:

* lock subject baseline snapshot

* enable comparable ingestion

Exit conditions:

* comparable candidate set loaded

---

#### **COMP\_SET\_LOADED**

Candidate comparable properties have been ingested.

Sources may include:

* agent-provided comp list

* imported listing dataset

* manually entered comparables

System responsibilities:

* normalize comp data

* prepare for filtering and scoring

Exit conditions:

* comp scoring initiated

---

#### **COMP\_SET\_SCORED**

Comparable properties have been evaluated using deterministic rules and similarity scoring.

System responsibilities:

* apply recency and proximity filters

* compute similarity metrics

* identify potential outliers

* produce ranked comp list

Exit conditions:

* agent review of comp set required

---

#### **COMP\_SET\_REVIEWED**

Agent reviews ranked comparables.

Agent may:

* accept primary comp set

* remove irrelevant comps

* add additional comps

* adjust comp parameters

System responsibilities:

* log comp overrides

* update scoring context if needed

Exit conditions:

* adjustment reasoning initiated

---

#### **ADJUSTMENT\_REASONING\_READY**

System identifies key differences between subject and selected comparables.

System responsibilities:

* highlight material differentiators

* categorize adjustment drivers

* avoid presenting false precision adjustments

Exit conditions:

* pricing recommendation generation begins

---

#### **PRICE\_RANGE\_GENERATED**

System produces pricing strategy outputs.

Outputs include:

* probable pricing range

* stretch pricing band

* conservative pricing band

* stagnation risk indicators

System responsibilities:

* ensure outputs align with comp evidence

* avoid point-estimate framing

Exit conditions:

* confidence evaluation triggered

---

#### **CONFIDENCE\_EVALUATED**

System calculates confidence band for recommendation.

Confidence factors include:

* comp sufficiency

* comp similarity distribution

* data freshness

* subject uniqueness

* missing data penalties

System responsibilities:

* assign confidence band

* generate confidence rationale

Exit conditions:

* agent review required

---

#### **AGENT\_REVIEW\_REQUIRED**

System pauses for agent validation of recommendation.

Agent may:

* accept recommendation

* modify assumptions

* adjust pricing ranges

* revise comp selection

System responsibilities:

* capture review decision

* enforce override logging

Exit conditions:

* output drafting begins

---

#### **AGENT\_OVERRIDE\_APPLIED**

Agent has modified one or more recommendation components.

Override categories include:

* comp adjustments

* pricing range changes

* assumption modifications

System responsibilities:

* record override reasons

* update session audit record

Exit conditions:

* output drafting begins

---

#### **OUTPUT\_DRAFTED**

System generates agent-facing and seller-facing draft outputs.

Outputs include:

* pricing rationale summary

* comp evidence summary

* confidence disclosure

* strategic positioning narrative

System responsibilities:

* apply trust language policy

* reflect override status

Exit conditions:

* agent final approval required

---

#### **OUTPUT\_APPROVED**

Agent approves client-facing outputs.

System responsibilities:

* finalize output artifacts

* lock session state

Exit conditions:

* session archived

---

#### **SESSION\_ARCHIVED**

Pricing session is completed and stored.

System responsibilities:

* retain full reasoning trail

* enable future analysis and calibration

This is a terminal state.

---

#### **SESSION\_BLOCKED**

Session cannot proceed due to insufficient or unsafe conditions.

Blocking conditions include:

* insufficient comp evidence

* critical missing subject data

* extreme property uniqueness

* unreliable confidence calculation

System responsibilities:

* inform agent of blocking cause

* provide remediation guidance

Exit conditions:

* remediation completed or session abandoned

---

### **Transition Rules**

Key required transitions include:

* subject validation must occur before comp scoring

* comp review must occur before pricing generation

* confidence evaluation must occur before output drafting

* agent approval must occur before seller-facing outputs

* blocked sessions must not produce recommendations

These transitions enforce trust-safe workflow progression.

---

### **Failure / Edge Cases**

Potential failure scenarios include:

* agent provides incomplete subject data

* comp dataset is too small or inconsistent

* pricing engine produces conflicting signals

* confidence cannot be calculated reliably

* agent attempts to bypass review stage

The system must handle these deterministically.

---

### **Audit Requirements**

The system must retain:

* subject input snapshot

* comp selection changes

* scoring outputs

* pricing recommendation history

* confidence band drivers

* override actions

* approval timestamps

This enables defensibility and future model calibration.

---

### **Session Summary**

A pricing session progresses through:

data intake → comp reasoning → pricing generation → confidence evaluation → agent review → output approval → archival.

This structured lifecycle ensures that pricing recommendations remain:

* explainable

* defensible

* confidence-aware

* professionally controlled

