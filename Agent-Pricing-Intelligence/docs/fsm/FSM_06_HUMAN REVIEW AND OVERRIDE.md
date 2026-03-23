# **FSM — HUMAN REVIEW AND OVERRIDE**

## **Agent Pricing Intelligence**

### **Purpose**

This finite state machine governs how agents review, modify, and override system-generated pricing intelligence.

Because pricing decisions are ultimately the responsibility of the agent, the system must support structured human intervention without compromising auditability or system integrity.

This FSM ensures that:

* agent autonomy is preserved

* overrides are explicitly captured

* system recommendations remain traceable

* manual decisions become future learning signals

* unsafe bypass behavior is prevented

This FSM governs the interaction between human judgment and system intelligence.

---

### **Scope**

This FSM covers:

* review of system-generated comp sets

* review of pricing recommendations

* review of confidence assessments

* manual adjustment of assumptions

* manual modification of pricing ranges

* override reason capture

* final approval signaling

This FSM does not:

* generate pricing logic

* compute similarity scores

* assign confidence bands

It governs the **human validation layer**.

---

### **Inputs**

Primary inputs include:

* system-generated comp set

* pricing recommendation outputs

* confidence assessment results

* adjustment reasoning summary

* seller-facing draft outputs

---

### **Outputs**

Primary outputs include:

* override actions log

* override reason metadata

* final approved recommendation snapshot

* divergence indicators between system and agent

* calibration signals for future improvement

---

### **State Definitions**

#### **REVIEW\_PENDING**

System has produced outputs requiring agent review.

Entry conditions:

* comp set ranked

* pricing recommendation generated

* confidence evaluated

System responsibilities:

* notify agent that review is required

* prevent downstream finalization

Exit conditions:

* agent begins review

---

#### **RECOMMENDATION\_ACCEPTED**

Agent accepts system recommendation without modification.

System responsibilities:

* mark recommendation as system-aligned

* record acceptance timestamp

* allow progression to output drafting

Exit conditions:

* output workflow continues

---

#### **COMP\_OVERRIDE\_APPLIED**

Agent modifies the comparable set.

Examples:

* removes a suggested comp

* adds an external comp

* reclassifies comp tier

System responsibilities:

* log override action

* capture reason code or note

* trigger downstream recalculation if required

Exit conditions:

* return to comp or pricing workflow

---

#### **ASSUMPTION\_OVERRIDE\_APPLIED**

Agent modifies underlying reasoning assumptions.

Examples:

* reinterprets renovation quality

* adjusts perceived micro-location desirability

* alters strategic positioning logic

System responsibilities:

* record assumption change

* capture justification

* propagate changes to recommendation logic

Exit conditions:

* updated recommendation generated

---

#### **PRICE\_OVERRIDE\_APPLIED**

Agent adjusts recommended pricing range or strategy.

Examples:

* shifts pricing band upward

* narrows pricing range

* changes strategic framing

System responsibilities:

* record magnitude and direction of change

* capture reasoning

* flag divergence from system baseline

Exit conditions:

* proceed to output drafting

---

#### **OVERRIDE\_REASON\_CAPTURED**

System ensures all material overrides include justification.

Required capture elements may include:

* override category

* reasoning note

* confidence level of agent

* contextual explanation

System responsibilities:

* enforce reason capture for major deviations

* allow lightweight notes for minor adjustments

Exit conditions:

* final approval possible

---

#### **FINAL\_APPROVAL\_GRANTED**

Agent confirms that the recommendation is ready for client-facing output.

System responsibilities:

* lock final recommendation state

* mark session as agent-validated

* enable seller output FSM

This is a success terminal state.

---

#### **REVIEW\_BLOCKED**

Review cannot proceed safely.

Blocking conditions may include:

* incomplete upstream workflows

* missing confidence evaluation

* unresolved comp set approval

* conflicting override states

System responsibilities:

* notify agent

* require resolution before continuation

Exit conditions:

* remediation or session termination

---

### **Transition Rules**

Key transitions include:

* `REVIEW_PENDING -> RECOMMENDATION_ACCEPTED` when agent approves without changes

* `REVIEW_PENDING -> COMP_OVERRIDE_APPLIED` when comp modifications occur

* `REVIEW_PENDING -> ASSUMPTION_OVERRIDE_APPLIED` when reasoning adjustments occur

* `REVIEW_PENDING -> PRICE_OVERRIDE_APPLIED` when pricing changes occur

* any override state \-\> `OVERRIDE_REASON_CAPTURED` when justification required

* `OVERRIDE_REASON_CAPTURED -> FINAL_APPROVAL_GRANTED` when review complete

Any state may transition to `REVIEW_BLOCKED` if prerequisites fail.

---

### **Business Rules**

#### **1\. Agent always has final authority**

System recommendations are advisory.

#### **2\. Overrides must be visible**

Silent modification undermines trust and calibration.

#### **3\. Major overrides require justification**

Ensures auditability and learning potential.

#### **4\. Override frequency signals system gaps**

High override frequency may indicate product weaknesses.

#### **5\. Final approval must be explicit**

Implicit approval is not allowed.

---

### **Failure / Edge Cases**

Potential edge scenarios include:

* agent repeatedly overrides system logic in same pattern

* agent bypasses structured comp review

* agent applies extreme pricing change without rationale

* agent partially reviews outputs

* conflicting override signals exist

* override invalidates confidence logic

System must resolve or block safely.

---

### **Telemetry and Audit Needs**

System should log:

* override type

* override magnitude

* override reason

* session stage when override occurred

* final alignment vs divergence status

* time spent in review phase

* number of override cycles

This data supports:

* system calibration

* product improvement

* user behavior understanding

* future machine learning opportunities

---

### **Design Implications**

This FSM ensures:

* human judgment remains central

* system intelligence remains transparent

* product learns from expert decisions

* liability posture remains defensible

* agent trust is preserved

Overrides are not failure.  
 They are structured collaboration signals.

---

### **Summary**

Human review progresses through:

review pending → override or acceptance → reason capture → final approval.

This structured interaction creates a safe and learnable decision environment.

