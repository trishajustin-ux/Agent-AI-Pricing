# **ADR 002**

## **Deterministic Core with LLM Assistance**

### **Status**

Accepted

### **Date**

2026-03-XX

---

### **Context**

Agent Pricing Intelligence is intended to support high-trust residential pricing decisions.

Modern AI systems often rely heavily on generative models for:

* analysis

* decision-making

* reasoning

* output generation

However, this product must operate in an environment where:

* decisions must be explainable

* outputs must be auditable

* confidence must be explicitly governed

* liability risk must be managed

* workflow order must be enforced

* agent authority must be preserved

This requires a clear architectural stance on how AI models are used.

---

### **Decision**

The system will be designed with a **deterministic core decision layer**, with the LLM used only as an **interpretation and communication layer**.

This means:

* comparable filtering, scoring, and tiering are deterministic

* pricing band calculation is deterministic

* confidence assessment is deterministic

* workflow transitions are deterministic

* approval gating is deterministic

* audit logging is deterministic

The LLM may assist with:

* summarizing structured reasoning

* drafting agent-facing explanations

* drafting seller-facing narratives

* adapting tone based on confidence state

* highlighting missing information

The LLM must never act as the primary source of pricing truth.

---

### **Rationale**

#### **1\. Pricing decisions must be reconstructable**

The system must support:

* post-hoc explanation

* audit review

* backtesting

* calibration

* agent trust

A deterministic core ensures that given the same:

* subject snapshot

* comp snapshot

* configuration

the same recommendation can be reproduced.

Model-driven reasoning without structured constraints undermines this requirement.

---

#### **2\. Generative models introduce uncontrolled variability**

LLMs may:

* vary phrasing

* shift emphasis

* reinterpret inputs

* introduce subtle reasoning differences

This variability is acceptable for communication, but not for core pricing calculations.

Using LLMs as decision engines would introduce:

* inconsistency

* hidden logic

* reduced debuggability

---

#### **3\. Trust posture requires explicit confidence governance**

Confidence must be:

* calculated

* explainable

* tied to structured evidence quality

* used to control output behavior

If confidence were implicitly inferred by a model, it would become difficult to:

* enforce advisory modes

* block unsafe recommendations

* maintain consistent trust framing

A deterministic confidence engine is therefore required.

---

#### **4\. Human review must remain meaningful**

If the LLM performed:

* comp selection

* pricing band determination

* confidence assignment

then agent review would become:

* superficial

* difficult to challenge

* poorly grounded in structured reasoning

By keeping core logic deterministic, agent review remains:

* understandable

* actionable

* defensible

---

#### **5\. Early-stage product stability is improved**

A deterministic core allows:

* faster debugging

* clearer unit testing

* simpler regression detection

* incremental improvement of scoring logic

* safer MVP iteration

Heavy reliance on opaque model reasoning would slow development learning cycles.

---

### **Consequences**

#### **Positive**

* strong auditability

* reproducible recommendations

* clearer testing strategy

* easier trust calibration

* controlled LLM risk surface

* maintainable system architecture

#### **Negative**

* slower perceived “AI sophistication”

* more engineering effort in scoring and confidence logic

* requires disciplined prompt boundary enforcement

* limits use of fully model-driven analysis approaches early on

---

### **Alternatives Considered**

#### **Model-driven pricing recommendation engine**

Rejected because:

* difficult to audit

* difficult to explain precisely

* harder to validate deterministically

* higher hallucination risk

* weaker confidence governance

#### **Hybrid scoring where LLM influences numeric outputs**

Rejected because:

* blurs responsibility boundaries

* complicates debugging

* introduces subtle non-determinism

* weakens testability

#### **LLM-only narrative plus implicit reasoning approach**

Rejected because:

* produces attractive but ungrounded outputs

* conflicts with agent-first professional trust posture

* increases liability risk

---

### **Alignment With System Design**

This decision informs:

* domain model design (structured recommendation entity)

* confidence engine design

* FSM governance rules

* LLM boundary architecture

* testing strategy

* output validation requirements

* audit logging expectations

It is one of the core philosophical constraints of the system.

---

### **Future Review**

This decision may be revisited when:

* extensive performance data exists

* calibration frameworks are mature

* model-assisted scoring can be tightly constrained

* deterministic scaffolding remains in control

However, even in future versions, fully opaque decision-making is unlikely to be acceptable for this product category.

---

### **Summary**

Agent Pricing Intelligence will use AI as an **augmentation layer for explanation and communication**, while maintaining a **deterministic decision core**.

This ensures that the system remains:

* trustworthy

* auditable

* testable

* professionally defensible

* aligned with agent workflows

