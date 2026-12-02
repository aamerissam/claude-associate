# D07 — Governance and Responsible Use

## Global vision

Select appropriate Claude use cases, protect sensitive data, assess feature and third-party risks, and maintain ethical, policy-aligned human accountability.

**Academic rationale:** align conceptual, procedural and conditional knowledge to the same objectives. **Simply:** understand it, practice it, then select the right approach in a new situation.

## Course alignment

Governance, Risk & Responsible Use (Module 6); Cowork safety; AI Fluency. [Detailed course coverage](../Resources/Coverage-Matrix.md). Local sections are instructional groupings, not official exam-domain identifiers.

## Mental map

The canonical [domain mind map](Layer%2001%20-%20Map.md#domain-mind-map) is the opening section of L01. It shows the hierarchy of topics; the functional model below shows how the capabilities, decisions and controls interact.

## Functional model

```mermaid
flowchart TD
    U["Proposed use case and expected benefit"] --> G["Assess suitability and risk"]
    P["Applicable policy, terms and legal constraints"] --> G
    D["Data sensitivity and action scope"] --> G
    G --> Q{"Permitted and appropriate?"}
    Q -->|No or uncertain| S["Stop, seek approval or choose alternative"]
    Q -->|Yes| M["Minimize data and verify feature trust"]
    M --> L["Least privilege and delegation boundaries"]
    L --> X["Authorized AI-assisted execution"]
    X --> V["Evidence, fairness and human review"]
    V --> A{"Required safeguards satisfied?"}
    A -->|No| R["Correct or escalate"]
    R --> G
    A -->|Yes| O["Accountable approved outcome"]
    classDef input fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef mechanism fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef output fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class U,P,D input
    class G,Q,M,L,X,V,A,R mechanism
    class S,O output
```

The model is a governance decision aid, not a legal determination or a substitute for current vendor policy, organizational controls or qualified human judgment.

**Academic explanation:** Responsible AI governance applies preventive authorization and data controls, detective evaluation and corrective escalation to a defined use case. Ethical and policy requirements constrain delegation independently of technical capability. Human accountability includes meaningful review and accurate disclosure where applicable.

**Plain language:** Check whether the task is allowed, share only necessary information, limit what the assistant can do, and have the right person verify the result before it is used.

The diagram uses blue for inputs, teal for mechanisms and decision gates, and purple for outputs or dispositions, consistent with D01.

## One running example

A proposed synthetic staff report requires only aggregated ticket counts. Remove unnecessary identifiers, use an approved environment, restrict access and verify the calculation. If the use case or data handling lacks approval, stop rather than rely on incognito mode.

## Roadmap

| Section | Concepts | Exam links (local E IDs) |
|---|---|---|
| S01 — Appropriate use | C01 Use-case suitability and safeguards; C02 Anthropic Usage Policy and high-risk use; C03 Delegation limits and human responsibility | E6.1, E4.2, E6.3, E2.3 |
| S02 — Feature trust | C01 Third-party Skills and connectors; C02 Permissions and feature-level risk | E6.1, E5.4, E6.2 |
| S03 — Data protection | C01 Sensitivity and minimization; C02 Redaction and anonymization; C03 Sensitive data analysis and memory/incognito limits | E6.2, E3.3 |
| S04 — Policy and ethics | C01 Organizational policies and Diligence; C02 Ethical bias and transparency; C03 Policy gaps versus training gaps | E6.3, E2.3, E2.2 |
| S05 — AI Fluency | C01 Delegation, Description, Discernment and Diligence | E1.1, E2.1, E4.2, E6.3 |

## Relationships

- Permission, organizational policy, vendor usage terms and legal requirements are separate gates; technical access does not imply authorization.
- Data classification precedes disclosure; minimization and approved environments reduce exposure but do not remove review obligations.
- A tool's ability to take actions changes its risk profile; use least privilege and verify trust for the specific Skill, connector or plugin.
- Delegation, Description, Discernment and Diligence reinforce safe collaboration; human oversight must have actual authority and competence.

## Learning layers and exit criteria

- [L01 — Map](Layer%2001%20-%20Map.md): reconstruct the map and explain concepts and boundaries.
- [L02 — Operate](Layer%2002%20-%20Operate.md): perform matching exercises, verify outcomes and record theory-only where necessary.
- [L03 — Discriminate](Layer%2003%20-%20Discriminate.md): justify decisions, complete closed-book assessment and retest gaps.

## Sources and scope

[Anthropic Legal Center and Usage Policy](https://www.anthropic.com/legal) · [2026 Usage Policy update](https://www.anthropic.com/news/2026-usage-policy-update) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely) · [Chrome safety](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Memory controls](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [AI diligence statement](https://academy.claude.com/tutorials/writing-an-ai-diligence-statement). [Exam blueprint](../Resources/Exam-Blueprint.md). Independent authored material; no claim to reproduce private modules. Study and validation pending; [Progress](../Progress.md).
