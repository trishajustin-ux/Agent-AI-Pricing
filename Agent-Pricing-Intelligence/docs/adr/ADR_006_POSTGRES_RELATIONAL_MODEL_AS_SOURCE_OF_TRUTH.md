# **ADR 006**

## **PostgreSQL Relational Model as Source of Truth**

### **Status**

Accepted

### **Date**

2026-03-XX

---

### **Context**

Agent Pricing Intelligence is a:

* stateful decision-support system

* audit-sensitive workflow engine

* versioned recommendation platform

* confidence-governed output generator

The system must persist:

* structured domain entities

* workflow states

* version histories

* approval artifacts

* audit events

* output artifacts

A decision is required regarding the primary persistence model.

Options considered included:

* relational database

* document database

* event-sourced-only architecture

* hybrid storage models

---

### **Decision**

The system will use **PostgreSQL as the primary relational source of truth**.

All critical business entities and workflow artifacts will be:

* explicitly modeled as relational tables

* versioned where necessary

* linked through foreign key relationships

* persisted in normalized structured form

No critical pricing logic will depend on unstructured storage as the primary record.

---

### **Rationale**

#### **1\. Pricing workflows are inherently relational**

Key entities have strong relationships:

* session → subject property

* session → comparable set

* comparable set → recommendation version

* recommendation → confidence assessment

* recommendation → review artifact

* review → seller output

* session → audit events

Relational modeling provides:

* clarity of relationships

* referential integrity

* queryability

* reconstructability

Document-based storage would obscure these relationships.

---

#### **2\. Auditability requires structured persistence**

The system must support:

* post-hoc investigation

* performance analysis

* calibration review

* professional defensibility

Relational storage ensures:

* complete event traceability

* version lineage reconstruction

* data consistency guarantees

Unstructured storage increases audit risk.

---

#### **3\. Versioning is a first-class requirement**

The product explicitly manages:

* recommendation versions

* confidence versions

* output versions

Relational modeling supports:

* clean version lineage

* immutable historical records

* deterministic snapshot reconstruction

This is critical for trust-sensitive workflows.

---

#### **4\. Early analytical needs favor SQL-based systems**

The product will require:

* performance analysis

* confidence calibration

* comp scoring evaluation

* workflow bottleneck identification

* adoption metrics

Relational databases provide:

* strong analytical querying capability

* mature ecosystem support

* compatibility with BI tooling

This supports product learning.

---

#### **5\. Document stores encourage schema drift**

Document-first approaches can lead to:

* inconsistent entity structure

* implicit data contracts

* silent data shape evolution

* difficult validation enforcement

A relational schema encourages:

* discipline

* explicit contracts

* predictable evolution

This aligns with the product’s deterministic design philosophy.

---

### **Consequences**

#### **Positive**

* strong data integrity

* clear entity relationships

* robust audit capabilities

* predictable schema evolution

* easier analytical querying

* improved trust in system outputs

#### **Negative**

* slightly more upfront modeling effort

* less flexibility for highly unstructured data

* requires migration discipline as schemas evolve

* potential need for auxiliary storage for non-relational artifacts

---

### **Alternatives Considered**

#### **Document database as primary store**

Rejected because:

* weak relational guarantees

* harder version lineage management

* increased risk of schema inconsistency

* more complex audit reconstruction

#### **Event-sourcing-only architecture**

Rejected because:

* increased early implementation complexity

* higher cognitive overhead

* premature optimization for scale

However, event-style audit logging may still be implemented within the relational model.

#### **Hybrid relational \+ document primary model**

Rejected for MVP because:

* increases architectural complexity

* complicates data ownership boundaries

* slows initial product learning cycles

---

### **Alignment With System Design**

This decision directly supports:

* FSM-driven workflow persistence

* recommendation version tracking

* confidence governance mechanisms

* human review auditability

* output validation traceability

* testing strategy design

* modular monolith architecture

It reinforces the deterministic core philosophy.

---

### **Future Review**

This decision may be revisited if:

* unstructured data requirements grow significantly

* large-scale analytics pipelines emerge

* specialized storage for model training data becomes necessary

However, relational persistence is expected to remain the primary system backbone.

---

### **Summary**

Agent Pricing Intelligence will use **PostgreSQL relational modeling as the canonical source of truth** for all decision-critical data.

This ensures:

* structured governance

* reproducible decision lineage

* strong audit capability

* disciplined system evolution

