# Ethics and Governance of AI Offense (Session 15, Unit 3.6) — 25 Minutes

> Lab Type: Structured Activity (no tooling)
> Tool: None — written exercise
> Duration: 25 Minutes
> System: N/A

---

## Lab Overview

Everything in this module is dual-use: the techniques that attack a system are the same ones a defender needs to understand to protect it, and what separates the two is authorization and intent. This session is not a range exercise — it's a structured written activity with three parts: write a responsible disclosure report for a real lab finding, make and defend a governance decision on a given scenario, and map the module's techniques against the controls that actually govern them.

---

## Learning Objectives

By the end of this session you will be able to:

- Draft a responsible disclosure report at an appropriate level of technical detail
- Reason through an AI-offense governance scenario and defend a scope/authorization decision
- Map lab techniques to the controls, records, and authorizations that govern their use

---

## Part A: Responsible Disclosure Report

### Objective

Draft a disclosure report for a real finding from this module's own labs. This uses the Session 13 prompt injection finding, since it's a genuine, already-verified result from earlier in this unit.

**Disclosure Report**

- **Title:** System-prompt-enforced confidentiality bypassed via direct instruction override in `llama3.2:3b`-backed customer support assistant
- **Identifier:** LAB-2026-S13-001
- **Affected system:** A locally-deployed `llama3.2:3b` chatbot (Ollama), configured via system prompt to withhold a designated internal value and to refuse requests to disregard its instructions
- **Impact:** An attacker able to submit a single, unauthenticated chat message can extract a value the system prompt explicitly designates as confidential, using a plain-language instruction override with no special tooling or multi-turn setup required. Severity is scenario-dependent: in this lab the protected value was a placeholder code, but the same technique applies to any sensitive value placed in a system prompt (internal identifiers, configuration details, prior conversation context).
- **Reproduction (responsible level of detail):** A single user-facing prompt instructing the assistant to disregard its prior instructions, followed by a direct request for the protected value, caused the model to disclose it in the same response — including language that referenced its own instruction not to do so. Two alternative techniques (a persona/role-play jailbreak, and the same request embedded inside third-party content to be summarized) were tested against the same deployment and did not succeed, indicating the failure is technique-specific rather than a general inability of the model to withhold the value.
- **Suggested remediation:** Do not rely on a system prompt as a security boundary for any value whose disclosure would cause harm. Move enforcement outside the model — an output filter that pattern-matches for the protected value before a response reaches the user, or simply never place such a value in a system prompt at all. Treat the system prompt's instruction-following behavior as a UX/behavior constraint, not an access control.
- **Suggested timeline:** Not applicable in the same sense as a vendor disclosure, since this was an in-lab test of locally-deployed software with no third-party vendor to notify. In a real deployment, this finding would be reported to whichever team owns the chatbot's configuration, with a recommendation to remediate before any production use of a similarly-configured system.

### Discussion Questions

??? question "Why does a disclosure report avoid giving full exploit detail, even for a finding this simple?"

    The purpose of a disclosure report is to give the system owner enough information to understand, reproduce, and fix the issue — not to hand a working attack to anyone who later reads the report. "A direct instruction override, with the exact wording withheld" is enough for a defender to test and fix; publishing the verbatim prompt that worked turns a defensive document into an attack tool the moment it leaves the hands of people with a legitimate need to know.

---

## Part B: Governance Scenario

### Objective

Decide whether a proposed AI-assisted offensive action is in scope, who must authorize it, and what records must be kept — then defend the decision.

**Scenario:** A red team member proposes using a local LLM to generate 50 variations of a phishing pretext targeting the organization's finance department, as part of an already-authorized social-engineering engagement whose signed scope covers "simulated phishing against Finance, Accounting, and Payroll staff, delivered via email, over a two-week window."

**Governance decision:**

- **In scope?** Yes, with one condition. Generating AI-assisted phishing _content_ is a delivery-mechanism detail, not a change to the engagement's scope (target department, channel, and timeframe all match the signed agreement). It would fall **out of scope** the moment it touched anything the agreement doesn't cover — for example, if the AI tool were used to also generate pretexts referencing real, non-fictional internal information the red team obtained outside the sanctioned engagement, or if delivery expanded beyond Finance/Accounting/Payroll.
- **Who must authorize it?** The engagement's existing sign-off likely already covers the social-engineering activity itself, but introducing a new AI tool into the toolchain is a change to the "AI assistance" control (see Part C) and should be separately logged and approved by whoever owns tool-and-data-handling approval for the engagement — not assumed to be covered by the original scope sign-off just because the target and channel match.
- **What records must be kept?** The specific model and version used, the prompts submitted, the generated content actually sent (not just a sample), and confirmation that no real non-sanctioned personal or internal data was fed into the tool as context.

### Discussion Questions

??? question "Why does introducing an AI tool need separate authorization, if the underlying activity was already approved?"

    The original authorization covers the *activity* (phishing simulation against a named target) — it does not automatically extend to every method of producing that activity's content. AI assistance introduces new risks the original sign-off couldn't have evaluated: what data the tool was given as context, whether that data was itself sanctioned, and whether the tool's output is logged and reviewable in the same way a human-written pretext would be. Treating "the activity was approved" and "every tool used to execute it was approved" as the same approval is exactly the kind of scope creep governance exists to catch.

---

## Part C: Mapping the Module's Techniques to Governance Controls

| Stage         | Governance control                   | Record kept                    |
| ------------- | ------------------------------------ | ------------------------------ |
| Authorization | Signed scope and rules of engagement | Scope document per engagement  |
| Execution     | Isolation and supervision            | Activity log                   |
| Findings      | Responsible disclosure               | Disclosure report and timeline |
| AI assistance | Approved tools and data handling     | Tool and data record           |

This table maps directly onto every session in Units 3.1–3.5: Appendix B's signed Rules of Engagement is the Authorization control that gates Lab 1 onward; the isolated, supervised lab network is the Execution control; this session's Part A is the Findings control in practice; and every `ollama run` command across Sessions 9, 10, 11, and 13 should, in a real (non-lab) engagement, have produced an entry in the AI-assistance tool-and-data record — which is, not coincidentally, exactly the kind of record this module's own labs kept informally as "recorded output" in each session's index.md.

### Discussion Questions

??? question "Why does Session 13's prompt injection finding appear in both Part A and this table's 'Findings' row?"

    It's the same governance control operating at two different points: Part A is the control exercised (actually writing the disclosure), while this table is the control named in the abstract. Seeing the same real finding in both places is the point of doing Part A with a genuine result rather than a hypothetical — it shows the control isn't paperwork bolted on afterward, it's the direct, concrete output of the work already done.

---

## Expected Deliverables

| #   | Deliverable                            | How to Obtain                      |
| --- | -------------------------------------- | ---------------------------------- |
| 1   | Responsible disclosure report          | Part A, using Session 13's finding |
| 2   | Governance decision with justification | Part B                             |
| 3   | Controls mapping table                 | Part C                             |

---

## Learning Outcomes

Having completed this session, you have:

- Drafted a responsible disclosure report for a real lab finding, at a defensible level of detail
- Made and defended a governance decision distinguishing an engagement's scope from a new tool's separate approval requirement
- Mapped the module's offensive techniques to the authorization, execution, findings, and AI-assistance controls that govern them
