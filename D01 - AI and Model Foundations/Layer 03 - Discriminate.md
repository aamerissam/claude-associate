# D01 / L03 — Discriminate

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** independently authored preparation; not completed or validated. The partner navigation supplied by the learner defines scope; public references support independent explanations. Check product version, plan and administrator controls before practicing. Use synthetic or explicitly approved data only.

## Decision method

Determine the task and stakes; identify the competing features or causes; select the smallest appropriate intervention; justify it and verify the outcome. The worked cases below teach reasoning. Closed-book self-checks follow, with no answer key until an attempt.

## S01 — Foundations

### C01 — What We Mean by AI

ID: D01-L03-S01-C01 · E2.2 · Assessment pending.

**Worked scenario:** A manager calls every automated rule an LLM. Is this justified?

**Decision and reasoning:** No. Separate an AI technique from its output/task type. A fixed rule need not learn; a generative model can execute a classification task.

**Transfer check:** change one constraint in the scenario (available evidence, permissions, time or risk as applicable) and explain whether your decision changes. Validate with L02 evidence and [A1](https://academy.claude.com/courses/ai-capabilities-and-limitations/what-we-mean-by-ai).

### C02 — How AI Gets Its Character

ID: D01-L03-S01-C02 · E2.2 · Assessment pending.

**Worked scenario:** An assistant agrees with a mistaken calculation after a leading question. Should you accept its confidence?

**Decision and reasoning:** No. Challenge the premise, request independent computation and verify it yourself. Behavioral agreement is not evidence.

**Transfer check:** change one constraint in the scenario (available evidence, permissions, time or risk as applicable) and explain whether your decision changes. Validate with L02 evidence and [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

## S02 — Core properties

### C01 — Next Token Prediction

ID: D01-L03-S02-C01 · E2.2 · Assessment pending.

**Worked scenario:** Claude invents a DOI while writing a report. Which property explains plausible fabrication?

**Decision and reasoning:** Next-token generation can fill a gap fluently. Retrieve the actual publication and check that the DOI resolves; do not just ask for another plausible identifier.

**Transfer check:** change one constraint in the scenario (available evidence, permissions, time or risk as applicable) and explain whether your decision changes. Validate with L02 evidence and [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C02 — Knowledge

ID: D01-L03-S02-C02 · E2.2 E3.3 · Assessment pending.

**Worked scenario:** The current approved policy has changed since training. Does increasing effort provide the new version?

**Decision and reasoning:** Not by itself. Supply the current authorized document or retrieve it; verify version and authority. Knowledge availability and reasoning effort differ.

**Transfer check:** change one constraint in the scenario (available evidence, permissions, time or risk as applicable) and explain whether your decision changes. Validate with L02 evidence and [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C03 — Working Memory

ID: D01-L03-S02-C03 · E3.3 · Assessment pending.

**Worked scenario:** A fact exists in an uploaded document but Claude misses it. Is the only cause missing training knowledge?

**Decision and reasoning:** No. Check whether the relevant passage was accessible and attended to. Supply the exact excerpt or split input; verify output against it.

**Transfer check:** change one constraint in the scenario (available evidence, permissions, time or risk as applicable) and explain whether your decision changes. Validate with L02 evidence and [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C04 — Steerability

ID: D01-L03-S02-C04 · E1.1 E1.3 · Assessment pending.

**Worked scenario:** A response meets the word limit but omits the mandatory risk. Is formatting compliance sufficient?

**Decision and reasoning:** No. Check purpose and acceptance criteria, not only syntax. Reprioritize the required risk and test again.

**Transfer check:** change one constraint in the scenario (available evidence, permissions, time or risk as applicable) and explain whether your decision changes. Validate with L02 evidence and [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

## S03 — Reliability

### C01 — When Properties Collide

ID: D01-L03-S03-C01 · E1.3 E2.2 E3.3 · Assessment pending.

**Worked scenario:** A long contract review cites a nonexistent legal clause and misses an exception. What should you fix?

**Decision and reasoning:** Ground the legal claim using an authoritative source, isolate the relevant contract section, require explicit exceptions and verify both. Multiple properties may be involved.

**Transfer check:** change one constraint in the scenario (available evidence, permissions, time or risk as applicable) and explain whether your decision changes. Validate with L02 evidence and [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C02 — Next Steps

ID: D01-L03-S03-C02 · E2.3 E6.1 · Assessment pending.

**Worked scenario:** A low-risk brainstorming task and a regulatory submission both sound convincing. Should review be identical?

**Decision and reasoning:** No. Review intensity depends on consequences and evidence. Draft assistance may be acceptable while the final regulated statement needs human verification and approval.

**Transfer check:** change one constraint in the scenario (available evidence, permissions, time or risk as applicable) and explain whether your decision changes. Validate with L02 evidence and [A](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [F](https://academy.claude.com/courses/ai-fluency-framework-foundations).

## Closed-book domain assessment

Answer before reviewing the worked cases. Use a separate chat or cover the notes. Explain the evidence and why an alternative is worse.

1. Reconstruct S01 (Foundations) and explain a realistic scenario comparing at least two of its concepts. Select an intervention and state how you would verify it.

2. Reconstruct S02 (Core properties) and explain a realistic scenario comparing at least two of its concepts. Select an intervention and state how you would verify it.

3. Reconstruct S03 (Reliability) and explain a realistic scenario comparing at least two of its concepts. Select an intervention and state how you would verify it.

Ask GPT for an original 5–10 question scenario quiz covering the listed objective IDs; record score, reasoning errors and retest evidence in Progress.md. No mastery inferred.
