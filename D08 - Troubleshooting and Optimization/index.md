# D08 — Troubleshooting and Optimization

## Global vision

Diagnose degraded Claude results or workflows systematically, isolate prompt/context/model/configuration causes, select the smallest appropriate fix and verify restored quality.

**Academic rationale:** align conceptual, procedural and conditional knowledge to the same objectives. **Simply:** understand it, practice it, then select the right approach in a new situation.

## Course alignment

Troubleshooting & Optimization (Associate Certification · Module 7; outline and introduction supplied 2026-12-02); cross-cutting support for revised guide E1, E3 and E5. [Detailed course coverage](../Resources/Coverage-Matrix.md). Local sections are instructional groupings, not the official exam-domain identifiers.

| Official Module 7 lesson | Our section |
|---|---|
| Diagnosing Underperforming Prompts & Outputs | S01 — Diagnose; S02 — Configuration faults |
| Adjusting Approach from Feedback | S03-C01 — Controlled comparisons and acceptance tests; D03-S03 |
| Optimizing Workflows | S03-C02 — Improve repeatable workflows and verify restored quality; D06-S04 |
| Module 7 Quiz | Official checkpoint pending; independent D08 assessment available |
| Module Complete | Official completion checkpoint pending |

The supplied introduction advocates a repeatable diagnosis sequence rather than abandoning the task or making random changes. The exact private lesson procedure and quiz contents remain unverified.

## Mental map

The canonical [domain mind map](Layer%2001%20-%20Map.md#domain-mind-map) is the opening section of L01. It shows the hierarchy of topics; the functional model below shows how the capabilities, decisions and controls interact.

## Functional model

```mermaid
flowchart TD
    F["Observed defect and reviewer feedback"] --> D["Define failed acceptance criterion"]
    B["Baseline inputs, settings and expected result"] --> D
    D --> H["Form root-cause hypothesis"]
    H --> C["Classify: prompt, context, model or configuration"]
    C --> I["Apply one targeted correction"]
    I --> T["Retest against baseline and edge cases"]
    T --> Q{"Defect fixed without regression?"}
    Q -->|No| H
    Q -->|Yes| M["Measure quality, cost and review effort"]
    M --> O["Verified correction and updated baseline"]
    classDef input fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef mechanism fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef output fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class F,B input
    class D,H,C,I,T,Q,M mechanism
    class O output
```

The sequence is independently authored and aligned with the supplied Module 7 introduction; the exact official lesson procedure has not been inspected.

**Academic explanation:** Diagnostic optimization is a feedback-controlled process: operationalize the failure as a testable discrepancy, form a causal hypothesis, intervene on the relevant variable, and compare the outcome to a stable baseline and regression cases. Improvement is defined by accepted end-to-end quality, not a single favorable retry.

**Plain language:** Find the exact failure, work out the likely cause, change one relevant thing, and test whether it fixes the problem without breaking anything else.

The diagram uses blue for inputs, teal for mechanisms and decision gates, and purple for outputs or dispositions, consistent with D01.

## One running example

A fictional weekly report begins citing an obsolete policy. Preserve the failed output, inspect the source version and connector access, restore an authorized current source, and rerun the same report plus a missing-source case. Only close the gap if both meet their criteria.

## Roadmap

| Section | Concepts | Exam links (local E IDs) |
|---|---|---|
| S01 — Diagnose | C01 Prompt and specification gaps; C02 Context problems and recovery; C03 Model or effort mismatch | E1.3, E3.3, E3.2 |
| S02 — Configuration faults | C01 Knowledge freshness and connector access; C02 Persistent instructions and Skill versions; C03 Memory and isolation | E5.2, E5.4, E5.3, E3.3 |
| S03 — Optimize and verify | C01 Controlled comparisons and acceptance tests; C02 Improve repeatable workflows and verify restored quality | E5.4, E1.3, E3.2, E4.3 |

## Relationships

- A visible symptom is not a unique cause. Use a known acceptance criterion and controlled tests to identify the failing factor.
- Check inputs, scope and source availability before changing model or effort.
- Source freshness, instruction scope, Skill version, connector access and memory are independent configuration variables.
- Optimization minimizes total effort and risk at acceptable quality; verified regression results are more meaningful than a single successful retry.

## Learning layers and exit criteria

- [L01 — Map](Layer%2001%20-%20Map.md): reconstruct the map and explain concepts and boundaries.
- [L02 — Operate](Layer%2002%20-%20Operate.md): perform matching exercises, verify outcomes and record theory-only where necessary.
- [L03 — Discriminate](Layer%2003%20-%20Discriminate.md): justify decisions, complete closed-book assessment and retest gaps.

## Sources and scope

[Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Model choice](https://academy.claude.com/tutorials/choosing-the-right-claude-model) · [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Memory controls](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit). [Exam blueprint](../Resources/Exam-Blueprint.md). Independent authored material; no claim to reproduce private modules. Study and validation pending; [Progress](../Progress.md).
