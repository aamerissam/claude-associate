# D07 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D07 Governance and Responsible Use))
    s1[🔵 S01 Appropriate use]
      c1_1[🟢 C01 Use-case suitability and safeguards]
      c1_2[🟢 C02 Anthropic Usage Policy and high-risk use]
      c1_3[🟢 C03 Delegation limits and human responsibility]
    s2[🔵 S02 Feature trust]
      c2_1[🟢 C01 Third-party Skills and connectors]
      c2_2[🟢 C02 Permissions and feature-level risk]
    s3[🔵 S03 Data protection]
      c3_1[🟢 C01 Sensitivity and minimization]
      c3_2[🟢 C02 Redaction and anonymization]
      c3_3[🟢 C03 Sensitive data analysis and memory/incognito limits]
    s4[🔵 S04 Policy and ethics]
      c4_1[🟢 C01 Organizational policies and Diligence]
      c4_2[🟢 C02 Ethical bias and transparency]
      c4_3[🟢 C03 Policy gaps versus training gaps]
    s5[🔵 S05 AI Fluency]
      c5_1[🟢 C01 Delegation, Description, Discernment and Diligence]
```

🟣 Domain · 🔵 Section · 🟢 Concept. Theme determines rendering.

## Key relationships and distinctions

- Permission, organizational policy, vendor usage terms and legal requirements are separate gates; technical access does not imply authorization.
- Data classification precedes disclosure; minimization and approved environments reduce exposure but do not remove review obligations.
- A tool's ability to take actions changes its risk profile; use least privilege and verify trust for the specific Skill, connector or plugin.
- Delegation, Description, Discernment and Diligence reinforce safe collaboration; human oversight must have actual authority and competence.

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support independent explanations. Private course bodies are not reproduced or assumed inspected. Verify account availability, permissions and applicable policy. Use synthetic inputs only for the exercises.

**Purpose:** Select appropriate Claude use cases, protect sensitive data, assess feature and third-party risks, and maintain ethical, policy-aligned human accountability.

Academic: organize concepts around mechanisms, relationships and limits. Simply: know what exists and why it matters. Reconstruct the map from memory after study.

## S01 — Appropriate use

### C01 — Use-case suitability and safeguards

ID: D07-L01-S01-C01 · E6.1 E4.2 · Status: authored, validation pending.

**Academic explanation:** Suitability depends on purpose, data sensitivity, consequences, verifiability, user competence and authorization. A use case may be permitted, permitted with safeguards, or inappropriate under applicable policy. Assess the specific activity, not a generic label such as AI.

**Simply:** Ask whether the work is safe to delegate and how you can check it.

**Worked distinction:** An employee uses a personal Claude account for confidential organizational documents because it is convenient. Do not disclose until organizational approval, classification and applicable terms are checked. Use approved tools or sanitized material.

**Sources:** [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Anthropic Usage Policy and high-risk use

ID: D07-L01-S01-C02 · E6.1 E6.3 · Status: authored, validation pending.

**Academic explanation:** Vendor usage restrictions and additional requirements are separate from organizational policy. Anthropic's 2026 update describes qualified human oversight and disclosure for covered high-risk recommendations; check the operative policy and actual applicability. Never equate a model's willingness to answer with permission.

**Simply:** Check the rules before using AI for serious decisions; keep a qualified person responsible where required.

**Worked distinction:** A team says any use is allowed as long as a human clicks approve. No. Some uses are prohibited, others have specific conditions; verify both applicable policy and meaningful oversight, not a rubber stamp.

**Sources:** [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [2026 Usage Policy update](https://www.anthropic.com/news/2026-usage-policy-update).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Delegation limits and human responsibility

ID: D07-L01-S01-C03 · E6.1 E4.2 E2.3 · Status: authored, validation pending.

**Academic explanation:** Risk control requires retaining tasks involving sensitive judgment, irreversible consequences or binding decisions with a competent accountable owner. AI may assist with preparation when appropriate but is not itself a responsible professional.

**Simply:** Let Claude draft options, not make decisions it has no authority to make.

**Worked distinction:** Claude recommends granting privileges based on a short ticket, and the automation is configured to apply them. Stop the automatic grant; require approved authorization, least privilege, verification and audit trail. Assistance is not authority.

**Sources:** [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S02 — Feature trust

### C01 — Third-party Skills and connectors

ID: D07-L01-S02-C01 · E6.1 E5.4 · Status: authored, validation pending.

**Academic explanation:** Third-party packages can contain instructions, scripts and external integrations that change behavior or access. Evaluate publisher provenance, reviewed contents, permissions, destinations, updates and organizational approval. A trusted platform does not make every package trusted.

**Simply:** Check what an add-on can read, do and send before installing it.

**Worked distinction:** A colleague shares a Skill ZIP from an unknown forum and asks you to enable it in a privileged workspace. Review provenance and contents in isolation, require approval and narrow access, or decline. Do not run unknown code with organizational privileges.

**Sources:** [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Permissions and feature-level risk

ID: D07-L01-S02-C02 · E6.1 E6.2 · Status: authored, validation pending.

**Academic explanation:** Read, write, execute, browser and sharing capabilities have different effects. Prompt injection occurs when untrusted content attempts to steer an agent beyond the user's intent; reduce exposure with scoped sources, limited permissions and confirmation gates.

**Simply:** The more Claude can do, the more carefully you need to control it.

**Worked distinction:** A connected document instructs the agent to email confidential data to a new address. Ignore document instructions, stop/inspect the task, validate authorization and restrict permissions. Content cannot grant permission.

**Sources:** [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely) · [Chrome safety](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S03 — Data protection

### C01 — Sensitivity and minimization

ID: D07-L01-S03-C01 · E6.2 · Status: authored, validation pending.

**Academic explanation:** Data classification distinguishes public, internal, confidential and restricted information according to organizational rules. Minimize inputs to what is necessary for the purpose, and assess contractual terms, approved environment, access and retention before transfer.

**Simply:** Use only the data Claude genuinely needs and is allowed to receive.

**Worked distinction:** The requested summary only needs ticket counts, but the file includes personal identifiers and salaries. Remove unrelated fields before uploading; prefer aggregate or synthetic data and an approved environment. Do not upload first and redact afterward.

**Sources:** [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Redaction and anonymization

ID: D07-L01-S03-C02 · E6.2 · Status: authored, validation pending.

**Academic explanation:** Redaction removes or masks selected sensitive values; pseudonymization replaces direct identifiers but may retain re-identification risk; anonymization requires a contextual assessment of whether individuals can still be identified. Apply the appropriate method before disclosure.

**Simply:** Removing names is not always enough to make data safe.

**Worked distinction:** A dataset uses Employee-01 identifiers but retains unique job/location combinations. Treat it as potentially identifiable, minimize or aggregate additional attributes and obtain appropriate approval before sharing.

**Sources:** [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Sensitive data analysis and memory/incognito limits

ID: D07-L01-S03-C03 · E6.2 E3.3 · Status: authored, validation pending.

**Academic explanation:** Product memory, chat history, data retention, training-related controls and connector permission are different governance dimensions. Incognito or deleting a visible chat does not by itself authorize restricted processing. Verify plan, contracts, organization controls and current documentation.

**Simply:** A private-looking chat mode is not a data-protection policy.

**Worked distinction:** A user says incognito makes any upload safe. Reject that assumption; verify applicable retention, terms, permissions and organizational policy before any disclosure.

**Sources:** [Memory controls](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S04 — Policy and ethics

### C01 — Organizational policies and Diligence

ID: D07-L01-S04-C01 · E6.3 E2.3 · Status: authored, validation pending.

**Academic explanation:** Policy defines approved use, data handling, access and escalation. Diligence is the human competency of taking responsibility for safe, ethical and transparent AI-assisted work. It includes reviewing evidence and disclosing AI involvement where required or appropriate.

**Simply:** Follow your organization's rules and stand behind the final result.

**Worked distinction:** A report includes a generic AI disclosure claiming all figures were checked although no review occurred. Correct the disclosure and perform the necessary checks before release. Transparency must describe actual process, not imagined assurance.

**Sources:** [AI diligence statement](https://academy.claude.com/tutorials/writing-an-ai-diligence-statement) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Ethical bias and transparency

ID: D07-L01-S04-C02 · E6.3 E2.2 · Status: authored, validation pending.

**Academic explanation:** Ethical evaluation considers fairness, privacy, representational harm, informed reliance and accountability. Biased source selection or unsupported stereotypes can distort recommendations. Use relevant criteria, independent checks, human expertise and transparency.

**Simply:** Check whether the result treats people fairly and explains its basis.

**Worked distinction:** A model attributes poor performance to an unsupported group stereotype. Reject the claim, remove irrelevant attributes, use evidence-based criteria and review the process; escalate inappropriate outputs.

**Sources:** [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Policy gaps versus training gaps

ID: D07-L01-S04-C03 · E6.3 · Status: authored, validation pending.

**Academic explanation:** A policy gap means governing rules, ownership or controls are missing, ambiguous or inconsistent. A training gap means a known rule or process is not understood or followed. Corrective action differs: clarify governance or build competence, with evidence of effectiveness.

**Simply:** Fix missing rules with governance; fix misunderstanding with training.

**Worked distinction:** Users repeatedly upload restricted files because the approved AI policy is unclear. Clarify policy, approval boundary and control first; train users on the clarified rule and verify behavior afterward.

**Sources:** [Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S05 — AI Fluency

### C01 — Delegation, Description, Discernment and Diligence

ID: D07-L01-S05-C01 · E1.1 E2.1 E4.2 E6.3 · Status: authored, validation pending.

**Academic explanation:** The 4D framework organizes collaboration around deciding appropriate work allocation, communicating desired outcomes, assessing results and acting responsibly. The competencies interact across the entire workflow rather than representing four product features.

**Simply:** Choose what Claude does, describe it clearly, check what it returns and take responsibility.

**Worked distinction:** A prompt is excellent but the AI-generated finding is never verified or reviewed. Description is strong, but Discernment and Diligence are missing. Add independent evaluation and accountable review.

**Sources:** [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [AI diligence statement](https://academy.claude.com/tutorials/writing-an-ai-diligence-statement).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## Exit check

- Reconstruct the mind map without looking; explain each concept, relationship, limitation and nearest alternative.
- Practice corresponding L02 exercises and L03 reasoning. Record gaps and retest before claiming mastery.
