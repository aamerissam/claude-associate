# D05 — Configuration and Knowledge Management

## Global vision

Configure a repeatable Claude workspace with appropriately scoped instructions, knowledge, Skills, connectors and memory; maintain its quality and diagnose degradation.

**Academic rationale:** align conceptual, procedural and conditional knowledge to the same learning objectives. **Simply:** understand it, practice it, then choose correctly in a new situation.

## Course alignment

Configuration & Knowledge Management (Associate Certification · Module 5; outline and introduction supplied 2026-12-02); Claude 101; Cowork standing context. [Detailed course coverage](../Resources/Coverage-Matrix.md). Local sections are instructional groupings, not the official examination domain identifiers.

| Official Module 5 lesson | Our section |
|---|---|
| Module Introduction | Global vision: configured baseline versus one-off prompting |
| Configuring Projects | S01 — Project configuration |
| Connectors & Uploaded Knowledge | S02 — Knowledge sources |
| System-Level Instructions That Stick | S03 — Instruction design |
| Maintaining Configurations | S04 — Configuration lifecycle; D08 configuration faults |
| Module 5 Quiz | Official checkpoint pending; independent D05 assessment available |
| Module Complete | Official completion checkpoint pending |

The supplied introduction frames operation as preparing context, instructions and procedures before each conversation and maintaining them over time. The course's precise techniques and quiz contents have not been inspected.

## Mental map

The canonical [domain mind map](Layer%2001%20-%20Map.md#domain-mind-map) is the opening section of L01. It shows the hierarchy of topics; the functional model below shows how the capabilities, decisions and controls interact.

## Functional model

```mermaid
flowchart TD
    I["Scoped persistent instructions"] --> B["Configured Project baseline"]
    K["Curated uploaded knowledge"] --> B
    S["Skills and reusable procedures"] --> B
    C["Approved connectors and permissions"] --> B
    M["Applicable memory and project scope"] --> B
    B --> X["Task execution in configured context"]
    T["Current task and new evidence"] --> X
    X --> O["Candidate deliverable"]
    O --> V{"Consistent and source-correct?"}
    V -->|Yes| A["Verified result"]
    V -->|No| F["Inspect sources, instructions, Skills or access"]
    F --> U["Versioned correction and regression test"]
    U --> B
    classDef input fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef mechanism fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef output fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class I,K,S,C,M,T input
    class B,X,V,F,U mechanism
    class O,A output
```

The baseline is a conceptual composition of available capabilities, not a claim that all context is injected in full or that memory, permissions or instruction precedence work identically across every Claude plan.

**Academic explanation:** A configured baseline separates stable procedural constraints and scoped knowledge from the transient state of a task. Controlled configuration maintenance and representative regression tests reduce drift, while authorization and source freshness remain independent constraints on reliability.

**Plain language:** Set up the right workspace, instructions, knowledge and procedures once. For each new conversation, supply the new facts; if results deteriorate, repair and test the relevant part of the configuration.

The diagram uses blue for inputs, teal for mechanisms and decision gates, and purple for outputs or dispositions, consistent with D01.

## One running example

A synthetic control-review Project uses an approved reporting schema, a versioned control policy and an evidence-extraction Skill. Two unrelated test reports should follow the same format without sharing their facts. When the policy changes, refresh the source and rerun both tests.

## Roadmap

| Section | Concepts | Exam links (local E IDs) |
|---|---|---|
| S01 — Project configuration | C01 Scoped instructions and project boundaries; C02 Knowledge and Skills; C03 Scoped memory and isolation | E5.1, E5.3, E5.2, E3.3, E6.2 |
| S02 — Knowledge sources | C01 Connect versus upload; C02 Curate, refresh and remove noise; C03 Permissions and relevance | E5.2, E3.1, E5.4, E6.1, E6.2 |
| S03 — Instruction design | C01 Global, project and task instructions; C02 Skill construction, testing and versioning | E5.3, E5.1, E4.3 |
| S04 — Configuration lifecycle | C01 Stale knowledge and instruction drift; C02 Skill changes and cross-workstream memory | E5.4, E1.3, E3.3 |

## Relationships

- Instructions specify how to behave; knowledge supplies factual references; Skills encapsulate procedures; connectors enable external access.
- Persistent project context must be scoped by audience, purpose, permissions and source authority.
- Configuration lifecycle requires versioned sources, tests and a controlled rollback when behavior degrades.

## Learning layers and exit criteria

- [L01 — Map](Layer%2001%20-%20Map.md): reconstruct the map and explain concepts and their limitations.
- [L02 — Operate](Layer%2002%20-%20Operate.md): execute matching practice and verify outcomes; mark unavailable features theory-only.
- [L03 — Discriminate](Layer%2003%20-%20Discriminate.md): justify feature or intervention selection in realistic scenarios; complete closed-book assessment.

## Sources and scope

[Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely). [Exam blueprint](../Resources/Exam-Blueprint.md). The notes are independent and do not claim access to every private lesson. Study and validation pending; [Progress](../Progress.md).
