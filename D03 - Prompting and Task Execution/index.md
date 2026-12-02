# D03 — Prompting and Task Execution

## Global vision

Translate a professional need into a verifiable instruction, decompose complex work and improve outputs by diagnosing the real cause of a failure.

**Academic rationale:** align conceptual, procedural and conditional knowledge to the same learning objectives. **Simply:** understand it, practice it, then choose correctly in a new situation.

## Course alignment

Prompting & Task Execution (Module 2); Claude 101: Getting better results. [Detailed course coverage](../Resources/Coverage-Matrix.md). Local sections are instructional groupings, not the official examination domain identifiers.

## Mental map

The canonical [domain mind map](Layer%2001%20-%20Map.md#domain-mind-map) is the opening section of L01. It shows the hierarchy of topics; the functional model below shows how the capabilities, decisions and controls interact.

## Functional model

```mermaid
flowchart TD
    N["Business need and audience"] --> P["Specify task and output"]
    C["Relevant context and sources"] --> P
    R["Constraints and success criteria"] --> P
    P --> D["Decompose and sequence if needed"]
    D --> G["Execute one task or stage"]
    G --> O["Candidate output"]
    O --> V{"Acceptance criteria met?"}
    V -->|Yes, more stages| G
    V -->|Yes, complete| A["Verified deliverable"]
    V -->|No| F["Classify defect and revise"]
    F --> P
    classDef input fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef mechanism fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef output fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class N,C,R input
    class P,D,G,V,F mechanism
    class O,A output
```

The diagram represents an independent prompting workflow; it does not claim to reproduce Anthropic's precise private-course five-component framework.

**Academic explanation:** Prompting converts an intended outcome into observable task requirements and a bounded execution context. Decomposition creates intermediate representations that can be verified before dependent work proceeds. Feedback closes the loop by correcting the specific unmet requirement.

**Plain language:** Tell Claude what you need, provide the evidence and rules, split difficult tasks into checkable steps, and fix the specific problem if an answer fails.

The diagram uses blue for inputs, teal for mechanisms and decision gates, and purple for outputs or dispositions, consistent with D01.

## One running example

For a synthetic incident report, specify the management audience, permitted facts, required sections and treatment of unknowns. Extract and check the timeline before drafting conclusions. If the draft invents an impact figure, correct the evidence rule and recheck the output.

## Roadmap

| Section | Concepts | Exam links (local E IDs) |
|---|---|---|
| S01 — Effective prompts | C01 Role and context; C02 Task and audience; C03 Output format; C04 Constraints and source evidence | E1.1, E2.4, E6.2 |
| S02 — Decomposition | C01 Staged prompting and task sequencing; C02 Intermediate validation and checkpoints; C03 Research and analysis strategies; C04 Drafting and brainstorming strategies | E1.2, E4.1, E2.1, E3.1, E1.1 |
| S03 — Diagnostic iteration | C01 Missing or ambiguous requirements; C02 Revise versus restart; C03 Persistent versus task-level instructions | E1.3, E3.3, E5.3 |

## Relationships

- A prompt describes the deliverable, process and constraints; context provides evidence. Neither can grant unavailable capabilities.
- Decomposition limits error propagation by validating intermediate outputs before dependent steps.
- Iteration is the Description–Discernment loop: communicate, evaluate, isolate the defect, improve and test.

## Learning layers and exit criteria

- [L01 — Map](Layer%2001%20-%20Map.md): reconstruct the map and explain concepts and their limitations.
- [L02 — Operate](Layer%2002%20-%20Operate.md): execute matching practice and verify outcomes; mark unavailable features theory-only.
- [L03 — Discriminate](Layer%2003%20-%20Discriminate.md): justify feature or intervention selection in realistic scenarios; complete closed-book assessment.

## Sources and scope

[Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Claude 101](https://academy.claude.com/courses/claude-101) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations). [Exam blueprint](../Resources/Exam-Blueprint.md). The notes are independent and do not claim access to every private lesson. Study and validation pending; [Progress](../Progress.md).
