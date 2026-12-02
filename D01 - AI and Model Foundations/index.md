# D01 — AI and Model Foundations

## Global vision

**Objective:** explain how Claude acquires capabilities, generates outputs, responds to context and instructions, and why its outputs can be unreliable.

This domain is our conceptual foundation for later prompting, capability selection, evaluation, configuration, workflow design and troubleshooting. It is a learning domain, not an official examination domain.

Sources: [official course map](../Resources/D01-AI-Capabilities-and-Limitations.md) and [exam coverage audit](../Resources/Coverage-Matrix.md). The lesson titles follow the learner-supplied course navigation; explanations and diagrams below are independently authored. Authenticated videos have not been inspected.

## Mental map

```mermaid
flowchart TD
    D["D01 — AI and Model Foundations"]
    D --> S1["S01 — Foundations"]
    D --> S2["S02 — Core properties"]
    S1 --> C11["C01 — What We Mean by AI"]
    S1 --> C12["C02 — How AI Gets Its Character"]
    S2 --> C21["C01 — Next Token Prediction"]
    S2 --> C22["C02 — Knowledge"]
    S2 --> C23["C03 — Working Memory"]
    S2 --> C24["C04 — Steerability"]
    S1 --> S3["S03 — Reliability"]
    S2 --> S3
    S3 --> C31["C01 — When Properties Collide"]
    S3 --> C32["C02 — Next Steps"]
    classDef section fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef concept fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef synthesis fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class S1,S2 section
    class C11,C12,C21,C22,C23,C24 concept
    class S3,C31,C32 synthesis
```

## Functional model

```mermaid
flowchart TD
    T["Training and post-training"] --> M["Trained model: learned knowledge and behavior"]
    M --> G["Next token prediction"]
    C["Working memory: available context"] --> G
    I["Steering: instructions and examples"] --> G
    G --> O["Generated output"]
    O --> V["Evaluation and validation"]
    classDef input fill:#dbeafe,stroke:#3b82f6,color:#172554
    classDef mechanism fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef output fill:#f3e8ff,stroke:#a855f7,color:#581c87
    class T,C,I input
    class M,G mechanism
    class O,V output
```

Simplified functional model, not an internal implementation specification. Steering instructions are part of context, not an independent source of knowledge; steerability is the model's ability to respond to such guidance. Training changes learned parameters; ordinary prompting generally does not. Knowledge learned during training is distinct from information supplied at inference time, including retrieved sources. Persistent product memory, if available, is also distinct from working context.

Academic explanation: a trained language model generates sequences conditioned on available context. Learned parameters and training objectives shape capabilities and behavior; runtime instructions and evidence condition output.

Plain language: training establishes what Claude can do; the information and instructions it receives influence what it produces.

## The four properties

| Property | Key question | Capability | Limitation |
|---|---|---|---|
| Next Token Prediction | How is the output generated? | Fluent content and flexible pattern completion | Plausibility is not proof of truth |
| Knowledge | What has the model learned? | Broad learned patterns and information | Incomplete, outdated or inaccurate recall |
| Working Memory | What information is accessible now? | Work with supplied context, files and instructions | Context limits, distraction and overlooked details |
| Steerability | How can behavior be guided? | Adapt response to task, format and constraints | Instructions may be missed or conflict |

These properties interact rather than acting as independent modules.

## One running example

A synthetic incident report must be summarized. Learned knowledge supports understanding security terms; the report and relevant evidence form working context; the requested audience, format and constraints steer the answer; token prediction produces text. A fluent but unsupported conclusion illustrates why validation remains necessary. A missing fact can reflect incomplete context, limited learned knowledge or a failure to use the supplied context. Diagnose before selecting an intervention.

## Learning layers and exit criteria

- [L01 — Map](L01%20-%20Map/index.md): explain all four properties, the training/inference distinction and their relationships in one's own words.
- [L02 — Operate](L02%20-%20Operate/index.md): perform the four official Try it out activities or clearly labelled independent alternatives. Observe results and record limitations.
- [L03 — Discriminate](L03%20-%20Discriminate/index.md): diagnose scenarios, distinguish causes, select mitigations and validate outputs. Complete an original domain assessment; review the official course quiz if accessible.

Blue = foundations/input or section; teal = concepts and mechanisms; purple = synthesis/output. The layer labels are separate from this conceptual diagram; no reliance on theme-specific colors.

## Scope boundary

Do not dive into transformer mathematics, gradient derivations, API implementation or model deployment unless necessary for a specific concept. D01 primarily supports hallucination detection and verification, capability/context selection and troubleshooting; later domains teach configuration and execution in detail.

Current status: in progress; C01 lesson presented, assessment pending. No mastery or course completion inferred.
