# **ADR 007**

## **FSM-Driven Workflow Governance**

### **Status**

Accepted

### **Date**

2026-03-XX

---

### **Context**

Agent Pricing Intelligence is a stateful decision-support system with workflow stages that must occur in a controlled order.

Examples include:

* subject intake before comp scoring

* comp approval before recommendation generation

* confidence evaluation before seller output

* agent review before final approval

* advisory mode activation when confidence is low

Without explicit workflow governance, the system risks:

* inconsistent user experience

* invalid state transitions

* unsafe output generation

* poor auditability

* hard-to-debug logic sprawl

A formal mechanism is needed to govern product behavior across the session lifecycle.

---

### **Decision**

The product will use **finite state machine (FSM) driven workflow governance** as the primary model for controlling major workflow behavior.

This means:

* major workflows are explicitly modeled as state machines

* valid and invalid transitions are documented

* blocked states are formalized

* remediation paths are defined

* terminal states are explicit

* workflow gating is enforced in application logic

FSMs will govern both:

* macro product lifecycle states

* runtime pricing-session workflows

---

### **Rationale**

#### **1\. The product is fundamentally stateful**

The system is not a simple CRUD app.  
 It moves through meaningful operational states.

Examples:

* draft intake state

* approved evidence state

* generated recommendation state

* confidence-qualified state

* reviewed state

* approved output state

FSMs provide a natural, disciplined way to model this structure.

---

#### **2\. Workflow safety depends on explicit transition rules**

The product must prevent behaviors such as:

* generating seller output before confidence exists

* approving outputs from stale recommendation versions

* bypassing review after material overrides

* treating blocked sessions as actionable

FSM governance makes these invalid transitions visible and enforceable.

---

#### **3\. Testing becomes dramatically clearer**

FSM-based workflows allow direct testing of:

* valid transitions

* invalid transitions

* blocked states

* remediation paths

* terminal-state locking

This improves:

* product correctness

* trustworthiness

* regression resistance

---

#### **4\. Auditability improves when state is explicit**

A stateful audit trail is much easier to reconstruct when the system records:

* prior state

* triggering action

* resulting state

* actor

* timestamp

FSM-driven governance aligns naturally with this requirement.

---

#### **5\. Cross-module coordination becomes safer**

The system includes multiple modules:

* session

* subject

* comparable

* pricing

* confidence

* review

* output

Without formal workflow governance, these modules may develop hidden coupling and inconsistent sequencing rules.

FSMs provide a shared control framework across modules.

---

### **Consequences**

#### **Positive**

* clearer workflow design

* safer transition enforcement

* easier test coverage

* better auditability

* reduced logic sprawl

* easier onboarding for future contributors

#### **Negative**

* more upfront modeling effort

* requires discipline in implementation

* may feel more rigid than ad hoc flow handling

* can be overcomplicated if too granular

---

### **Alternatives Considered**

#### **Ad hoc workflow logic distributed across services and UI**

Rejected because:

* transition rules become hard to reason about

* invalid states become more likely

* testing is weaker

* product behavior becomes inconsistent

#### **Database status flags without formal transition model**

Rejected because:

* status values alone do not define valid movement between states

* logic becomes implicit and scattered

* blocked and remediation states are harder to govern

#### **Workflow engine or external state orchestration platform**

Rejected for MVP because:

* adds infrastructure complexity

* introduces unnecessary abstraction

* slows early product learning

FSM logic should remain application-level in the modular monolith for MVP.

---

### **Alignment With System Design**

This decision directly supports:

* pricing session lifecycle control

* confidence-governed behavior

* human-in-the-loop enforcement

* output approval gating

* version invalidation rules

* audit event design

* test strategy structure

It is one of the central operating principles of the system.

---

### **Implementation Notes**

FSMs should be used to define:

* stable states

* transition triggers

* guard conditions

* blocked states

* remediation paths

* terminal states

Implementation does not require a heavy workflow engine.  
 The MVP may implement FSM governance through:

* explicit application-layer state machines

* typed transition guards

* service-layer orchestration rules

* strong tests

The documented FSMs remain the behavioral source of truth.

---

### **Future Review**

This decision may be revisited if:

* workflow complexity grows substantially

* multi-user collaboration introduces concurrency requirements

* external orchestration becomes beneficial

However, explicit state-machine governance is expected to remain appropriate even if implementation details evolve.

---

### **Summary**

Agent Pricing Intelligence will use **FSM-driven workflow governance** to ensure that product behavior is:

* explicit

* safe

* auditable

* testable

* consistent

This decision protects the system from hidden workflow logic and supports the trust-sensitive nature of the product.

