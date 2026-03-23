# **ARCHITECTURE**

## **LLM Boundaries and Prompt Contracts**

### **Purpose**

This document defines how the LLM may participate in Agent Pricing Intelligence, what it is prohibited from doing, and how prompt inputs and outputs should be structured.

Its purpose is to ensure that:

* generative AI is used only where appropriate

* deterministic system logic remains the source of truth

* prompt behavior is stable and testable

* hallucination risk is reduced

* seller-facing and agent-facing language remains grounded in approved structured state

This document is critical to maintaining trust, auditability, and implementation discipline.

---

### **Architectural Position**

In this product, the LLM is a **language and interpretation layer**, not a pricing authority.

The LLM may help:

* explain

* summarize

* rephrase

* organize

* draft narrative

* highlight missing information

The LLM may not:

* decide core pricing truth

* approve workflows

* assign confidence independently

* bypass state transitions

* invent evidence not present in structured inputs

This boundary must remain hard and explicit.

---

### **Core Principle**

The product should be designed so that if the LLM were removed, the deterministic pricing workflow would still function.

Without the LLM, the product should still be able to:

* validate subject data

* score comps

* rank comps

* generate pricing bands

* assign confidence

* require review and approval

* maintain audit history

What would be lost without the LLM is:

* polished narrative output

* readable summaries

* simplified client communication

* efficient explanation drafting

This is the correct architectural hierarchy.

---

## **LLM-Allowed Responsibilities**

The LLM may be used for the following tasks.

### **1\. Agent-Facing Summary Generation**

Convert structured pricing outputs into readable summaries for the agent.

Examples:

* comp rationale summary

* pricing strategy explanation

* confidence explanation in plain language

* review checklist narrative

---

### **2\. Seller-Facing Narrative Drafting**

Convert approved structured outputs into seller-safe language.

Examples:

* pricing rationale explanation

* comparable highlights

* market context narrative

* strategy framing with confidence caveats

---

### **3\. Adjustment Reasoning Summarization**

Turn structured subject-vs-comp differences into coherent written explanation.

Examples:

* summarize why the subject may justify stronger positioning

* explain why certain comp limitations matter

* describe how property strengths and weaknesses affect pricing posture

---

### **4\. Missing Information Highlighting**

Identify and communicate where the structured data appears incomplete or weak.

Examples:

* missing renovation details

* limited direct comp alignment

* uncertainty caused by uniqueness or sparse evidence

The LLM may **describe** missing information. It may not independently infer that missing data is acceptable.

---

### **5\. Output Tone Adaptation**

Adapt wording based on precomputed confidence and trust policy state.

Examples:

* assertive measured tone for high-confidence recommendations

* cautious explanatory tone for moderate confidence

* advisory-only tone for low confidence

The tone profile must be supplied by structured system inputs.

---

## **LLM-Prohibited Responsibilities**

The LLM must never be the primary decider for the following.

### **1\. Comparable Filtering**

The LLM may not choose which comps are eligible for use.

### **2\. Similarity Scoring**

The LLM may not assign official comp similarity scores used by the system.

### **3\. Price Band Calculation**

The LLM may not determine probable, conservative, or stretch pricing ranges.

### **4\. Confidence Assignment**

The LLM may not independently decide whether confidence is High, Moderate, or Low.

### **5\. Workflow Approval**

The LLM may not approve seller-facing output or bypass human review.

### **6\. State Transition Control**

The LLM may not advance sessions between system states.

### **7\. Evidence Invention**

The LLM may not introduce facts, comps, market context, or conclusions not present in the structured input payload.

### **8\. Override Interpretation as Truth**

The LLM may not silently rewrite system truth based on free-form agent notes unless those changes have been formally accepted by the deterministic workflow.

These restrictions are non-negotiable.

---

## **LLM Input Requirements**

Every prompt sent to the LLM must be grounded in structured state.

Prompt payloads should be composed from:

* approved subject property snapshot

* approved comp snapshot

* pricing recommendation version

* confidence assessment version

* override summary

* trust policy directives

* target audience

* desired output type

The LLM should not be given uncontrolled raw session state when a stable structured snapshot is available.

---

## **Prompt Contract Philosophy**

Each prompt type should have a stable contract containing:

1. purpose

2. required inputs

3. prohibited behaviors

4. output format expectations

5. confidence and trust policy controls

6. grounding instructions

Prompt contracts must be documented and versionable.

Do not rely on ad hoc prompt strings scattered around the codebase.

---

## **Recommended Prompt Types**

The MVP should define a small number of prompt contracts.

### **Prompt Type 1 — Agent Summary Prompt**

Purpose:  
 Generate a readable internal summary of pricing logic for the agent.

Inputs:

* subject snapshot

* approved comp summary

* recommendation summary

* confidence summary

* override notes if present

Output:

* concise structured agent-facing summary

---

### **Prompt Type 2 — Seller Pricing Rationale Prompt**

Purpose:  
 Generate seller-safe pricing rationale draft.

Inputs:

* subject highlights

* approved comp highlights

* pricing recommendation

* confidence band

* caveat flags

* tone profile

Output:

* seller-facing narrative with confidence-aligned language

---

### **Prompt Type 3 — Adjustment Explanation Prompt**

Purpose:  
 Summarize structured adjustment drivers into readable reasoning.

Inputs:

* key differences

* positive drivers

* negative drivers

* neutral drivers

* confidence constraints

Output:

* short adjustment explanation section

---

### **Prompt Type 4 — Missing Information / Caveat Prompt**

Purpose:  
 Explain data weakness or low-confidence causes in clear language.

Inputs:

* critical unknowns

* caveat flags

* missing-data fields

* confidence mode

Output:

* cautionary explanation without alarmist tone

---

## **Prompt Contract Structure**

Every prompt contract should contain the following sections.

### **1\. Prompt Name**

Stable identifier for the prompt type.

### **2\. Purpose**

What communication job this prompt performs.

### **3\. Allowed Inputs**

Exact structured objects or fields allowed in the prompt payload.

### **4\. Forbidden Inferences**

Explicit list of what the LLM must not infer or decide.

### **5\. Tone Rules**

How the output should vary by confidence and audience.

### **6\. Output Format**

Expected response shape. Prefer structured markdown or JSON-plus-text when useful.

### **7\. Validation Rules**

What post-generation checks should be applied.

This contract should exist in documentation and in code.

---

## **Grounding Rules**

All LLM prompts must include grounding instructions that require the model to:

* use only supplied structured evidence

* avoid inventing market data

* avoid numeric outputs not present in payload

* preserve caveats

* respect approved recommendation ranges exactly

* distinguish evidence from interpretation where required

The prompt should explicitly state that the LLM is drafting language based on approved system outputs.

---

## **Confidence-Controlled Tone Rules**

Tone must be constrained by structured confidence state.

### **High Confidence**

Allowed tone:

* measured confidence

* strong evidence framing

* no guarantees

* no exact certainty language

### **Moderate Confidence**

Allowed tone:

* balanced and caveated

* clear but not forceful

* visible acknowledgment of uncertainty

### **Low Confidence**

Allowed tone:

* advisory

* cautious

* limitation-forward

* no strong directional recommendation language

The LLM must never choose its own confidence posture.

---

## **Prompt Output Validation**

After LLM generation, outputs should be validated against policy.

Possible checks include:

* banned phrase detection

* unsupported exact-value detection

* confidence mismatch detection

* missing disclaimer detection

* evidence contradiction detection

* seller-safety formatting checks

Do not assume a well-written LLM output is automatically safe.

---

## **Suggested Prompt Payload Design**

Prefer structured JSON-like payload assembly before calling the LLM.

Example input categories:

* `subject_summary`

* `comp_highlights`

* `recommendation`

* `confidence`

* `override_status`

* `language_policy`

* `output_goal`

The LLM should receive the minimum grounded context necessary to perform the task.

---

## **Example Prompt Contract — Seller Pricing Rationale**

### **Prompt Name**

`SELLER_PRICING_RATIONALE_V1`

### **Purpose**

Draft a seller-facing explanation of pricing strategy using approved recommendation state.

### **Required Inputs**

* approved subject summary

* approved comp highlights

* approved pricing recommendation

* approved confidence summary

* caveat flags

* tone profile

### **Forbidden Behaviors**

* do not invent comps

* do not change pricing ranges

* do not claim guaranteed sale outcome

* do not remove confidence caveats

* do not state unsupported market facts

### **Output Expectations**

* plain language

* seller-safe tone

* must mention that pricing reflects available evidence

* must align wording with confidence band

* must avoid exact certainty language

### **Validation**

* no banned phrases

* no unsupported numbers

* includes confidence-aware caveat if required

* references strategy framing consistently

---

## **Suggested Runtime Pattern**

The correct runtime pattern is:

1. deterministic modules compute structured truth

2. session orchestrator confirms valid state

3. prompt builder assembles grounded payload

4. LLM generates draft language

5. validator checks output against policy

6. draft stored as versioned output artifact

7. agent reviews before approval

This pattern keeps the LLM downstream of truth.

---

## **Failure Handling**

If LLM output is invalid, the system should:

* reject the draft

* log validation failure

* regenerate with tighter constraints if appropriate

* or present a fallback structured output template

The system must never silently pass unsafe or contradictory output through to the agent.

---

## **Storage and Audit Requirements**

The system should store:

* prompt contract version used

* structured input payload snapshot

* raw LLM output

* validation results

* final accepted output version

This is important for:

* debugging

* trust audits

* prompt refinement

* output reproducibility

---

## **Anti-Patterns to Avoid**

Do not:

* let free-form prompts calculate pricing

* ask the LLM to “analyze the comps and decide price”

* let the output generator inspect unapproved state

* combine comp scoring and seller drafting in one prompt

* hide prompt versions

* let prompt wording substitute for architecture

These patterns create hallucination and governance risk.

---

## **MVP Simplicity Guidance**

For MVP, keep prompt architecture simple:

* small number of prompt types

* clearly named versions

* single provider if possible

* stable prompt builders

* deterministic validation layer after generation

Do not overbuild prompt orchestration before core workflow is stable.

---

### **Summary**

In Agent Pricing Intelligence, the LLM is a constrained communication layer that operates **after** structured truth has been established.

Its role is to:

* explain

* summarize

* draft

* adapt tone

Its role is not to:

* decide

* approve

* calculate

* infer unsupported facts

This boundary is essential to building a trustworthy product.

