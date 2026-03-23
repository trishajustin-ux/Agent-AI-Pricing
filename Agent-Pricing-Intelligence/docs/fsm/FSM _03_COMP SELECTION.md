# **FSM — COMP SELECTION**

## **Agent Pricing Intelligence**

### **Purpose**

This finite state machine defines how candidate comparable properties are loaded, filtered, scored, reviewed, and approved for use in a pricing session.

Comparable selection is one of the highest-impact parts of the pricing workflow.  
 If the comp set is weak, biased, stale, or poorly matched, every downstream recommendation becomes less trustworthy.

This FSM ensures that:

* comparable selection is structured and auditable

* deterministic filtering occurs before recommendation use

* scoring and ranking are separated from final approval

* agent review remains mandatory

* excluded and included comps are explainable

This FSM governs the transformation from raw candidate data into an approved comp set suitable for pricing reasoning.

---

### **Scope**

This FSM covers:

* candidate comp ingestion

* normalization of comp data

* deterministic rule filtering

* similarity scoring

* outlier flagging

* ranking into comp tiers

* agent review and approval

* rejection and re-run behavior

This FSM does not cover:

* final pricing recommendation generation

* seller-facing output generation

* overall session confidence assignment

Those are handled by downstream FSMs.

---

### **Inputs**

Primary inputs include:

* validated subject property profile

* candidate comparable properties

* market-specific comp rules

* recency thresholds

* geographic radius thresholds

* property-type constraints

* tolerances for size, age, and condition

* agent-provided inclusion or exclusion notes

---

### **Outputs**

Primary outputs include:

* approved primary comp set

* approved secondary comp set

* excluded comp list with reasons

* comp similarity scores

* flagged outlier list

* comp review audit trail

These outputs become inputs to adjustment reasoning and pricing generation.

---

### **State Definitions**

#### **CANDIDATES\_UNLOADED**

No comparable candidates have been loaded yet.

Entry conditions:

* subject property validated

* comp ingestion not yet started

System responsibilities:

* wait for candidate comp input

* verify comp ingestion pathway availability

Exit conditions:

* one or more candidate comps loaded

---

#### **CANDIDATES\_LOADED**

Raw comparable candidates have been ingested.

Candidate sources may include:

* agent-selected comparables

* manually entered comparables

* imported listing datasets

* semi-structured listing feeds

System responsibilities:

* store raw comp payload

* validate basic field presence

* prepare data for normalization

Exit conditions:

* normalization begins

---

#### **CANDIDATE\_DATA\_NORMALIZED**

Comparable records have been normalized into the system’s canonical comp structure.

Normalization may include:

* address formatting

* date formatting

* status harmonization

* numeric field coercion

* feature field mapping

System responsibilities:

* transform all comps into canonical schema

* flag malformed or incomplete records

Exit conditions:

* deterministic rule filtering begins

---

#### **RULE\_FILTER\_APPLIED**

Hard-rule filtering has been applied to the normalized comp set.

Examples of rules:

* same property class only

* valid listing status only

* within recency threshold unless exception invoked

* within geographic threshold unless scarcity mode triggered

* minimum required fields present

* obvious unusable records removed

System responsibilities:

* remove ineligible comps

* retain exclusion reasons

* identify scarcity conditions if filtering becomes too aggressive

Exit conditions:

* similarity scoring begins

---

#### **SIMILARITY\_SCORED**

Eligible comps are evaluated against the subject property using structured similarity logic.

Scoring dimensions may include:

* proximity

* recency

* square footage similarity

* year built similarity

* bed and bath similarity

* lot characteristics

* garage or parking alignment

* condition tier alignment

* renovation similarity

* micro-location similarity

System responsibilities:

* assign similarity score to each eligible comp

* preserve dimensional sub-scores if available

* avoid implying that score alone determines inclusion

Exit conditions:

* outlier detection begins

---

#### **OUTLIERS\_FLAGGED**

Potentially distorted or weak-fit comparables are identified for review.

Examples of outlier indicators:

* unusually high or low sold price relative to peer set

* extreme size mismatch

* substantially different condition or finish level

* geographic mismatch

* abnormal DOM behavior

* unusual transaction circumstances if known

System responsibilities:

* flag suspicious comps without automatically deleting all of them

* distinguish between “outlier” and “excluded”

* preserve rationale for each outlier flag

Exit conditions:

* ranked comp set created

---

#### **RANKED\_COMP\_SET\_READY**

Comps have been organized into ranked tiers for agent review.

Example tiers:

* Primary comps

* Secondary comps

* Watchlist comps

* Excluded comps

System responsibilities:

* rank comps by overall usefulness

* produce inclusion rationale

* produce exclusion rationale

* present clear comp-tier structure

Exit conditions:

* agent review begins

---

#### **AGENT\_COMP\_REVIEW**

The agent reviews the ranked comp set before approval.

Agent actions may include:

* accept suggested primary comps

* demote or remove weak comps

* promote secondary comps

* manually include an excluded comp

* request broader search logic or expanded radius

* attach review notes

System responsibilities:

* allow controlled override behavior

* log all manual changes

* preserve original system suggestion for audit comparison

Exit conditions:

* comp set approved or rejected

---

#### **COMP\_SET\_APPROVED**

The agent has approved the comp set for downstream pricing logic.

System responsibilities:

* lock approved comp snapshot

* make approved set available to adjustment reasoning

* record approval timestamp and review status

This is the success terminal state for this FSM.

---

#### **COMP\_SET\_REJECTED**

The current comp set is not acceptable for downstream use.

Typical reasons:

* too few strong comps

* poor similarity quality

* known important comp missing

* excessive outlier contamination

* geographic logic too narrow or too broad

System responsibilities:

* record rejection reason

* support re-run with revised parameters

Exit conditions:

* comp pipeline reruns from appropriate earlier state

---

#### **COMP\_SET\_BLOCKED**

The comp workflow cannot produce a defensible set.

Blocking conditions may include:

* comp scarcity below minimum viable threshold

* subject property too unique for available evidence

* severe candidate data incompleteness

* filtering leaves no usable comparables

System responsibilities:

* notify agent clearly

* recommend remediation options

* signal downstream confidence risk

Exit conditions:

* agent provides remediation input or workflow is halted

---

### **Transition Rules**

Key transitions include:

* `CANDIDATES_UNLOADED -> CANDIDATES_LOADED` when one or more candidates are ingested

* `CANDIDATES_LOADED -> CANDIDATE_DATA_NORMALIZED` when raw comp schema is transformable

* `CANDIDATE_DATA_NORMALIZED -> RULE_FILTER_APPLIED` when required fields are sufficient

* `RULE_FILTER_APPLIED -> SIMILARITY_SCORED` when eligible comp pool exists

* `SIMILARITY_SCORED -> OUTLIERS_FLAGGED` when ranking inputs are complete

* `OUTLIERS_FLAGGED -> RANKED_COMP_SET_READY` when tiering and rationale are generated

* `RANKED_COMP_SET_READY -> AGENT_COMP_REVIEW` always

* `AGENT_COMP_REVIEW -> COMP_SET_APPROVED` when agent accepts final set

* `AGENT_COMP_REVIEW -> COMP_SET_REJECTED` when set is not usable

* `COMP_SET_REJECTED -> RULE_FILTER_APPLIED` or earlier state when parameters change

* any state may transition to `COMP_SET_BLOCKED` if minimum defensibility cannot be achieved

---

### **Business Rules**

The following rules apply:

#### **1\. Hard filters precede scoring**

Invalid or clearly unusable comps must be removed before similarity scoring.

#### **2\. Similarity score is advisory, not absolute**

A high score does not guarantee inclusion, and a lower score does not guarantee exclusion.

#### **3\. Agent review is mandatory**

The system may recommend a comp set, but the final approved set must pass through agent review.

#### **4\. Exclusion reasons must be preserved**

A comp removed by system logic or agent action must retain a reason code or note.

#### **5\. Scarcity must be visible**

If acceptable comps are limited, that constraint must be made explicit for downstream confidence handling.

#### **6\. Comp set approval creates a snapshot**

Once approved, the selected comp set should be versioned for use in downstream pricing logic and audit trails.

---

### **Failure / Edge Cases**

Key edge cases include:

* subject property is unusually unique within the target market

* only stale comps exist

* candidate list includes mixed property classes

* major subject fields needed for comparison are missing

* agent strongly disagrees with ranked comp suggestions

* high-score comps are unusable due to unmodeled context

* too many comps cluster around one distorted market event

The system must degrade gracefully and avoid pretending the comp set is stronger than it is.

---

### **Telemetry and Audit Needs**

The system should log:

* count of raw candidates loaded

* count removed by hard filters

* count flagged as outliers

* final approved primary comp count

* manual promotions and demotions

* agent-added comps

* agent-removed comps

* rejection reasons

* scarcity indicators

* approval timestamp

This data is important for:

* product tuning

* scoring calibration

* future model improvement

* identifying where agents frequently disagree with system logic

---

### **Design Implications**

This FSM makes comp selection:

* structured rather than ad hoc

* explainable rather than opaque

* reviewable rather than automatic

* versioned rather than ephemeral

Because comparable selection is central to pricing credibility, this workflow must remain conservative, transparent, and agent-controlled.

---

### **Summary**

The comp selection workflow progresses through:

candidate loading → normalization → hard filtering → similarity scoring → outlier flagging → ranked review → approval or rejection.

This creates a defensible comparable foundation for the rest of the pricing workflow.

