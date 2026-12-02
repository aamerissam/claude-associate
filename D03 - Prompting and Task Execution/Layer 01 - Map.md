# D03 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D03 Prompting and Task Execution))
    s1[🔵 S01 Effective prompts]
      c1_1[🟢 C01 Role and context]
      c1_2[🟢 C02 Task and audience]
      c1_3[🟢 C03 Output format]
      c1_4[🟢 C04 Constraints and source evidence]
    s2[🔵 S02 Decomposition]
      c2_1[🟢 C01 Staged prompting and task sequencing]
      c2_2[🟢 C02 Intermediate validation and checkpoints]
      c2_3[🟢 C03 Research and analysis strategies]
      c2_4[🟢 C04 Drafting and brainstorming strategies]
    s3[🔵 S03 Diagnostic iteration]
      c3_1[🟢 C01 Missing or ambiguous requirements]
      c3_2[🟢 C02 Revise versus restart]
      c3_3[🟢 C03 Persistent versus task-level instructions]
```

🟣 Domain · 🔵 Section · 🟢 Concept. Theme determines rendering.

## Key relationships and distinctions

- A prompt describes the deliverable, process and constraints; context provides evidence. Neither can grant unavailable capabilities.
- Decomposition limits error propagation by validating intermediate outputs before dependent steps.
- Iteration is the Description–Discernment loop: communicate, evaluate, isolate the defect, improve and test.

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support the independent study notes. Private module bodies are not reproduced or assumed inspected. Check current feature availability and organizational permission. Use synthetic data for labs.

**Purpose:** Translate a professional need into a verifiable instruction, decompose complex work and improve outputs by diagnosing the real cause of a failure.

Academic: organize conceptual knowledge before application. Simply: know the features and why they exist. Reconstruct the map from memory after study.

## S01 — Effective prompts

### C01 — Role and context

ID: D03-L01-S01-C01 · E1.1 · Status: authored, validation pending.

**Academic explanation:** A role supplies a perspective or audience-relevant frame; context supplies the facts, background, inputs and definitions necessary for the task. A role is not credentials or evidence.

**Simply:** Tell Claude who it is writing for and what it needs to know, rather than pretending the role guarantees expertise.

**Worked distinction:** A role prompt claims legal expertise but no jurisdiction or text is supplied. Supply authorized legal sources and relevant jurisdiction, and retain qualified review. Role prompting alone does not establish competence or truth.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Task and audience

ID: D03-L01-S01-C02 · E1.1 · Status: authored, validation pending.

**Academic explanation:** Task specification converts the business goal into an action and measurable acceptance criteria. Audience changes terminology, emphasis and depth, not the underlying facts. Product, process and performance descriptions are useful lenses from AI Fluency.

**Simply:** Say exactly what should be produced, for whom and how you will know it is good.

**Worked distinction:** The user wants a management decision but receives a technical log dump. Clarify the deliverable and audience, then ask for the decision, supporting evidence and unresolved issues; retain technical detail as an appendix.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Output format

ID: D03-L01-S01-C03 · E1.1 E2.4 · Status: authored, validation pending.

**Academic explanation:** Output format constrains structure: prose, table, JSON, document or artifact. Examples and schema help specify fields, order and allowed values; structural validity is distinct from factual correctness.

**Simply:** Specify the shape you want, then check both the shape and the contents.

**Worked distinction:** A perfectly formatted table contains made-up due dates. Keep the schema, add an evidence-only and unknown-value rule, and verify the rows against the source. Formatting cannot prevent unsupported content by itself.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Claude 101](https://academy.claude.com/courses/claude-101).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C04 — Constraints and source evidence

ID: D03-L01-S01-C04 · E1.1 E6.2 · Status: authored, validation pending.

**Academic explanation:** Constraints delimit allowable operations, content, sources, risk and priorities. Separate authoritative inputs from instructions; specify how to handle ambiguity, missing facts, confidentiality and conflicts. The five-component partner heading does not disclose its precise framework; this independent checklist uses role, context, task, format and constraints.

**Simply:** Define what Claude may use, what it must avoid and what to do if it cannot know.

**Worked distinction:** A prompt asks for a complete answer and forbids guessing, but key data is absent. Ask for missing information or mark it unknown; completeness cannot override grounding. Make the conflict explicit.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S02 — Decomposition

### C01 — Staged prompting and task sequencing

ID: D03-L01-S02-C01 · E1.2 E4.1 · Status: authored, validation pending.

**Academic explanation:** Decompose a complex objective into subproblems with explicit inputs and outputs; dependencies determine order. Parallelize only independent work. A small verified intermediate state makes later stages easier to inspect.

**Simply:** Break big jobs into smaller steps that can be checked.

**Worked distinction:** Claude produces a polished report in one pass but calculations and evidence are mixed. Separate extraction, calculation, synthesis and review. Verify each dependency before letting it influence the conclusion.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Intermediate validation and checkpoints

ID: D03-L01-S02-C02 · E1.2 E2.1 · Status: authored, validation pending.

**Academic explanation:** A checkpoint is an explicit acceptance gate that prevents a defective intermediate result from becoming a premise. Check completeness, calculation, citations and assumptions before moving downstream.

**Simply:** Stop and check the important steps before building on them.

**Worked distinction:** A downstream graph is wrong because extraction dropped one row. Repair and re-verify extraction first, then regenerate dependent stages; editing the final graph alone hides the upstream problem.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Research and analysis strategies

ID: D03-L01-S02-C03 · E1.2 E3.1 E4.1 · Status: authored, validation pending.

**Academic explanation:** Research needs a question, scope, source quality and evidence trail. Analysis needs definitions, dataset completeness, units, a computation method and testable assumptions. Use approved Research or code execution when appropriate.

**Simply:** Research finds and checks evidence; analysis transforms evidence into a result.

**Worked distinction:** Which technique best supports exact totals over a spreadsheet: more descriptive prose or computation? Use code/spreadsheet calculations and validate the data. For changing facts, use current source retrieval rather than relying only on trained knowledge.

**Sources:** [Research](https://support.claude.com/en/articles/11088861-use-research-on-claude) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C04 — Drafting and brainstorming strategies

ID: D03-L01-S02-C04 · E1.2 E1.1 · Status: authored, validation pending.

**Academic explanation:** Drafting needs audience, tone, structure and factual boundaries; brainstorming favors diversity and explicit evaluation criteria after generation. Separate ideation from factual verification and selection.

**Simply:** Generate options freely, then judge them against the real constraints.

**Worked distinction:** A brainstorm suggests a feature that the organization has not enabled. Treat it as an option, not an established capability. Verify availability and risk before proposing implementation.

**Sources:** [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Claude 101](https://academy.claude.com/courses/claude-101).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S03 — Diagnostic iteration

### C01 — Missing or ambiguous requirements

ID: D03-L01-S03-C01 · E1.3 · Status: authored, validation pending.

**Academic explanation:** An output defect may reflect incomplete inputs, underspecified success criteria, conflicting constraints or capability limits. Correct the smallest causal factor; define the failure before changing the prompt.

**Simply:** Before retrying, find out what information or instruction was missing.

**Worked distinction:** A response is concise but lacks a mandatory figure that was never supplied. Provide the figure or request it; higher effort cannot recover an unavailable private fact.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Revise versus restart

ID: D03-L01-S03-C02 · E1.3 E3.3 · Status: authored, validation pending.

**Academic explanation:** A follow-up can repair a local defect while retaining valuable context. A fresh session with a verified handoff is preferable when long history, contradictions or stale instructions dominate. Preserve decisions and unresolved issues.

**Simply:** Fix one thing in the same chat; start clean when the conversation itself is the problem.

**Worked distinction:** The last six revisions contradict the approved format and Claude keeps reverting. Use a clean context with the current approved specification and source, not more conflicting additions.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Persistent versus task-level instructions

ID: D03-L01-S03-C03 · E5.3 E1.3 · Status: authored, validation pending.

**Academic explanation:** Persistent guidance captures stable, reusable defaults; task-level prompts express the specific current objective and exceptions. Put policies at their appropriate scope and avoid repeating temporary details globally.

**Simply:** Keep recurring rules in the workspace or Skill, and put the unique request in the prompt.

**Worked distinction:** A global instruction contains a client-specific deadline and affects unrelated work. Move task-specific detail to the scoped request or project. Test the reusable instruction with unrelated synthetic cases.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## Exit check

- Reconstruct the mind map from memory and explain every concept, its purpose and limits.
- Explain the key relationships and use the linked L02/L03 sections to address gaps.
