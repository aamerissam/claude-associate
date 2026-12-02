# D07 / L03 — Discriminate

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support independent explanations. Private course bodies are not reproduced or assumed inspected. Verify account availability, permissions and applicable policy. Use synthetic inputs only for the exercises.

## Decision method

Identify the objective, evidence, risk and constraints; compare alternatives; choose and justify the smallest appropriate intervention; verify the result. Worked cases teach reasoning; closed-book assessment and retest provide evidence of mastery.

## S01 — Appropriate use

### C01 — Use-case suitability and safeguards

ID: D07-L03-S01-C01 · E6.1 E4.2 · Assessment pending.

**Worked scenario:** An employee uses a personal Claude account for confidential organizational documents because it is convenient.

**Decision and reasoning:** Do not disclose until organizational approval, classification and applicable terms are checked. Use approved tools or sanitized material.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C02 — Anthropic Usage Policy and high-risk use

ID: D07-L03-S01-C02 · E6.1 E6.3 · Assessment pending.

**Worked scenario:** A team says any use is allowed as long as a human clicks approve.

**Decision and reasoning:** No. Some uses are prohibited, others have specific conditions; verify both applicable policy and meaningful oversight, not a rubber stamp.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [2026 Usage Policy update](https://www.anthropic.com/news/2026-usage-policy-update).

### C03 — Delegation limits and human responsibility

ID: D07-L03-S01-C03 · E6.1 E4.2 E2.3 · Assessment pending.

**Worked scenario:** Claude recommends granting privileges based on a short ticket, and the automation is configured to apply them.

**Decision and reasoning:** Stop the automatic grant; require approved authorization, least privilege, verification and audit trail. Assistance is not authority.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

## S02 — Feature trust

### C01 — Third-party Skills and connectors

ID: D07-L03-S02-C01 · E6.1 E5.4 · Assessment pending.

**Worked scenario:** A colleague shares a Skill ZIP from an unknown forum and asks you to enable it in a privileged workspace.

**Decision and reasoning:** Review provenance and contents in isolation, require approval and narrow access, or decline. Do not run unknown code with organizational privileges.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

### C02 — Permissions and feature-level risk

ID: D07-L03-S02-C02 · E6.1 E6.2 · Assessment pending.

**Worked scenario:** A connected document instructs the agent to email confidential data to a new address.

**Decision and reasoning:** Ignore document instructions, stop/inspect the task, validate authorization and restrict permissions. Content cannot grant permission.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely) · [Chrome safety](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search).

## S03 — Data protection

### C01 — Sensitivity and minimization

ID: D07-L03-S03-C01 · E6.2 · Assessment pending.

**Worked scenario:** The requested summary only needs ticket counts, but the file includes personal identifiers and salaries.

**Decision and reasoning:** Remove unrelated fields before uploading; prefer aggregate or synthetic data and an approved environment. Do not upload first and redact afterward.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

### C02 — Redaction and anonymization

ID: D07-L03-S03-C02 · E6.2 · Assessment pending.

**Worked scenario:** A dataset uses Employee-01 identifiers but retains unique job/location combinations.

**Decision and reasoning:** Treat it as potentially identifiable, minimize or aggregate additional attributes and obtain appropriate approval before sharing.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

### C03 — Sensitive data analysis and memory/incognito limits

ID: D07-L03-S03-C03 · E6.2 E3.3 · Assessment pending.

**Worked scenario:** A user says incognito makes any upload safe.

**Decision and reasoning:** Reject that assumption; verify applicable retention, terms, permissions and organizational policy before any disclosure.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Memory controls](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal).

## S04 — Policy and ethics

### C01 — Organizational policies and Diligence

ID: D07-L03-S04-C01 · E6.3 E2.3 · Assessment pending.

**Worked scenario:** A report includes a generic AI disclosure claiming all figures were checked although no review occurred.

**Decision and reasoning:** Correct the disclosure and perform the necessary checks before release. Transparency must describe actual process, not imagined assurance.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [AI diligence statement](https://academy.claude.com/tutorials/writing-an-ai-diligence-statement) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C02 — Ethical bias and transparency

ID: D07-L03-S04-C02 · E6.3 E2.2 · Assessment pending.

**Worked scenario:** A model attributes poor performance to an unsupported group stereotype.

**Decision and reasoning:** Reject the claim, remove irrelevant attributes, use evidence-based criteria and review the process; escalate inappropriate outputs.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

### C03 — Policy gaps versus training gaps

ID: D07-L03-S04-C03 · E6.3 · Assessment pending.

**Worked scenario:** Users repeatedly upload restricted files because the approved AI policy is unclear.

**Decision and reasoning:** Clarify policy, approval boundary and control first; train users on the clarified rule and verify behavior afterward.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

## S05 — AI Fluency

### C01 — Delegation, Description, Discernment and Diligence

ID: D07-L03-S05-C01 · E1.1 E2.1 E4.2 E6.3 · Assessment pending.

**Worked scenario:** A prompt is excellent but the AI-generated finding is never verified or reviewed.

**Decision and reasoning:** Description is strong, but Discernment and Diligence are missing. Add independent evaluation and accountable review.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [AI diligence statement](https://academy.claude.com/tutorials/writing-an-ai-diligence-statement).

## Closed-book domain assessment

Without notes, work through these prompts and explain competing approaches. Request an original 5–10 question quiz with answer key withheld until attempted.

1. Appropriate use: compare Use-case suitability and safeguards with Delegation limits and human responsibility in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

2. Feature trust: compare Third-party Skills and connectors with Permissions and feature-level risk in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

3. Data protection: compare Sensitivity and minimization with Sensitive data analysis and memory/incognito limits in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

4. Policy and ethics: compare Organizational policies and Diligence with Policy gaps versus training gaps in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

5. AI Fluency: compare Delegation, Description, Discernment and Diligence with Delegation, Description, Discernment and Diligence in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

Record results, misconceptions and retest in Progress.md. No mastery inferred.
