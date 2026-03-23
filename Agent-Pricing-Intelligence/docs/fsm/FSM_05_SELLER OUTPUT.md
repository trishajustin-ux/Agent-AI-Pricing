# **FSM — SELLER OUTPUT**

## **Agent Pricing Intelligence**

### **Purpose**

This finite state machine governs the generation, validation, approval, and export of seller-facing pricing rationale outputs.

The seller output represents the transformation of internal pricing intelligence into externally communicated narrative.

Because these outputs influence client decision-making and carry professional risk, the workflow must enforce:

* strict sequencing

* confidence-aligned tone

* language policy compliance

* mandatory human approval

* auditability

This FSM ensures that no unsafe or misleading output reaches a client.

---

### **Scope**

This FSM covers:

* preparation of internal pricing summary

* generation of seller-facing narrative

* enforcement of language policy

* confidence-tone alignment

* agent review and approval

* final output export

This FSM does not:

* generate pricing recommendations

* assign confidence bands

* select comparables

It governs **communication of conclusions**, not their derivation.

---

### **Inputs**

Primary inputs include:

* approved pricing recommendation snapshot

* approved comparable set

* confidence band and rationale

* agent override indicators

* subject property summary

* key adjustment drivers

* strategic positioning signals

---

### **Outputs**

Primary outputs include:

* agent-facing pricing summary

* seller-facing pricing rationale

* confidence disclosure section

* comp highlights section

* strategic framing narrative

* exportable presentation artifact

---

### **State Definitions**

#### **OUTPUT\_NOT\_READY**

Seller output workflow has not begun.

Entry conditions:

* pricing session incomplete

* confidence not yet assigned

System responsibilities:

* block output generation

* verify prerequisites

Exit conditions:

* internal summary preparation begins

---

#### **INTERNAL\_SUMMARY\_READY**

System generates internal agent-focused pricing summary.

This includes:

* pricing ranges

* comp rationale

* risk indicators

* confidence drivers

* override notes

System responsibilities:

* ensure internal clarity

* preserve full technical reasoning

Exit conditions:

* seller narrative drafting begins

---

#### **SELLER\_SUMMARY\_DRAFTED**

System produces a draft seller-facing explanation.

Draft must include:

* market context overview

* key comparable highlights

* subject strengths

* subject constraints

* recommended pricing strategy framing

* confidence disclosure

System responsibilities:

* simplify technical reasoning

* avoid false precision

* align narrative with confidence band

Exit conditions:

* language policy validation begins

---

#### **LANGUAGE\_POLICY\_CHECKED**

Draft output is evaluated against trust and communication policies.

Validation includes:

* prohibition of certainty language

* removal of guaranteed outcome framing

* clarity of confidence disclosure

* separation of evidence and recommendation

* avoidance of manipulative persuasion tone

System responsibilities:

* flag prohibited phrasing

* adjust narrative tone as required

Exit conditions:

* disclaimer validation begins

---

#### **DISCLAIMER\_CHECKED**

System verifies required professional safeguards are present.

Required elements may include:

* non-guarantee statement

* advisory framing

* reliance on available evidence

* acknowledgment of market variability

System responsibilities:

* ensure disclaimers match confidence band

* ensure disclaimers are not hidden or minimized

Exit conditions:

* agent final review begins

---

#### **AGENT\_FINAL\_APPROVAL\_PENDING**

Agent must review seller-facing output.

Agent may:

* edit narrative

* adjust emphasis

* modify strategy framing

* request regeneration

* reject output entirely

System responsibilities:

* capture approval decision

* log any edits

Exit conditions:

* output approved or returned for revision

---

#### **SELLER\_OUTPUT\_APPROVED**

Agent approves seller-facing material.

System responsibilities:

* lock output snapshot

* record approval timestamp

* preserve version history

Exit conditions:

* export or delivery preparation begins

---

#### **SELLER\_OUTPUT\_EXPORTED**

Final output is prepared for delivery.

Export formats may include:

* presentation deck

* PDF report

* digital client portal summary

System responsibilities:

* maintain output integrity

* prevent post-approval system edits

This is a terminal state.

---

#### **OUTPUT\_BLOCKED**

Seller output cannot be generated safely.

Blocking conditions may include:

* low confidence without advisory framing

* missing pricing rationale inputs

* unresolved override conflicts

* incomplete comp approval

* language policy failure

System responsibilities:

* notify agent of blocking reason

* recommend remediation actions

Exit conditions:

* remediation or workflow termination

---

### **Transition Rules**

Key transitions include:

* `OUTPUT_NOT_READY -> INTERNAL_SUMMARY_READY` when pricing session completed

* `INTERNAL_SUMMARY_READY -> SELLER_SUMMARY_DRAFTED` when internal reasoning validated

* `SELLER_SUMMARY_DRAFTED -> LANGUAGE_POLICY_CHECKED` always

* `LANGUAGE_POLICY_CHECKED -> DISCLAIMER_CHECKED` when narrative tone compliant

* `DISCLAIMER_CHECKED -> AGENT_FINAL_APPROVAL_PENDING` always

* `AGENT_FINAL_APPROVAL_PENDING -> SELLER_OUTPUT_APPROVED` when agent confirms

* `SELLER_OUTPUT_APPROVED -> SELLER_OUTPUT_EXPORTED` when delivery requested

Any stage may transition to `OUTPUT_BLOCKED` if trust safeguards fail.

---

### **Business Rules**

#### **1\. Seller output must reflect confidence band**

Language tone must align with evidence strength.

#### **2\. No seller output without agent approval**

Automation stops at draft stage.

#### **3\. Evidence must be visible**

Narrative must reference comp logic and strategy reasoning.

#### **4\. Disclaimers must be proportional**

Low confidence requires stronger cautionary language.

#### **5\. Output versions must be immutable after approval**

Ensures audit integrity.

---

### **Failure / Edge Cases**

Potential issues include:

* agent attempts to bypass approval

* narrative tone inconsistent with confidence level

* strong pricing language in low-confidence cases

* missing comp rationale section

* conflict between override and recommendation narrative

* client-facing language becomes overly technical

System must resolve or block safely.

---

### **Telemetry and Audit Needs**

System should log:

* draft generation timestamp

* language policy flags triggered

* disclaimer adjustments

* agent edits

* approval timestamp

* export format used

* output version identifier

This supports compliance, trust review, and product tuning.

---

### **Design Implications**

This FSM ensures:

* communication risk is managed

* narrative clarity is structured

* agent authority is preserved

* confidence is transparently conveyed

* system outputs remain defensible

Seller communication is treated as a controlled system process.

---

### **Summary**

Seller output progresses through:

internal summary → narrative drafting → language validation → disclaimer validation → agent approval → export.

This structured path prevents unsafe client communication.

