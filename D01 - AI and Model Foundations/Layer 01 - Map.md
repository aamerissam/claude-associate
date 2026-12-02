# D01 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D01 AI and Model Foundations))
    s1[🔵 S01 Foundations]
      c11[🟢 C01 What We Mean by AI]
      c12[🟢 C02 How AI Gets Its Character]
    s2[🔵 S02 Core properties]
      c21[🟢 C01 Next Token Prediction]
      c22[🟢 C02 Knowledge]
      c23[🟢 C03 Working Memory]
      c24[🟢 C04 Steerability]
    s3[🔵 S03 Reliability]
      c31[🟢 C01 When Properties Collide]
      c32[🟢 C02 Next Steps]
```

🟣 Domain · 🔵 Section · 🟢 Concept or topic group. The explicit markers encode hierarchy independently of the theme; actual diagram colors depend on Obsidian's renderer and theme.

Official lesson sequence mapped to our existing identifiers.

## Key relationships and distinctions

- Training shapes learned knowledge and behavior; prompting steers the trained model.
- Knowledge differs from working context; steering instructions are part of that context.
- All four properties influence generation; generation does not establish truth.

## Study navigation

[Official course mapping](../Resources/D01-AI-Capabilities-and-Limitations.md) — based on learner-supplied partner navigation, 2026-12-01. Video contents not inspected. Preserve the D/L/S/C identifiers. All sections and concepts are headings in this layer file.

## S01 — Foundations (official section: Getting started)

- Orientation: [Intro to AI Capabilities and Limitations](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456128) — review pending.

### C01 — What We Mean by AI

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456427) · ID: D01-L01-S01-C01 · Status: learning; source lesson review and assessment pending.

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

### C02 — How AI Gets Its Character

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456439) — planned. Scope to be defined from the lesson, rather than assuming it is limited to pretraining and fine-tuning.

## S02 — Core properties

### C01 — Next Token Prediction

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456447) — planned.

### C02 — Knowledge

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456452) — planned.

### C03 — Working Memory

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456455) — planned.

### C04 — Steerability

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456457) — planned.

Each lesson has an official Try it out activity. See [L02 practice map](Layer%2002%20-%20Operate.md). Exact lesson explanations will be grounded in supplied or accessible material.

## S03 — Reliability (official section: Putting it all together and next steps)

### C01 — When Properties Collide

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456459) — planned.

### C02 — Next Steps

[Official lesson](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456461) — planned.

Calibrated trust and AI Fluency / 4D framework are possible supplementary topics, not named standalone lessons in the supplied official roadmap. Add only with clear source attribution.

Complete each official Try it out exercise alongside its corresponding concept; record practice in [L02 — Operate](Layer%2002%20-%20Operate.md). L03 holds independently designed scenario-based analysis. No video completion inferred.

Current: D01-L01-S01-C01; existing independent lesson note presented, source lesson review and assessment pending.

[Domain scope and layers](index.md) · [Exam coverage matrix](../Resources/Coverage-Matrix.md)
