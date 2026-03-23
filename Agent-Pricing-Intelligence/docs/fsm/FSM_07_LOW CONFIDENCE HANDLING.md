# **FSM — LOW CONFIDENCE HANDLING**

## **Agent Pricing Intelligence**

### **Purpose**

This finite state machine governs system behavior when pricing confidence falls below defined thresholds.

Low-confidence scenarios represent heightened risk for:

* misleading recommendations

* inappropriate pricing strategies

* erosion of agent trust

* client miscommunication

* reputational damage

This FSM ensures the system:

* degrades gracefully

* communicates uncertainty transparently

* suppresses unsafe recommendation framing

* shifts into advisory mode

* encourages agent judgment rather than automation

This FSM governs safe operation under uncertainty.

---

### **Scope**

This FSM covers:

* detection of low-confidence conditions

* suppression of assertive recommendation tone

* structured advisory-mode outputs

* recommendation blocking conditions

* remediation guidance to agents

* escalation logic for extreme uncertainty

This FSM does not:

* assign confidence scores (handled upstream)

* generate comparable sets

* perform pricing calculations

It governs the **behavioral response to low confidence**.

---

### **Inputs**

Primary inputs include:

* assigned confidence band

* confidence rationale

* comp scarcity indicators

* subject uniqueness indicators

* missing-data flags

* override divergence signals

* market instability indicators

---

### **Outputs**

Primary outputs include:

* advisory-mode pricing guidance

* uncertainty disclosure messaging

* recommendation suppression flags

* remediation suggestions

* escalation signals for session blocking

---

### **State Definitions**

#### **CONFIDENCE\_NORMAL**

Confidence level is adequate for standard recommendation behavior.

Entry conditions:

* confidence band \= High or Moderate

System responsibilities:

* allow normal pricing workflow continuation

Exit conditions:

* low-confidence trigger detected

---

#### **LOW\_CONFIDENCE\_DETECTED**

System identifies that recommendation confidence is below acceptable threshold.

Trigger conditions may include:

* confidence band \= Low

* comp scarcity severe

* subject uniqueness extreme

* missing-data penalties high

* override divergence significant

System responsibilities:

* flag low-confidence state

* initiate tone suppression

Exit conditions:

* advisory mode preparation begins

---

#### **ASSERTIVE\_TONE\_SUPPRESSED**

System reduces strength of recommendation language.

Actions include:

* removal of strong directional statements

* increased emphasis on uncertainty

* avoidance of narrow pricing ranges

System responsibilities:

* enforce trust-language policy

* adjust narrative framing

Exit conditions:

* advisory guidance generation begins

---

#### **ADVISORY\_MODE\_ACTIVE**

System shifts from recommendation mode to advisory mode.

Advisory mode characteristics:

* pricing presented as exploratory

* broader ranges or scenario framing used

* emphasis on evidence limitations

* agent judgment encouraged

System responsibilities:

* generate structured uncertainty explanation

* highlight strongest available signals

* avoid presenting definitive conclusions

Exit conditions:

* remediation guidance generated

---

#### **REMEDIATION\_GUIDANCE\_PROVIDED**

System suggests actions to improve confidence.

Possible remediation options:

* broaden comp search radius

* include older but relevant comps

* collect additional subject data

* adjust property segmentation logic

* defer pricing decision pending new evidence

System responsibilities:

* provide actionable suggestions

* avoid implying remediation guarantees improved outcomes

Exit conditions:

* agent chooses remediation path or proceeds with advisory output

---

#### **ADVISORY\_OUTPUT\_PREPARED**

System prepares a client-safe advisory-level pricing narrative.

Characteristics:

* strong caveat visibility

* strategic framing rather than numeric emphasis

* explicit uncertainty disclosure

System responsibilities:

* ensure narrative complies with trust policy

* require agent review

Exit conditions:

* agent review begins

---

#### **SESSION\_ESCALATED**

Confidence is too low for responsible recommendation output.

Escalation triggers may include:

* no meaningful comps exist

* subject property extremely unique

* data incompleteness severe

* conflicting evidence irreconcilable

System responsibilities:

* block recommendation output

* recommend alternative pricing preparation strategies

Exit conditions:

* session remediation or termination

---

#### **LOW\_CONFIDENCE\_RESOLVED**

Confidence improves after remediation actions.

Resolution may occur if:

* new comps added

* missing data completed

* override alignment improves

* market evidence clarified

System responsibilities:

* return workflow to normal confidence path

Exit conditions:

* standard pricing workflow resumes

---

### **Transition Rules**

Key transitions include:

* `CONFIDENCE_NORMAL -> LOW_CONFIDENCE_DETECTED` when confidence band drops to Low

* `LOW_CONFIDENCE_DETECTED -> ASSERTIVE_TONE_SUPPRESSED` immediately

* `ASSERTIVE_TONE_SUPPRESSED -> ADVISORY_MODE_ACTIVE` always

* `ADVISORY_MODE_ACTIVE -> REMEDIATION_GUIDANCE_PROVIDED` when actionable steps exist

* `REMEDIATION_GUIDANCE_PROVIDED -> LOW_CONFIDENCE_RESOLVED` if evidence improves

* `ADVISORY_MODE_ACTIVE -> SESSION_ESCALATED` if safe recommendation impossible

* `ADVISORY_OUTPUT_PREPARED -> agent review workflow`

---

### **Business Rules**

#### **1\. Low confidence must visibly change system behavior**

Tone, framing, and recommendation strength must adjust.

#### **2\. Low confidence does not mean no value**

The system must still provide structured reasoning support.

#### **3\. Escalation is preferable to unsafe guidance**

Blocking output is acceptable in extreme cases.

#### **4\. Advisory mode must remain professional**

Uncertainty should not appear as incompetence.

#### **5\. Remediation must be realistic**

Suggestions should be actionable within real agent workflows.

---

### **Failure / Edge Cases**

Potential scenarios include:

* agent insists on aggressive pricing despite low confidence

* multiple remediation attempts fail

* evidence improves but remains borderline

* market conditions rapidly shift during session

* agent misinterprets advisory framing

System must maintain conservative posture.

---

### **Telemetry and Audit Needs**

System should log:

* low-confidence trigger causes

* remediation actions taken

* number of advisory-mode sessions

* escalation frequency

* confidence improvement success rate

* agent override behavior in low-confidence scenarios

This supports:

* calibration

* product tuning

* trust monitoring

* future predictive modeling

---

### **Design Implications**

This FSM ensures:

* system humility under uncertainty

* safe degradation of recommendation strength

* agent trust preservation

* reduced liability exposure

* credibility differentiation vs naive AVMs

Low-confidence handling is a core product capability, not an exception path.

---

### **Summary**

Low-confidence workflow progresses through:

detection → tone suppression → advisory mode → remediation or escalation → resolution or termination.

This creates a safe operational envelope for uncertain pricing scenarios.

