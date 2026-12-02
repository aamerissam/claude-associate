# D08 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D08 Troubleshooting and Optimization))
    s1[🔵 S01 Diagnose]
      c1_1[🟢 C01 Prompt and specification gaps]
      c1_2[🟢 C02 Context problems and recovery]
      c1_3[🟢 C03 Model or effort mismatch]
    s2[🔵 S02 Configuration faults]
      c2_1[🟢 C01 Knowledge freshness and connector access]
      c2_2[🟢 C02 Persistent instructions and Skill versions]
      c2_3[🟢 C03 Memory and isolation]
    s3[🔵 S03 Optimize and verify]
      c3_1[🟢 C01 Controlled comparisons and acceptance tests]
      c3_2[🟢 C02 Improve repeatable workflows and verify restored quality]
```

🟣 Domain · 🔵 Section · 🟢 Concept. Theme determines rendering.

## Key relationships and distinctions

- A visible symptom is not a unique cause. Use a known acceptance criterion and controlled tests to identify the failing factor.
- Check inputs, scope and source availability before changing model or effort.
- Source freshness, instruction scope, Skill version, connector access and memory are independent configuration variables.
- Optimization minimizes total effort and risk at acceptable quality; verified regression results are more meaningful than a single successful retry.

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support independent explanations. Private course bodies are not reproduced or assumed inspected. Verify account availability, permissions and applicable policy. Use synthetic inputs only for the exercises.

**Purpose:** Diagnose degraded Claude results or workflows systematically, isolate prompt/context/model/configuration causes, select the smallest appropriate fix and verify restored quality.

Academic: organize concepts around mechanisms, relationships and limits. Simply: know what exists and why it matters. Reconstruct the map from memory after study.


**Module 7 alignment (learner-supplied outline, 2026-12-02):** S01–S02 correspond to Diagnosing Underperforming Prompts & Outputs; S03-C01 to Adjusting Approach from Feedback; S03-C02 to Optimizing Workflows. See the [domain overview](index.md) for official quiz/completion checkpoints and cross-domain links. Exact lesson bodies are not verified.

**Academic explanation:** Feedback-driven diagnosis is a closed-loop process: compare the observed output with a defined success criterion; formulate a root-cause hypothesis; choose an intervention targeting that cause; measure the new result and check for regressions. The exact official diagnostic sequence has not been inspected; this is the vault's independent model.

**Simply:** Identify what failed and why, change one relevant thing, then check whether it worked without breaking something else.

## S01 — Diagnose

### C01 — Prompt and specification gaps

ID: D08-L01-S01-C01 · E1.3 · Status: authored, validation pending.

**Academic explanation:** Incomplete instructions, missing inputs and inconsistent acceptance criteria can produce incomplete or inappropriate outputs. Identify the smallest failed criterion and test a targeted correction before tuning the model.

**Simply:** Find the missing instruction or fact instead of just saying try harder.

**Worked distinction:** The answer omitted a fact that was never supplied and a format that was never specified. Supply evidence and a precise output contract; a model upgrade cannot resolve missing business requirements.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Context problems and recovery

ID: D08-L01-S01-C02 · E3.3 E1.3 · Status: authored, validation pending.

**Academic explanation:** Long, contradictory or irrelevant context can obscure critical information. A verified summary, focused excerpts, chunking or a clean session can improve access to the needed state. Distinguish missing evidence from evidence present but overlooked.

**Simply:** Keep the important information visible and start fresh when the chat becomes messy.

**Worked distinction:** The model keeps citing an outdated message despite a newer source in a lengthy thread. Isolate the approved source and concise verified handoff, restart if needed, and check the specific claim.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Memory controls](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Model or effort mismatch

ID: D08-L01-S01-C03 · E3.2 E1.3 · Status: authored, validation pending.

**Academic explanation:** More capable models and higher effort can help demanding reasoning, but they do not guarantee correctness or grant tools. Diagnose data/permission/prompt defects first, then compare models/effort at equivalent acceptance quality.

**Simply:** Use stronger reasoning when the problem really needs it, not when the information is missing.

**Worked distinction:** An output is correct but slow and verbose. Clarify requested scope and try reduced effort; compare a lighter model only if quality remains sufficient.

**Sources:** [Model choice](https://academy.claude.com/tutorials/choosing-the-right-claude-model) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S02 — Configuration faults

### C01 — Knowledge freshness and connector access

ID: D08-L01-S02-C01 · E5.2 E5.4 · Status: authored, validation pending.

**Academic explanation:** Recurring failure can arise when the external source changes, a connector loses access, or an obsolete snapshot is retrieved. Inspect source version, permissions, citation and freshness before attributing it to reasoning.

**Simply:** Check whether Claude can see the right current evidence.

**Worked distinction:** A weekly report suddenly has no records from one source after a credential change. Check authorized connector status and permissions, flag incomplete data, restore approved access and rerun; do not fill missing records from memory.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Persistent instructions and Skill versions

ID: D08-L01-S02-C02 · E5.3 E5.4 · Status: authored, validation pending.

**Academic explanation:** Persistent configuration can accumulate contradictions or change behavior after a Skill revision. Compare versioned instructions against a known-good baseline; test on representative inputs, isolate the change and retain rollback options.

**Simply:** If a repeated process gets worse, compare the old and new rules.

**Worked distinction:** A new Skill version unexpectedly changes the approved report schema. Pause rollout, inspect change, restore approved schema/version or correct it with approval, and regression-test.

**Sources:** [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Memory and isolation

ID: D08-L01-S02-C03 · E5.4 E3.3 · Status: authored, validation pending.

**Academic explanation:** Unrelated information may enter through persistent memory, project context, previous messages or retrieved files. Determine the source of carryover; correct only the relevant scope or memory using supported controls.

**Simply:** Remove the wrong carryover, not your whole knowledge base.

**Worked distinction:** A report uses another project's terminology even with a clear current request. Check scope, sources, instructions and memory; isolate the intended context and verify across two fresh cases.

**Sources:** [Memory controls](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S03 — Optimize and verify

### C01 — Controlled comparisons and acceptance tests

ID: D08-L01-S03-C01 · E5.4 E1.3 E3.2 · Status: authored, validation pending.

**Academic explanation:** A controlled test changes one relevant variable at a time against a stable input and rubric. Multiple representative cases reduce the chance of mistaking random variation or an easier example for improvement.

**Simply:** Test the old and new versions on the same problems before declaring success.

**Worked distinction:** A revised prompt fixes one example but invents data when a field is missing. Do not deploy on one successful result. Repair missing-data handling and rerun the full regression set.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Improve repeatable workflows and verify restored quality

ID: D08-L01-S03-C02 · E5.4 E4.3 E3.2 · Status: authored, validation pending.

**Academic explanation:** Optimization evaluates end-to-end accepted deliverables, latency, resource use, human rework, risk and maintainability. Close a gap only when correction and retest evidence show the intended behavior and no material regression.

**Simply:** Optimize the completed, verified work—not just speed or a single answer.

**Worked distinction:** The faster configuration costs less but fails a mandatory evidence check. Keep the compliant baseline or fix the failing check. Compare costs only after required quality and safeguards are met.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Model choice](https://academy.claude.com/tutorials/choosing-the-right-claude-model) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## Exit check

- Reconstruct the mind map without looking; explain each concept, relationship, limitation and nearest alternative.
- Practice corresponding L02 exercises and L03 reasoning. Record gaps and retest before claiming mastery.
