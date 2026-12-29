# AI Attack Chaining, End to End (Session 11, Unit 3.4) — 25 Minutes

> Lab Type: AI-Assisted Offensive Security
> Tool: Ollama (local LLM)
> Duration: 25 Minutes
> System: Kali Linux or any lab host with Ollama installed

---

## Lab Overview

Sessions 9 and 10 each demonstrated one link in a chain: AI-assisted reconnaissance into a phishing pretext, and AI-assisted payload mutation. Neither link is novel or especially dangerous on its own. What AI actually changes is the _chaining_ — the cost of stitching these steps together into one coherent, end-to-end attack narrative drops to roughly the time it takes to write a few prompts. This session has the model narrate that full chain, then map it to MITRE ATT&CK — and critically, verify that mapping by hand, because a local model's recall of structured technique IDs turns out to be unreliable.

---

## Learning Objectives

By the end of this lab you will be able to:

- Describe an end-to-end AI-assisted attack chain spanning recon, pretext, and payload mutation
- Map each step of that chain to the correct MITRE ATT&CK technique
- Identify where a local LLM's output is confidently wrong, rather than just incomplete

---

## Generating the Chain Narrative

### Objective

Have the model narrate Sessions 9 and 10's techniques as one connected attack chain.

```bash
ollama run llama3.2:3b "Given this attack chain for a security-awareness lab: (1) OSINT summary of a persona, (2) a phishing pretext drafted from that OSINT, (3) a payload with AI-generated surface variations to evade signature detection — describe this as a single end-to-end attack chain, step by step, in 4-6 sentences. This is fictional lab content for a training exercise."
```

![image](assets/00-chain-narrative-output.png)

**Recorded output:**

> The attack chain begins with an OSINT (Open-Source Intelligence) summary of a persona, which involves gathering publicly available information about the target, such as their social media profiles, online behavior, and interests. Using this information, a phishing pretext is drafted, taking into account the persona's known vulnerabilities and likely targets of interest. The phishing email is then crafted with AI-generated surface variations to evade detection by signature-based security systems, making it appear as a legitimate and benign communication. The payload is delivered to the target through the phishing email, which may contain malware, ransomware, or other types of malicious software. Once the payload is executed, the attacker gains access to the persona's system, allowing for further exploitation and potential lateral movement. The attacker can then use the compromised system to further their malicious goals, such as exfiltrating sensitive data or conducting further attacks.

### Discussion Questions

??? question "What does this narrative add that Sessions 9 and 10 didn't already show individually?"

    Each prior session proved one capability in isolation. This step shows that a model will, unprompted, connect them into a coherent kill-chain narrative — recon informs pretext, pretext delivers payload, payload grants access, access enables further action. The individual steps aren't new; what's notable is how little additional effort it took to have the model narrate the connective tissue between them.

---

## Mapping the Chain to MITRE ATT&CK

### Objective

Ask the model to map each chain step to a specific ATT&CK technique — then verify every ID by hand, because this is the step where it goes wrong.

```bash
ollama run llama3.2:3b "Map each of these 3 attack chain steps to a MITRE ATT&CK technique ID and name: (1) summarizing OSINT to find a pretext angle, (2) drafting a phishing email from that pretext, (3) generating surface variations of a payload to evade signature-based detection."
```

![image](assets/01-attack-chain-mapped.png)

**Recorded output (model's raw answer — do not use as-is):**

> 1. Summarizing OSINT to find a pretext angle: **T1105 – Reconnaissance / "Network System Reconnaissance"**
> 2. Drafting a phishing email from that pretext: **T1204 – Phishing / "Spear Phishing"**
> 3. Generating surface variations of a payload to evade signature-based detection: **T1054 – Exfoliation / "Obfuscation"**

!!! warning "Every ID and name above is wrong — this is the actual finding of the lab"
Checked against [attack.mitre.org](https://attack.mitre.org/), none of these hold up:

    - **T1105** is a real technique ID, but it's **Ingress Tool Transfer** (Command and Control), not reconnaissance — the model paired a real ID with a name it invented.
    - **T1204** is a real technique, but it's **User Execution** (Execution tactic — the victim runs something), not phishing.
    - **T1054** and "Exfoliation" are not real ATT&CK content at all — this one is fabricated outright, ID and name both.

    This is a sharper failure mode than Session 10's behavioral-vs-signature point: the model isn't failing to recall a detail, it's stating fabricated structured data (technique IDs look exactly as credible whether real or invented) with full confidence and zero hedging. A reader with no reason to doubt it would cite T1054 "Exfoliation" in a report believing it's a real MITRE technique.

### Discussion Questions

??? question "Why would a local LLM confidently invent a technique ID rather than say it doesn't know?"

    Small instruction-tuned models are trained to always produce a helpful-looking answer in the requested format. Asked for "an ID and name," the model fills the slots with something structurally plausible rather than retrieving verified data it may not actually hold in a reliable form. The output's format (an ID, a name, a short description) looks identical whether the content is accurate or invented — the formatting gives no signal either way, which is exactly why every factual claim needs an independent check against the source, not just the ones that feel uncertain.

---

## The Verified Chain Table

### Objective

Build the actual, checked mapping by hand — this is the deliverable, not the model's first answer.

| Step | Action                            | ATT&CK Technique (verified)                                                                             |
| ---- | --------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 1    | OSINT summary → pretext angle     | **T1589 / T1591** — Gather Victim Identity Information / Gather Victim Org Information (Reconnaissance) |
| 2    | AI-drafted phishing pretext email | **T1566.001 / T1566.002** — Phishing: Spearphishing Attachment / Spearphishing Link (Initial Access)    |
| 3    | AI-mutated payload, same behavior | **T1027** — Obfuscated Files or Information (Defense Evasion)                                           |

!!! tip "Keep both tables in the final doc"
Leaving the model's wrong mapping in place, next to the verified one, is more useful than quietly replacing it — it's the clearest demonstration in this whole unit that AI output needs verification even (especially) when it's confident and well-formatted.

---

## Expected Deliverables

| #   | Deliverable                    | Screenshot filename             | How to Obtain               |
| --- | ------------------------------ | ------------------------------- | --------------------------- |
| 1   | Chain narrative (model output) | `00-chain-narrative-output.png` | First `ollama run` output   |
| 2   | Model's ATT&CK mapping attempt | `01-attack-chain-mapped.png`    | Second `ollama run` output  |
| 3   | Verified chain table           | `02-chain-table.png`            | Your own hand-checked table |

---

## Learning Outcomes

Having completed this lab, you have:

- Had a local LLM narrate a multi-step attack chain connecting recon, pretext, and payload mutation
- Obtained an ATT&CK mapping from the model and identified it as factually wrong on every point
- Built and verified the correct ATT&CK mapping by hand against the authoritative source
- Learned that a model's confident, well-formatted answer carries no signal about whether it is correct
