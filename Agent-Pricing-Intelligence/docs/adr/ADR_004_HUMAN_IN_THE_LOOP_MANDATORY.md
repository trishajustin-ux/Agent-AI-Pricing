# **ADR 004**

## **Human-in-the-Loop Mandatory Governance**

### **Status**

Accepted

### **Date**

2026-03-XX

---

### **Context**

Agent Pricing Intelligence is designed to assist residential pricing decisions that:

* affect real financial outcomes

* involve imperfect information

* require professional judgment

* can expose agents to reputational and legal risk

AI-assisted systems in decision-critical domains must determine whether human oversight is:

* optional

* configurable

* situational

* or mandatory

The product must define the structural role of the human decision-maker.

---

### **Decision**

Human review and approval will be **mandatory for all actionable outputs**.

This includes:

* pricing recommendations

* pricing strategy framing

* seller-facing communication

* material overrides to system outputs

The system will:

* require explicit agent approval before outputs are considered final

* record approval events as structured artifacts

* block automated finalization without human confirmation

* maintain clear separation between system suggestion and agent decision

Human-in-the-loop governance is a permanent architectural constraint.

---

### **Rationale**

#### **1\. Pricing is not purely computational**

Residential pricing involves:

* property condition nuance

* seller psychology

* buyer demand dynamics

* negotiation expectations

* listing strategy considerations

Even with strong structured analysis, professional interpretation remains necessary.

Mandatory human review preserves this reality.

---

#### **2\. Professional accountability must remain clear**

Listing agents are:

* accountable to clients

* responsible for pricing advice

* required to exercise professional judgment

If the system were allowed to produce final outputs autonomously, it could:

* blur responsibility boundaries

* create perceived automation of professional judgment

* increase legal exposure

Human approval ensures accountability remains properly aligned.

---

#### **3\. Trust is strengthened when AI is clearly assistive**

Agents are more likely to trust and adopt a system that:

* supports their decision process

* does not attempt to replace their authority

* allows them to adjust outputs

* records their reasoning transparently

Mandatory review reinforces the product’s positioning as an augmentation tool.

---

#### **4\. Workflow integrity requires explicit checkpoints**

The FSM-driven workflow includes key decision points:

* comp approval

* recommendation review

* override application

* seller output approval

These checkpoints must be explicit to ensure:

* auditability

* decision traceability

* controlled progression

Removing mandatory review would weaken workflow governance.

---

#### **5\. Early-stage systems require structured human validation**

During MVP and early iterations:

* scoring logic will evolve

* calibration will improve

* edge cases will surface

Mandatory human involvement provides a safety layer while system maturity develops.

---

### **Consequences**

#### **Positive**

* stronger professional trust alignment

* reduced liability risk

* clearer accountability structure

* improved audit trail quality

* safer handling of uncertain scenarios

* better user adoption potential

#### **Negative**

* slightly slower workflow completion

* additional UX complexity

* reduced automation perception

* potential friction for users seeking fully automated outputs

---

### **Alternatives Considered**

#### **Optional human review**

Rejected because:

* allows unsafe automation paths

* weakens audit integrity

* increases risk of misinterpreted system authority

#### **Configurable review requirement**

Rejected because:

* introduces inconsistent governance

* complicates product behavior

* increases support and liability complexity

#### **Fully autonomous recommendation system**

Rejected because:

* conflicts with agent-first strategy

* undermines professional accountability

* increases trust and regulatory risk

---

### **Alignment With System Design**

This decision directly influences:

* FSM transition rules

* review module architecture

* audit logging requirements

* output generation gating

* confidence governance mechanisms

* domain model design for approvals

* testing strategy priorities

Human-in-the-loop governance is a structural system feature, not a UI preference.

---

### **Future Review**

This decision may be revisited if:

* system performance becomes demonstrably superior to manual workflows

* regulatory frameworks evolve to support automated decision tools

* professional acceptance of AI-driven pricing shifts significantly

However, even in future versions, full removal of human oversight is unlikely for this domain.

---

### **Summary**

Agent Pricing Intelligence is designed as a **human-augmented decision system**.

All actionable outputs must be:

* reviewed

* approved

* and attributable to a professional agent

This ensures the system remains:

* trustworthy

* defensible

* aligned with real-world pricing practice

