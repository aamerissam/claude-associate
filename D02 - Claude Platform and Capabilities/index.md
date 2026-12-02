# D02 — Claude Platform and Capabilities

## Global vision

Choose an appropriate work surface, capability, model, effort and context strategy for a professional task.

**Academic rationale:** organize a domain around its underlying capabilities, their application and conditional selection. **Simply:** understand the whole topic, practice it, then make the right decision in a new situation.

## Mental map

The canonical [domain mind map](Layer%2001%20-%20Map.md#domain-mind-map) is the opening section of L01. It shows the hierarchy of topics; the functional model below shows how the capabilities, decisions and controls interact.

## Functional model

```mermaid
flowchart TD
    T["Task and required deliverable"] --> S["Select work surface"]
    P["Plan, admin policy and permissions"] --> S
    S --> C["Select capabilities"]
    K["Relevant evidence and context"] --> E["Configure task context"]
    C --> E
    E --> M["Select model and effort"]
    M --> X["Execute with authorized tools"]
    X --> O["Draft, analysis or artifact"]
    O --> V{"Meets acceptance criteria?"}
    V -->|Yes| A["Validated deliverable"]
    V -->|No| R["Diagnose missing context, capability or reasoning"]
    R --> S
    classDef input fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef mechanism fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef output fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class T,P,K input
    class S,C,E,M,X,V,R mechanism
    class O,A output
```

This is a human capability-selection model, not Claude's internal tool-routing architecture. Availability, context behavior and permissions vary by account.

**Academic explanation:** Capability selection is a constrained decision problem: the required output, available tools, permissions and context determine feasible execution paths; model capability and effort influence execution quality and resource use within that feasible set. Validate the result before concluding that the selected combination is adequate.

**Plain language:** Choose the right workspace and tools first, supply the relevant information, then choose the model and effort. Check the result rather than assuming a stronger model solves every problem.

The diagram uses blue for inputs, teal for mechanisms and decision gates, and purple for outputs or dispositions, consistent with D01.

## One running example

A recurring synthetic audit report needs approved source retrieval, a reusable procedure and an editable deliverable. Use an authorized connector or a verified snapshot, a scoped Project/Skill where appropriate, and an Artifact or document. Select a suitable available model and verify every material finding. The components are complementary, not interchangeable.

## Roadmap

| Section | Concepts | Exam links (local E IDs) |
|---|---|---|
| S01 — Entry points | C01 Claude chat and first conversations; C02 Web, desktop, mobile and work modes; C03 Choose the work surface | E3.1, E6.1 |
| S02 — Capability layer | C01 Projects and reusable workspaces; C02 Artifacts and deliverables; C03 Skills and connectors; C04 Enterprise Search and Research; C05 File and image inputs and code-executed analysis | E3.1, E5.1, E2.4, E5.2 |
| S03 — Models and effort | C01 Fable, Opus, Sonnet and Haiku; C02 Availability, speed and resource consumption; C03 Model versus effort; C04 Cost per completed task | E3.2, E3.1, E1.3 |
| S04 — Context management | C01 Context limits and relevant evidence; C02 Summarize, restart and persistent context; C03 Memory controls and incognito | E3.3, E5.1, E6.2 |

## Relationships

- Select the work surface and required capabilities before optimizing model or effort.
- A Project organizes reusable context; a Skill encodes procedure; a connector reaches an authorized source; an Artifact is a deliverable.
- Research investigates iteratively, Enterprise Search finds organizational information, and code execution supports reproducible calculation.
- Model capability, effort, context and feature availability are separate dimensions. Verify plan and admin settings.

## Learning layers and exit criteria

- [L01 — Map](Layer%2001%20-%20Map.md): explain and reconstruct the mind map; recall each concept and distinction.
- [L02 — Operate](Layer%2002%20-%20Operate.md): complete the matching exercises and verify results; record theory-only where necessary.
- [L03 — Discriminate](Layer%2003%20-%20Discriminate.md): justify decisions and complete an original closed-book quiz; patch and retest gaps.

## Sources and scope

[C](https://academy.claude.com/courses/claude-101) · [M](https://academy.claude.com/tutorials/choosing-the-right-claude-model) · [P](https://support.claude.com/en/articles/9517075-what-are-projects) · [AR](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) · [SK](https://support.claude.com/en/articles/12512176-what-are-skills) · [ES](https://support.claude.com/en/articles/12489464-use-enterprise-search) · [R](https://support.claude.com/en/articles/11088861-use-research-on-claude) · [ME](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [CO](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork). [Course mapping](../Resources/Coverage-Matrix.md) · [Exam blueprint](../Resources/Exam-Blueprint.md). Labels E refer to our local mapping of revised guide objectives; content is original study material, not an official question bank. No learning progress inferred.

## Status

Authored; study, practice and validation pending. See [Progress](../Progress.md).
