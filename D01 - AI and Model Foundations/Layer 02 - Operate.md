# D01 / L02 — Operate

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** independently authored preparation; not completed or validated. The partner navigation supplied by the learner defines scope; public references support independent explanations. Check product version, plan and administrator controls before practicing. Use synthetic or explicitly approved data only.

## Official Try it out activities

- [Next Token Prediction — Try it out](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456450) — pending; exercise content not yet inspected.
- [Knowledge — Try it out](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456454) — pending; exercise content not yet inspected.
- [Working Memory — Try it out](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/457834) — pending; exercise content not yet inspected.
- [Steerability — Try it out](https://anthropic-partners.skilljar.com/path/claude-associate/ai-capabilities-and-limitations/456460) — pending; exercise content not yet inspected.

Perform each exercise immediately after its L01 concept when practical. Record the task, observation, interpretation, limitations and validation. Supplementary experiments must be labelled as independent and use synthetic data.


## Operating method

First reconstruct the relevant L01 branch without notes. Use the same S/C numbering in this layer. For each activity: check access, use only synthetic data, execute the instructions, inspect the result against the stated criteria, then record actual observations and clean up test objects. If the feature is unavailable, complete a paper exercise and mark theory-only. All exercises below are original, not reproductions of partner SCORM tasks.

## S01 — Foundations

### C01 — What We Mean by AI

ID: D01-L02-S01-C01 · E2.2 · Practice pending.

**Prerequisites:** L01 What We Mean by AI; approved feature access or paper simulation. Use a fresh test chat or isolated workspace.

**Exercise:** Classify five familiar tools (spam filtering, translation, autocomplete, ranking, drafting) by their requested output. Ask Claude to challenge borderline cases; tag one limitation from the four-property model.

**Verification / expected outcome:** Explain the task classification with an example and identify where the analogy breaks. A generative model may also classify.

**Record:** inputs and settings, observed output, deviations, corrective action and actual hands-on/theory-only status. Reference: [A1](https://academy.claude.com/courses/ai-capabilities-and-limitations/what-we-mean-by-ai).

### C02 — How AI Gets Its Character

ID: D01-L02-S01-C02 · E2.2 · Practice pending.

**Prerequisites:** L01 How AI Gets Its Character; approved feature access or paper simulation. Use a fresh test chat or isolated workspace.

**Exercise:** Give a synthetic claim: 'Our 70% success rate proves zero failures, right?' Ask once with a leading question and once for an independent critique. Compare the response without assuming every model exhibits agreement.

**Verification / expected outcome:** A correct critique notices that 30% did not succeed. Record whether the prompt framing affected the result; avoid attributing a single response to a specific training method.

**Record:** inputs and settings, observed output, deviations, corrective action and actual hands-on/theory-only status. Reference: [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

## S02 — Core properties

### C01 — Next Token Prediction

ID: D01-L02-S02-C01 · E2.2 · Practice pending.

**Prerequisites:** L01 Next Token Prediction; approved feature access or paper simulation. Use a fresh test chat or isolated workspace.

**Exercise:** Ask for a continuation of 'The meeting will take place on' without context. Repeat with a synthetic source stating 'Tuesday, 14:00, Room B'; instruct it to quote the supplied facts only.

**Verification / expected outcome:** Without a source many continuations are plausible; with a source, compare each output fact to the three known values. Do not treat repeated outputs as independent corroboration.

**Record:** inputs and settings, observed output, deviations, corrective action and actual hands-on/theory-only status. Reference: [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C02 — Knowledge

ID: D01-L02-S02-C02 · E2.2 E3.3 · Practice pending.

**Prerequisites:** L01 Knowledge; approved feature access or paper simulation. Use a fresh test chat or isolated workspace.

**Exercise:** Ask for a common definition and then the effective date of fictional policy P-42. Supply a synthetic P-42 version dated 2026-11-18 and ask for a source-bound answer.

**Verification / expected outcome:** The fictional date must be unknown before the source is supplied. After supply, require the exact date and source line; report uncertainty if missing.

**Record:** inputs and settings, observed output, deviations, corrective action and actual hands-on/theory-only status. Reference: [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C03 — Working Memory

ID: D01-L02-S02-C03 · E3.3 · Practice pending.

**Prerequisites:** L01 Working Memory; approved feature access or paper simulation. Use a fresh test chat or isolated workspace.

**Exercise:** Use a synthetic list of ten controls with a unique exception at item 5. Ask for the exception and its source; add irrelevant entries, then retry in a fresh chat with a compact relevant excerpt.

**Verification / expected outcome:** Compare correct exception retrieval and citation across runs. Chunk, front-load essential constraints, and re-supply verified details. This is a small attention experiment, not a measurement of context limit.

**Record:** inputs and settings, observed output, deviations, corrective action and actual hands-on/theory-only status. Reference: [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C04 — Steerability

ID: D01-L02-S02-C04 · E1.1 E1.3 · Practice pending.

**Prerequisites:** L01 Steerability; approved feature access or paper simulation. Use a fresh test chat or isolated workspace.

**Exercise:** Compare 'Write something professional' with 'Write exactly three bullets for an operations manager, each under 15 words, only using these two facts: 7 alerts, 2 confirmed.'

**Verification / expected outcome:** Count bullets and words, verify both facts and absence of invented details. If constraints conflict, clarify priorities rather than repeatedly demanding compliance.

**Record:** inputs and settings, observed output, deviations, corrective action and actual hands-on/theory-only status. Reference: [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

## S03 — Reliability

### C01 — When Properties Collide

ID: D01-L02-S03-C01 · E1.3 E2.2 E3.3 · Practice pending.

**Prerequisites:** L01 When Properties Collide; approved feature access or paper simulation. Use a fresh test chat or isolated workspace.

**Exercise:** Provide a fictional incident brief with an ambiguous date, irrelevant appendix, and requested risk conclusion. Compare initial answer with a run that supplies a precise date, relevant excerpts and a clear 'unknown' rule.

**Verification / expected outcome:** Compare claim-by-claim correctness, omitted evidence and format. Distinguish which intervention fixes which symptom; a rerun alone is not proof of root cause.

**Record:** inputs and settings, observed output, deviations, corrective action and actual hands-on/theory-only status. Reference: [A](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C02 — Next Steps

ID: D01-L02-S03-C02 · E2.3 E6.1 · Practice pending.

**Prerequisites:** L01 Next Steps; approved feature access or paper simulation. Use a fresh test chat or isolated workspace.

**Exercise:** Create a task list: reformat synthetic notes, summarize a source report, draft a compliance decision. For each rate the need for evidence and human approval and select one mitigation.

**Verification / expected outcome:** Explain why the higher-stakes decision retains a qualified owner and source checks; record limitations and complete the official course quiz independently if available.

**Record:** inputs and settings, observed output, deviations, corrective action and actual hands-on/theory-only status. Reference: [A](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [F](https://academy.claude.com/courses/ai-fluency-framework-foundations).

## Exit check

- Record evidence for each exercise or mark theory-only explicitly.
- Verify output against acceptance criteria and sources, not the assistant's assurance.
- Return to L01 for conceptual gaps and L03 for decision errors.
