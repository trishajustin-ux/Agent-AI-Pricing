# **ADR 001**

## **Agent-First Product Scope**

### **Status**

Accepted

### **Date**

2026-03-XX

---

### **Context**

Agent Pricing Intelligence is being developed to support residential property pricing decisions.

At early concept stages, multiple possible user targets existed, including:

* direct-to-consumer pricing tools

* investor pricing tools

* brokerage analytics dashboards

* listing agent decision-support tools

A key strategic decision was required regarding the initial primary user.

The system’s early architecture, workflow design, and trust posture depend heavily on this choice.

---

### **Decision**

The MVP will be designed as an **agent-first pricing decision-support system**.

This means:

* the primary user is the listing agent

* the system supports agent workflows, not replaces them

* the system assumes professional judgment remains final authority

* seller-facing outputs are mediated through the agent

* confidence framing is designed for professional interpretation

* workflow governance includes mandatory human review

Direct-to-consumer pricing use cases are explicitly out of scope for the MVP.

---

### **Rationale**

#### **1\. Data interpretation requires professional context**

Residential pricing decisions often involve:

* incomplete data

* local micro-market nuance

* property-specific judgment factors

* qualitative interpretation of condition and desirability

Listing agents already perform structured comparative analysis.

An agent-first system enhances existing professional workflows rather than attempting to replace them with automated conclusions.

---

#### **2\. Liability and trust risks are lower in agent-mediated workflows**

Direct consumer-facing pricing tools risk:

* overconfidence perception

* misinterpretation of model outputs

* legal exposure related to pricing advice

* erosion of trust if outputs are misunderstood

Agent-mediated use allows:

* contextual explanation

* judgment-based adjustment

* safe framing of uncertainty

This aligns better with the product’s confidence-aware design philosophy.

---

#### **3\. Adoption friction is lower with professional users**

Agents:

* already perform comparable analysis

* already prepare pricing narratives

* understand market uncertainty

* are motivated to improve efficiency and defensibility

This makes them a more suitable early adopter group than consumers.

---

#### **4\. Workflow complexity is easier to control**

An agent-first workflow allows:

* structured intake

* explicit comp approval

* recommendation review

* override capture

* seller-output gating

Consumer workflows would require:

* radically simplified logic

* heavier guardrails

* stricter liability framing

* different UX patterns

These would significantly increase MVP complexity.

---

#### **5\. Future expansion remains possible**

An agent-first design does not prevent:

* later consumer-facing advisory tools

* investor-facing analytics

* brokerage-level insights

However, these should be layered on after the core pricing intelligence workflow is validated.

---

### **Consequences**

#### **Positive**

* clearer workflow design

* stronger trust posture

* simpler initial UX

* easier confidence framing

* reduced early liability exposure

* faster MVP development

#### **Negative**

* smaller initial market surface area

* requires strong agent value proposition

* delays consumer-facing monetization opportunities

---

### **Alternatives Considered**

#### **Direct consumer AVM-style pricing tool**

Rejected because:

* high trust and liability risks

* limited interpretability

* oversimplifies pricing nuance

* conflicts with confidence-aware architecture

#### **Brokerage analytics platform first**

Rejected because:

* requires broader data integration

* more complex organizational workflows

* slower initial product validation

#### **Investor pricing tool first**

Rejected because:

* investor needs differ significantly from listing workflows

* pricing framing and risk models diverge

---

### **Alignment With System Design**

This decision directly informs:

* FSM design (mandatory human review)

* confidence engine behavior

* output language policy

* architecture emphasis on auditability

* domain model structure

* testing priorities

* LLM boundary constraints

The agent-first scope is a foundational assumption of the system.

---

### **Future Review**

This decision may be revisited after:

* successful pilot validation

* demonstrated recommendation accuracy

* stable confidence calibration

* strong agent adoption signals

Until then, agent-first scope remains the guiding product strategy.

---

### **Summary**

Agent Pricing Intelligence is intentionally designed as an **agent-empowering decision-support system**, not an autonomous pricing authority.

This strategic scope choice enables:

* safer early deployment

* clearer workflow governance

* stronger professional trust alignment

* more controlled product evolution

