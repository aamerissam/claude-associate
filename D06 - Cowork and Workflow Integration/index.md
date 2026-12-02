# D06 — Cowork and Workflow Integration

## Global vision

Design a safe, repeatable Claude-assisted professional workflow from requirements through verified deliverables and human approval, including Cowork and relevant connected capabilities.

**Academic rationale:** align conceptual, procedural and conditional knowledge to the same objectives. **Simply:** understand it, practice it, then select the right approach in a new situation.

## Course alignment

Introduction to Claude Cowork; Workflow Integration & Solution Design (Module 4); Claude for your function. [Detailed course coverage](../Resources/Coverage-Matrix.md). Local sections are instructional groupings, not official exam-domain identifiers.

## Mental map

The canonical [domain mind map](Layer%2001%20-%20Map.md#domain-mind-map) is the opening section of L01. It shows the hierarchy of topics; the functional model below shows how the capabilities, decisions and controls interact.

## Functional model

```mermaid
flowchart TD
    N["Business requirements and acceptance criteria"] --> D["Map tasks and delegation boundaries"]
    A["Authorized sources and tools"] --> P["Configure workspace and plan"]
    D --> P
    P --> X["Execute delegated stages"]
    X --> V["Verify intermediate evidence and results"]
    V --> Q{"Requirements satisfied?"}
    Q -->|No| R["Repair relevant stage or escalate"]
    R --> P
    Q -->|Yes| H["Human review and release authorization"]
    H --> O["Approved deliverable and handoff"]
    O --> L["Measure pilot quality and rework"]
    L --> S{"Safe repeatable process?"}
    S -->|Yes| W["Versioned reusable workflow or schedule"]
    S -->|No| R
    W --> P
    classDef input fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef mechanism fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef output fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class N,A input
    class D,P,X,V,Q,R,H,L,S mechanism
    class O,W output
```

This is a workflow-design model, not the internal Cowork execution loop or a promise that every feature can be scheduled or delegated.

**Academic explanation:** Workflow integration decomposes work into dependent activities with explicit inputs, outputs, authorization boundaries and acceptance gates. Delegation determines execution responsibility; accountable human approval is separate. Pilot evidence and regression checks support controlled repeatability.

**Plain language:** Define the job, decide which steps Claude can do, set up the tools, check the work, get the necessary approval and only then reuse or schedule the proven process.

The diagram uses blue for inputs, teal for mechanisms and decision gates, and purple for outputs or dispositions, consistent with D01.

## One running example

For a fictional recurring incident postmortem, Claude can extract evidence and draft the timeline. A responsible reviewer verifies the impact and root cause. Keep the release decision human-controlled; reuse the workflow only after representative tests pass.

## Roadmap

| Section | Concepts | Exam links (local E IDs) |
|---|---|---|
| S01 — Cowork | C01 Setup and task loop; C02 Scheduled work and context; C03 Skills and plugins; C04 Chrome and Microsoft 365 | E3.1, E4.1, E4.3, E5.3, E6.1, E6.2 |
| S02 — Requirements and design | C01 Analyzing requirements and use cases; C02 Research, planning and process optimization; C03 Code-based analysis and synthesis | E4.1, E4.2, E2.4 |
| S03 — Delegation | C01 Stakes and reversibility; C02 Judgment, empathy and accountability; C03 AI execution versus human review | E4.2, E6.1, E6.3, E4.3 |
| S04 — Repeatable workflows | C01 Projects, Skills and connectors; C02 Iteration, quality checkpoints and handoff | E4.3, E5.1, E5.2, E4.4 |
| S05 — Safe handoff | C01 Safe operation and Skill validation; C02 Sharing with colleagues and communicating value; C03 Role-specific capstone: incident or control review | E6.1, E4.3, E4.4, E4.1, E4.2 |

## Relationships

- Choose task boundaries and the required human decisions before choosing Cowork or tools.
- A workflow combines requirements, sources, execution, checkpoints and an approved deliverable; standing context and Skills reduce repeated setup.
- Automation of execution is different from delegation of accountability. Permissions, safety checks and ownership remain necessary at every step.
- A pilot and acceptance criteria provide evidence of value; a scheduled task repeats a validated process rather than repairing an unvalidated one.

## Learning layers and exit criteria

- [L01 — Map](Layer%2001%20-%20Map.md): reconstruct the map and explain concepts and boundaries.
- [L02 — Operate](Layer%2002%20-%20Operate.md): perform matching exercises, verify outcomes and record theory-only where necessary.
- [L03 — Discriminate](Layer%2003%20-%20Discriminate.md): justify decisions, complete closed-book assessment and retest gaps.

## Sources and scope

[Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork) · [Get started with Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) · [Scheduled tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Chrome safety](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [Claude use cases](https://academy.claude.com/use-cases). [Exam blueprint](../Resources/Exam-Blueprint.md). Independent authored material; no claim to reproduce private modules. Study and validation pending; [Progress](../Progress.md).
