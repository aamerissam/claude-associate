# D04 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D04 Evaluation and Validation))
    s1[🔵 S01 Discernment]
      c1_1[🟢 C01 Accuracy and completeness]
      c1_2[🟢 C02 Relevance and fitness for purpose]
    s2[🔵 S02 Failure patterns]
      c2_1[🟢 C01 Hallucinations and fabricated citations]
      c2_2[🟢 C02 Inconsistency and bias]
      c2_3[🟢 C03 Fact-checking and grounding]
    s3[🔵 S03 Diligence]
      c3_1[🟢 C01 Review depth and escalation]
      c3_2[🟢 C02 Human correction, approval and accountability]
    s4[🔵 S04 Adaptation]
      c4_1[🟢 C01 Editing for audience and channel]
      c4_2[🟢 C02 Choosing output formats]
```

🟣 Domain · 🔵 Section · 🟢 Concept. Theme determines rendering.

## Key relationships and distinctions

- Accuracy, completeness and relevance are separate criteria; polished presentation cannot substitute for them.
- Grounding links assertions to evidence; checking the evidence independently is a separate step.
- Review depth rises with potential harm and irreversible downstream use. Format determines how easily a claim or calculation can be checked.

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support the independent study notes. Private module bodies are not reproduced or assumed inspected. Check current feature availability and organizational permission. Use synthetic data for labs.

**Purpose:** Evaluate Claude-assisted outputs against evidence, purpose and consequences; detect failure patterns, verify claims and calculations, and choose a suitable review and output format.

Academic: organize conceptual knowledge before application. Simply: know the features and why they exist. Reconstruct the map from memory after study.

## S01 — Discernment

### C01 — Accuracy and completeness

ID: D04-L01-S01-C01 · E2.1 · Status: authored, validation pending.

**Academic explanation:** Accuracy concerns agreement with reliable evidence; completeness concerns coverage of required facts, exceptions and deliverables. A response may be accurate yet incomplete or comprehensive yet wrong.

**Simply:** Check both whether the facts are right and whether anything required is missing.

**Worked distinction:** A summary contains only true claims but omits a material exception. Revise for completeness using the requirements and evidence; do not accept it just because the included facts are accurate.

**Sources:** [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Relevance and fitness for purpose

ID: D04-L01-S01-C02 · E2.1 · Status: authored, validation pending.

**Academic explanation:** Quality depends on the intended use and acceptance criteria: specificity, audience, required coverage, decision utility and constraints. The same text can be useful in a brainstorming context but unfit for submission.

**Simply:** Judge the response by what you actually need it to do.

**Worked distinction:** A long analysis is factually accurate but fails to tell the manager which actions need approval. Adapt it to the purpose, retain evidence and clearly flag decisions required.

**Sources:** [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S02 — Failure patterns

### C01 — Hallucinations and fabricated citations

ID: D04-L01-S02-C01 · E2.2 · Status: authored, validation pending.

**Academic explanation:** Generative outputs may assert unsupported facts or references. A credible-looking citation is not necessarily real, and a real source may not support the associated claim.

**Simply:** Verify the claim and the source, not just the link's appearance.

**Worked distinction:** Claude invents a report title and the link is broken. Retrieve an independent primary source or remove the claim. Asking Claude to insist it is correct is not verification.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Inconsistency and bias

ID: D04-L01-S02-C02 · E2.2 E6.3 · Status: authored, validation pending.

**Academic explanation:** Inconsistency is conflict across claims or calculations. Bias can arise from source selection, learned patterns, framing and evaluation criteria, producing skewed treatment. Test alternative perspectives and check assumptions against evidence.

**Simply:** A response can contradict itself or favor an unsupported perspective even if it sounds polished.

**Worked distinction:** A candidate evaluation relies on a demographic proxy instead of job-relevant criteria. Stop relying on the output; remove inappropriate inputs, apply approved relevant criteria and require accountable human review.

**Sources:** [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Fact-checking and grounding

ID: D04-L01-S02-C03 · E2.2 · Status: authored, validation pending.

**Academic explanation:** Grounding ties assertions to relevant source passages; verification checks that the passage exists, is current, authoritative and entails the claim. Multiple repetitions by a model are not independent sources.

**Simply:** Make Claude show where each claim comes from, then open the source yourself.

**Worked distinction:** Two cited sources disagree about a requirement. Identify dates, authority and scope; resolve using applicable primary evidence or escalate if uncertain. Do not average conflicting rules.

**Sources:** [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [Research](https://support.claude.com/en/articles/11088861-use-research-on-claude).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S03 — Diligence

### C01 — Review depth and escalation

ID: D04-L01-S03-C01 · E2.3 E6.3 · Status: authored, validation pending.

**Academic explanation:** Risk-based assurance matches review rigor to potential consequences, reversibility and competence. Qualified human judgment remains necessary for high-impact decisions and externally binding outputs.

**Simply:** A private draft needs less review than a regulatory filing.

**Worked distinction:** A deadline tempts the team to send an AI-written compliance conclusion without evidence. Escalate or delay release; verify the conclusion with authorized evidence and responsible owner before sending.

**Sources:** [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Human correction, approval and accountability

ID: D04-L01-S03-C02 · E2.1 E2.3 · Status: authored, validation pending.

**Academic explanation:** Evaluation leads to acceptance, revision, rejection or escalation. Correct supported local defects; reject unreliable outputs with no usable evidence; record material corrections and reviewer sign-off.

**Simply:** The human owner decides whether the work is safe to use.

**Worked distinction:** Claude claims it already reviewed a statement that will be shared publicly. Obtain independent review evidence; do not treat the model's own assurance as approval.

**Sources:** [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S04 — Adaptation

### C01 — Editing for audience and channel

ID: D04-L01-S04-C01 · E2.4 · Status: authored, validation pending.

**Academic explanation:** Editing adapts organization, style, precision and confidentiality to the recipient without changing verified facts. Distinguish simplification from omission of essential caveats.

**Simply:** Rewrite for the reader without changing the truth.

**Worked distinction:** A polished client brief removes the uncertainty around an incident's cause. Restore the uncertainty and verify with the owner. Audience adaptation must not conceal a material limitation.

**Sources:** [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Choosing output formats

ID: D04-L01-S04-C02 · E2.4 E3.1 · Status: authored, validation pending.

**Academic explanation:** Select a format based on downstream use, traceability and verification: inline text for quick communication, artifacts/documents for reusable outputs, structured data for downstream processing, and computation for exact analysis. A Skill may produce repeatable deliverables.

**Simply:** Choose the form that makes the result usable and checkable.

**Worked distinction:** A team needs a reusable report and auditable totals, but Claude supplies only paragraphs. Use a structured calculation plus a standalone report/artifact with source references; validate totals before presentation.

**Sources:** [Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## Exit check

- Reconstruct the mind map from memory and explain every concept, its purpose and limits.
- Explain the key relationships and use the linked L02/L03 sections to address gaps.
