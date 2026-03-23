# **ADR 003**

## **Confidence-Governed Outputs**

### **Status**

Accepted

### **Date**

2026-03-XX

---

### **Context**

Residential pricing recommendations are inherently uncertain.

Uncertainty arises from:

* incomplete comparable data

* property uniqueness

* market volatility

* subjective buyer preferences

* timing effects

* data freshness variability

Traditional pricing tools often:

* present a single number

* hide uncertainty

* imply precision that does not exist

* treat confidence as a passive label

Agent Pricing Intelligence is designed as a high-trust decision-support system.  
 Therefore, uncertainty must not only be communicated — it must **actively govern system behavior.**

---

### **Decision**

System outputs will be **explicitly governed by confidence state**.

Confidence is not a visual indicator.  
 It directly controls:

* pricing recommendation framing

* allowed output language tone

* range width constraints

* workflow gating behavior

* advisory vs assertive system posture

* seller communication safeguards

Low confidence must change how the system behaves, not just what it displays.

---

### **Rationale**

#### **1\. Pricing precision is often overstated in real estate tools**

Automated valuation tools frequently:

* imply exactness

* hide weak evidence conditions

* present narrow estimates without justification

This can:

* mislead agents

* mislead sellers

* damage trust when outcomes diverge

Confidence-governed outputs ensure that weak evidence cannot be presented as strong guidance.

---

#### **2\. Behavioral governance reduces liability exposure**

If the system:

* adjusts tone

* expands ranges

* introduces caution

* blocks aggressive language

when confidence is low, it reduces risk of:

* perceived guarantees

* misinterpreted certainty

* unjustified pricing claims

This aligns with the product’s risk-aware architecture.

---

#### **3\. Professional workflows require uncertainty framing**

Listing agents already:

* discuss market uncertainty

* qualify pricing rationale

* adapt strategy based on evidence strength

Confidence-governed outputs support this existing behavior by:

* structuring uncertainty

* making evidence quality explicit

* guiding narrative framing

This strengthens agent trust in the system.

---

#### **4\. Confidence is a core product signal, not metadata**

Confidence should influence:

* whether a recommendation is considered “actionable”

* whether advisory mode is triggered

* whether output generation is allowed

* whether escalation workflows are required

Treating confidence as cosmetic would undermine its strategic value.

---

#### **5\. Early-stage system accuracy is imperfect**

During MVP:

* scoring models will evolve

* calibration will be ongoing

* data coverage will vary

Confidence-governed behavior allows the system to:

* degrade gracefully

* remain useful even when imperfect

* avoid overclaiming capability

---

### **Consequences**

#### **Positive**

* stronger trust posture

* safer seller communication

* more realistic pricing framing

* reduced perception of false precision

* better alignment with professional judgment

* safer early-stage product deployment

#### **Negative**

* more complex output logic

* additional validation requirements

* potential friction for agents seeking definitive answers

* requires careful UX design to avoid confusion

---

### **Alternatives Considered**

#### **Confidence as informational label only**

Rejected because:

* does not change system behavior

* allows unsafe outputs in weak evidence cases

* reduces credibility when challenged

#### **Binary confidence model (confident / not confident)**

Rejected because:

* oversimplifies uncertainty spectrum

* limits nuanced output control

* reduces calibration flexibility

#### **Hidden confidence internal to system**

Rejected because:

* reduces transparency

* weakens agent trust

* prevents agent judgment alignment

---

### **Alignment With System Design**

This decision directly informs:

* confidence engine architecture

* FSM transition rules

* output generation policies

* language validation rules

* pricing recommendation structure

* review workflow gating

* audit logging requirements

It is a core design constraint.

---

### **Future Review**

Confidence-governed behavior may evolve as:

* calibration improves

* historical performance data accumulates

* model-assisted scoring becomes more robust

* new confidence dimensions are introduced

However, confidence as a behavioral governor is expected to remain a permanent architectural principle.

---

### **Summary**

Agent Pricing Intelligence treats confidence as a **system control signal**, not a cosmetic label.

Outputs must:

* adapt to uncertainty

* communicate evidence strength honestly

* avoid overstated precision

* remain safe for professional use

This design choice strengthens:

* trust

* defensibility

* usability

* long-term product credibility

