# D04 — Evaluation and Validation

## Global vision

Evaluate Claude-assisted outputs against evidence, purpose and consequences; detect failure patterns, verify claims and calculations, and choose a suitable review and output format.

**Academic rationale:** align conceptual, procedural and conditional knowledge to the same learning objectives. **Simply:** understand it, practice it, then choose correctly in a new situation.

## Course alignment

Evaluating & Validating Claude’s Output (Module 3); AI Fluency Discernment and Diligence. [Detailed course coverage](../Resources/Coverage-Matrix.md). Local sections are instructional groupings, not the official examination domain identifiers.

## Mental map

The canonical [domain mind map](Layer%2001%20-%20Map.md#domain-mind-map) is the opening section of L01. It shows the hierarchy of topics; the functional model below shows how the capabilities, decisions and controls interact.

## Functional model

```mermaid
flowchart TD
    O["Candidate AI output"] --> D["Discernment: compare against criteria"]
    E["Authoritative evidence and calculations"] --> D
    R["Purpose, audience and stakes"] --> D
    D --> F["Identify factual errors, omissions or bias"]
    F --> V["Independent verification and risk-based review"]
    V --> Q{"Fit for intended use?"}
    Q -->|Correctable| C["Revise and recheck"]
    C --> D
    Q -->|Unsupported or high-risk| S["Reject or escalate"]
    Q -->|Yes| A["Adapt format and audience"]
    A --> H["Check final version and obtain required approval"]
    H --> B["Accepted deliverable"]
    classDef input fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef mechanism fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef output fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class O,E,R input
    class D,F,V,Q,C,A,H mechanism
    class S,B output
```

A conceptual quality-control process, not a guarantee that any particular review catches every error. Mandatory review requirements depend on the actual use case.

**Academic explanation:** Output evaluation is criterion-referenced assurance. Discernment tests accuracy, completeness and fitness against evidence; Diligence adjusts verification depth and approval to risk. Adaptation may alter presentation, so the final version must preserve validated claims and material caveats.

**Plain language:** Check whether the answer is correct, complete and useful. Fix what can be fixed, escalate unsupported conclusions, and check the final version before releasing it.

The diagram uses blue for inputs, teal for mechanisms and decision gates, and purple for outputs or dispositions, consistent with D01.

## One running example

A fictional audit brief accurately reports nine of twelve passed checks but omits a critical failure. Detect the omission using the source checklist, restore the material finding, verify the revised summary and obtain the required human approval.

## Roadmap

| Section | Concepts | Exam links (local E IDs) |
|---|---|---|
| S01 — Discernment | C01 Accuracy and completeness; C02 Relevance and fitness for purpose | E2.1 |
| S02 — Failure patterns | C01 Hallucinations and fabricated citations; C02 Inconsistency and bias; C03 Fact-checking and grounding | E2.2, E6.3 |
| S03 — Diligence | C01 Review depth and escalation; C02 Human correction, approval and accountability | E2.3, E6.3, E2.1 |
| S04 — Adaptation | C01 Editing for audience and channel; C02 Choosing output formats | E2.4, E3.1 |

## Relationships

- Accuracy, completeness and relevance are separate criteria; polished presentation cannot substitute for them.
- Grounding links assertions to evidence; checking the evidence independently is a separate step.
- Review depth rises with potential harm and irreversible downstream use. Format determines how easily a claim or calculation can be checked.

## Learning layers and exit criteria

- [L01 — Map](Layer%2001%20-%20Map.md): reconstruct the map and explain concepts and their limitations.
- [L02 — Operate](Layer%2002%20-%20Operate.md): execute matching practice and verify outcomes; mark unavailable features theory-only.
- [L03 — Discriminate](Layer%2003%20-%20Discriminate.md): justify feature or intervention selection in realistic scenarios; complete closed-book assessment.

## Sources and scope

[AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) · [Research](https://support.claude.com/en/articles/11088861-use-research-on-claude). [Exam blueprint](../Resources/Exam-Blueprint.md). The notes are independent and do not claim access to every private lesson. Study and validation pending; [Progress](../Progress.md).
