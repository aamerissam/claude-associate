# D03 / L03 — Discriminate

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support the independent study notes. Private module bodies are not reproduced or assumed inspected. Check current feature availability and organizational permission. Use synthetic data for labs.

## Decision method

Identify the need, constraints and stakes; compare plausible approaches; select the smallest appropriate intervention; verify it. Worked examples teach reasoning; answer closed-book questions only after studying, and record mistakes and retests.

## S01 — Effective prompts

### C01 — Role and context

ID: D03-L03-S01-C01 · E1.1 · Assessment pending.

**Worked scenario:** A role prompt claims legal expertise but no jurisdiction or text is supplied.

**Decision and reasoning:** Supply authorized legal sources and relevant jurisdiction, and retain qualified review. Role prompting alone does not establish competence or truth.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C02 — Task and audience

ID: D03-L03-S01-C02 · E1.1 · Assessment pending.

**Worked scenario:** The user wants a management decision but receives a technical log dump.

**Decision and reasoning:** Clarify the deliverable and audience, then ask for the decision, supporting evidence and unresolved issues; retain technical detail as an appendix.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C03 — Output format

ID: D03-L03-S01-C03 · E1.1 E2.4 · Assessment pending.

**Worked scenario:** A perfectly formatted table contains made-up due dates.

**Decision and reasoning:** Keep the schema, add an evidence-only and unknown-value rule, and verify the rows against the source. Formatting cannot prevent unsupported content by itself.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Claude 101](https://academy.claude.com/courses/claude-101).

### C04 — Constraints and source evidence

ID: D03-L03-S01-C04 · E1.1 E6.2 · Assessment pending.

**Worked scenario:** A prompt asks for a complete answer and forbids guessing, but key data is absent.

**Decision and reasoning:** Ask for missing information or mark it unknown; completeness cannot override grounding. Make the conflict explicit.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

## S02 — Decomposition

### C01 — Staged prompting and task sequencing

ID: D03-L03-S02-C01 · E1.2 E4.1 · Assessment pending.

**Worked scenario:** Claude produces a polished report in one pass but calculations and evidence are mixed.

**Decision and reasoning:** Separate extraction, calculation, synthesis and review. Verify each dependency before letting it influence the conclusion.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C02 — Intermediate validation and checkpoints

ID: D03-L03-S02-C02 · E1.2 E2.1 · Assessment pending.

**Worked scenario:** A downstream graph is wrong because extraction dropped one row.

**Decision and reasoning:** Repair and re-verify extraction first, then regenerate dependent stages; editing the final graph alone hides the upstream problem.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

### C03 — Research and analysis strategies

ID: D03-L03-S02-C03 · E1.2 E3.1 E4.1 · Assessment pending.

**Worked scenario:** Which technique best supports exact totals over a spreadsheet: more descriptive prose or computation?

**Decision and reasoning:** Use code/spreadsheet calculations and validate the data. For changing facts, use current source retrieval rather than relying only on trained knowledge.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Research](https://support.claude.com/en/articles/11088861-use-research-on-claude) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

### C04 — Drafting and brainstorming strategies

ID: D03-L03-S02-C04 · E1.2 E1.1 · Assessment pending.

**Worked scenario:** A brainstorm suggests a feature that the organization has not enabled.

**Decision and reasoning:** Treat it as an option, not an established capability. Verify availability and risk before proposing implementation.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Claude 101](https://academy.claude.com/courses/claude-101).

## S03 — Diagnostic iteration

### C01 — Missing or ambiguous requirements

ID: D03-L03-S03-C01 · E1.3 · Assessment pending.

**Worked scenario:** A response is concise but lacks a mandatory figure that was never supplied.

**Decision and reasoning:** Provide the figure or request it; higher effort cannot recover an unavailable private fact.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C02 — Revise versus restart

ID: D03-L03-S03-C02 · E1.3 E3.3 · Assessment pending.

**Worked scenario:** The last six revisions contradict the approved format and Claude keeps reverting.

**Decision and reasoning:** Use a clean context with the current approved specification and source, not more conflicting additions.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

### C03 — Persistent versus task-level instructions

ID: D03-L03-S03-C03 · E5.3 E1.3 · Assessment pending.

**Worked scenario:** A global instruction contains a client-specific deadline and affects unrelated work.

**Decision and reasoning:** Move task-specific detail to the scoped request or project. Test the reusable instruction with unrelated synthetic cases.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

## Closed-book domain assessment

Without notes, explain the following and request an original 5–10 question scenario quiz with answers withheld until attempted.

1. Effective prompts: compare Role and context with Constraints and source evidence in a realistic scenario. Identify the appropriate choice, evidence and review requirement.

2. Decomposition: compare Staged prompting and task sequencing with Drafting and brainstorming strategies in a realistic scenario. Identify the appropriate choice, evidence and review requirement.

3. Diagnostic iteration: compare Missing or ambiguous requirements with Persistent versus task-level instructions in a realistic scenario. Identify the appropriate choice, evidence and review requirement.

Record assessment results, misconception type and retest in Progress.md. No mastery inferred.
