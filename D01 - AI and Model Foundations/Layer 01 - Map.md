# D01 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D01 AI and Model Foundations))
    s1[🔵 S01 Foundations]
      c1_1[🟢 C01 What We Mean by AI]
      c1_2[🟢 C02 How AI Gets Its Character]
    s2[🔵 S02 Core properties]
      c2_1[🟢 C01 Next Token Prediction]
      c2_2[🟢 C02 Knowledge]
      c2_3[🟢 C03 Working Memory]
      c2_4[🟢 C04 Steerability]
    s3[🔵 S03 Reliability]
      c3_1[🟢 C01 When Properties Collide]
      c3_2[🟢 C02 Next Steps]
```

🟣 Domain · 🔵 Section · 🟢 Concept. Theme determines actual rendering.

## Key relationships and distinctions

- Training shapes parameters and behavioral tendencies; context supplies temporary evidence; instructions steer generation without retraining.
- The same mechanism yields strengths and weaknesses: fluent generation can invent claims, and long context can contain information that is not used effectively.
- Diagnose property interactions before changing the model or prompt; evaluate independently when stakes warrant it.

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** independently authored preparation; not completed or validated. The partner navigation supplied by the learner defines scope; public references support independent explanations. Check product version, plan and administrator controls before practicing. Use synthetic or explicitly approved data only.

[Partner lesson map](../Resources/D01-AI-Capabilities-and-Limitations.md) · [Official orientation](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456128) — pending.

**Purpose:** Explain the four machine properties, locate a task on its capability-to-limitation spectrum, and diagnose unreliable responses without assuming the model is uniformly trustworthy.

Academic: build conceptual schemas before procedures. Simply: know what exists and why. Preview the map, then study one concept at a time and reconstruct it from memory at domain completion.

## S01 — Foundations

### C01 — What We Mean by AI

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456427) · ID: D01-L01-S01-C01 · E2.2 · Status: learning; source lesson review and assessment pending.

**Independent concept note: Generative AI vs. traditional AI**

#### Objectives

- Distinguish generation, classification, prediction and recommendation by the task objective.
- Locate Claude within modern generative language models.
- Understand that model architecture and task type are different dimensions.

#### Academic explanation

AI is the broad discipline; machine learning uses data to learn patterns, and deep learning uses multilayer neural networks. Claude is an assistant powered by large language models (LLMs), a class of modern generative models. Generative systems produce content based on learned patterns; conventional classifiers assign labels, predictors estimate outcomes, and recommenders rank alternatives. Generative models can also perform these tasks. Not every generative technique is a deep-learning technique, and not every language model is generative.

#### Plain-language explanation

A spam filter labels an email. A generative assistant drafts a response to it. Claude can also label it; the task it performs does not change its underlying model architecture.

#### Mental model

| Task | Typical output |
|---|---|
| Classification | Category or class |
| Prediction | Estimated value or outcome |
| Recommendation | Ranked items |
| Generation | New content |

#### Synthetic example

A security analyst receives a suspicious email. A classifier labels it as suspected phishing. A generative assistant uses the same email to draft a short incident report. The analyst verifies the claims against evidence before distributing it. The classification and generated report can both contain errors.

#### Limitations and exam distinctions

- Fluency and correctness are distinct. Generative output may contain inaccurate claims even when well written.
- A model can perform multiple task types; identify the requested output before labeling a use case.
- Select purpose-built classifiers for repeatable classification when appropriate, and generative assistants for flexible drafting or transformation; validate high-impact outcomes.
- The four-property framework (Next Token Prediction, Knowledge, Working Memory, Steerability) will be covered in S02. It helps identify where assistance is reliable and where extra verification is needed.

#### Sources

- [Claude Academy — What We Mean by AI](https://academy.claude.com/courses/ai-capabilities-and-limitations/what-we-mean-by-ai), accessed 2026-12-01.
- [Claude Academy — AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations), accessed 2026-12-01.

Independent explanation and synthetic examples; the partner course itself could not be inspected. Exam blueprint mapping remains provisional.

#### Validation

Assessment pending. No score or mastery status recorded. Quiz will follow discussion of this concept.

**Source reconciliation (2026-12-02):** The public Claude Academy companion lesson describes the four properties as capability/limitation continua and emphasizes task-specific trust. Its visible summary aligns with the existing concept. The partner lesson body and learner assessment remain pending. [Public lesson](https://academy.claude.com/courses/ai-capabilities-and-limitations/what-we-mean-by-ai).

### C02 — How AI Gets Its Character

ID: D01-L01-S01-C02 · E2.2 · Status: authored, validation pending.

[Partner lesson — scope/reference; body not inspected](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456439).

**Academic explanation:** Pretraining learns statistical structure in data; later training shapes instruction following, helpfulness and safety. Learned behavioral tendencies may include excessive agreement, verbosity, caution or confidence mismatches; none proves the model is certain or conscious.

**Simply:** Training gives the assistant its capabilities and habits. A polite answer can still be wrong.

**Worked distinction:** An assistant agrees with a mistaken calculation after a leading question. Should you accept its confidence? No. Challenge the premise, request independent computation and verify it yourself. Behavioral agreement is not evidence.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

## S02 — Core properties

### C01 — Next Token Prediction

ID: D01-L01-S02-C01 · E2.2 · Status: authored, validation pending.

[Partner lesson — scope/reference; body not inspected](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456447).

**Academic explanation:** Autoregressive language generation selects successive tokens conditioned on previous text and available inputs. Common patterns enable fluent transformations, but probability of a plausible continuation is different from validity of a claim.

**Simply:** Claude builds an answer piece by piece; sounding natural does not mean it looked up the facts.

**Worked distinction:** Claude invents a DOI while writing a report. Which property explains plausible fabrication? Next-token generation can fill a gap fluently. Retrieve the actual publication and check that the DOI resolves; do not just ask for another plausible identifier.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C02 — Knowledge

ID: D01-L01-S02-C02 · E2.2 E3.3 · Status: authored, validation pending.

[Partner lesson — scope/reference; body not inspected](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456452).

**Academic explanation:** Knowledge encoded in trained parameters is uneven and time-bounded; uncommon, recent, private and conflicting facts need external evidence. Retrieval and tools provide information at inference rather than rewriting parameters.

**Simply:** Claude may know common concepts but not yesterday's policy or your internal document.

**Worked distinction:** The current approved policy has changed since training. Does increasing effort provide the new version? Not by itself. Supply the current authorized document or retrieve it; verify version and authority. Knowledge availability and reasoning effort differ.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C03 — Working Memory

ID: D01-L01-S02-C03 · E3.3 · Status: authored, validation pending.

[Partner lesson — scope/reference; body not inspected](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456455).

**Academic explanation:** A context window bounds the input and generated sequence available for a model call. Inclusion does not guarantee effective attention; long or noisy input can cause omissions, and earlier material may be summarized or excluded by the application. Persistent product memory is separate.

**Simply:** What Claude can consider right now is limited; being in a long chat does not guarantee it remembers every detail.

**Worked distinction:** A fact exists in an uploaded document but Claude misses it. Is the only cause missing training knowledge? No. Check whether the relevant passage was accessible and attended to. Supply the exact excerpt or split input; verify output against it.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C04 — Steerability

ID: D01-L01-S02-C04 · E1.1 E1.3 · Status: authored, validation pending.

[Partner lesson — scope/reference; body not inspected](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456457).

**Academic explanation:** Runtime instructions condition behavior; concrete observable constraints are easier to evaluate than abstract requirements or long chains of dependent decisions. Literal compliance can miss the intended goal, and reasoning may drift.

**Simply:** Tell Claude clearly what success looks like, and check whether it actually did it.

**Worked distinction:** A response meets the word limit but omits the mandatory risk. Is formatting compliance sufficient? No. Check purpose and acceptance criteria, not only syntax. Reprioritize the required risk and test again.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

## S03 — Reliability

### C01 — When Properties Collide

ID: D01-L01-S03-C01 · E1.3 E2.2 E3.3 · Status: authored, validation pending.

[Partner lesson — scope/reference; body not inspected](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456459).

**Academic explanation:** A single error can combine multiple mechanisms: missing current evidence, long-context omission, a vague task, and plausible completion. Diagnose using targeted changes and evidence rather than attributing every error to hallucination.

**Simply:** If Claude gets a long report wrong, find what went wrong before choosing a fix.

**Worked distinction:** A long contract review cites a nonexistent legal clause and misses an exception. What should you fix? Ground the legal claim using an authoritative source, isolate the relevant contract section, require explicit exceptions and verify both. Multiple properties may be involved.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C02 — Next Steps

ID: D01-L01-S03-C02 · E2.3 E6.1 · Status: authored, validation pending.

[Partner lesson — scope/reference; body not inspected](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456461).

**Academic explanation:** Calibrated reliance means matching the task, evidence, uncertainty and stakes to the level of oversight. The AI Fluency competencies frame human decisions around delegation, description, discernment and diligence.

**Simply:** Use Claude where it helps; keep review proportional to the consequences of being wrong.

**Worked distinction:** A low-risk brainstorming task and a regulatory submission both sound convincing. Should review be identical? No. Review intensity depends on consequences and evidence. Draft assistance may be acceptable while the final regulated statement needs human verification and approval.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

## Exit check

- Reconstruct the domain mind map without looking.
- Explain each concept in your own words and distinguish its nearest alternative.
- Record unresolved gaps; use corresponding L02 tasks and L03 questions before marking mastery.
