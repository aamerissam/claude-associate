# D08 / L03 — Discriminate

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support independent explanations. Private course bodies are not reproduced or assumed inspected. Verify account availability, permissions and applicable policy. Use synthetic inputs only for the exercises.

## Decision method

Identify the objective, evidence, risk and constraints; compare alternatives; choose and justify the smallest appropriate intervention; verify the result. Worked cases teach reasoning; closed-book assessment and retest provide evidence of mastery.


**Module 7 alignment (learner-supplied outline, 2026-12-02):** S01–S02 correspond to Diagnosing Underperforming Prompts & Outputs; S03-C01 to Adjusting Approach from Feedback; S03-C02 to Optimizing Workflows. See the [domain overview](index.md) for official quiz/completion checkpoints and cross-domain links. Exact lesson bodies are not verified.

**Feedback interpretation (independent):** A preference complaint may require audience or format adaptation; a factual correction requires evidence and verification; a repeated fault across tasks may indicate persistent configuration or access. Select the correction based on the defect category rather than treating every complaint as a model-capability problem. Keep the original acceptance criteria and verify the new response.

## S01 — Diagnose

### C01 — Prompt and specification gaps

ID: D08-L03-S01-C01 · E1.3 · Assessment pending.

**Worked scenario:** The answer omitted a fact that was never supplied and a format that was never specified.

**Decision and reasoning:** Supply evidence and a precise output contract; a model upgrade cannot resolve missing business requirements.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C02 — Context problems and recovery

ID: D08-L03-S01-C02 · E3.3 E1.3 · Assessment pending.

**Worked scenario:** The model keeps citing an outdated message despite a newer source in a lengthy thread.

**Decision and reasoning:** Isolate the approved source and concise verified handoff, restart if needed, and check the specific claim.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Memory controls](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context).

### C03 — Model or effort mismatch

ID: D08-L03-S01-C03 · E3.2 E1.3 · Assessment pending.

**Worked scenario:** An output is correct but slow and verbose.

**Decision and reasoning:** Clarify requested scope and try reduced effort; compare a lighter model only if quality remains sufficient.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Model choice](https://academy.claude.com/tutorials/choosing-the-right-claude-model) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

## S02 — Configuration faults

### C01 — Knowledge freshness and connector access

ID: D08-L03-S02-C01 · E5.2 E5.4 · Assessment pending.

**Worked scenario:** A weekly report suddenly has no records from one source after a credential change.

**Decision and reasoning:** Check authorized connector status and permissions, flag incomplete data, restore approved access and rerun; do not fill missing records from memory.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search).

### C02 — Persistent instructions and Skill versions

ID: D08-L03-S02-C02 · E5.3 E5.4 · Assessment pending.

**Worked scenario:** A new Skill version unexpectedly changes the approved report schema.

**Decision and reasoning:** Pause rollout, inspect change, restore approved schema/version or correct it with approval, and regression-test.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

### C03 — Memory and isolation

ID: D08-L03-S02-C03 · E5.4 E3.3 · Assessment pending.

**Worked scenario:** A report uses another project's terminology even with a clear current request.

**Decision and reasoning:** Check scope, sources, instructions and memory; isolate the intended context and verify across two fresh cases.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Memory controls](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

## S03 — Optimize and verify

### C01 — Controlled comparisons and acceptance tests

ID: D08-L03-S03-C01 · E5.4 E1.3 E3.2 · Assessment pending.

**Worked scenario:** A revised prompt fixes one example but invents data when a field is missing.

**Decision and reasoning:** Do not deploy on one successful result. Repair missing-data handling and rerun the full regression set.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

### C02 — Improve repeatable workflows and verify restored quality

ID: D08-L03-S03-C02 · E5.4 E4.3 E3.2 · Assessment pending.

**Worked scenario:** The faster configuration costs less but fails a mandatory evidence check.

**Decision and reasoning:** Keep the compliant baseline or fix the failing check. Compare costs only after required quality and safeguards are met.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Model choice](https://academy.claude.com/tutorials/choosing-the-right-claude-model) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

## Closed-book domain assessment

Without notes, work through these prompts and explain competing approaches. Request an original 5–10 question quiz with answer key withheld until attempted.

1. Diagnose: compare Prompt and specification gaps with Model or effort mismatch in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

2. Configuration faults: compare Knowledge freshness and connector access with Memory and isolation in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

3. Optimize and verify: compare Controlled comparisons and acceptance tests with Improve repeatable workflows and verify restored quality in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

Record results, misconceptions and retest in Progress.md. No mastery inferred.
