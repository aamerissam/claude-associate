# D05 / L03 — Discriminate

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support the independent study notes. Private module bodies are not reproduced or assumed inspected. Check current feature availability and organizational permission. Use synthetic data for labs.

## Decision method

Identify the need, constraints and stakes; compare plausible approaches; select the smallest appropriate intervention; verify it. Worked examples teach reasoning; answer closed-book questions only after studying, and record mistakes and retests.


**Module 5 alignment (learner-supplied outline, 2026-12-02):** S01 corresponds to Configuring Projects; S02 to Connectors & Uploaded Knowledge; S03 to System-Level Instructions That Stick; S04 to Maintaining Configurations. The section/lesson crosswalk and official quiz/completion checkpoints are in the [domain overview](index.md). Exact lesson bodies are not verified.

**Decision lens (independent):** First determine whether the defect is confined to one task or recurs across separate conversations with the same configured baseline. For a one-off missing fact, repair the task input. For a recurring incorrect format, inspect persistent instructions. For recurring wrong facts, inspect source authority and freshness. For recurring procedural errors, inspect the Skill version and its permissions. Retest representative inputs before declaring the baseline repaired.

## S01 — Project configuration

### C01 — Scoped instructions and project boundaries

ID: D05-L03-S01-C01 · E5.1 E5.3 · Assessment pending.

**Worked scenario:** A finance project begins applying HR-specific wording after a reused instruction.

**Decision and reasoning:** Separate workstreams, remove misplaced instructions and test each scope with synthetic examples.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

### C02 — Knowledge and Skills

ID: D05-L03-S01-C02 · E5.1 E5.2 · Assessment pending.

**Worked scenario:** A Skill embeds obsolete policy text in its procedure and contradicts the current source.

**Decision and reasoning:** Separate stable procedure from current authoritative policy knowledge; remove stale embedded facts and regression-test.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills).

### C03 — Scoped memory and isolation

ID: D05-L03-S01-C03 · E5.1 E3.3 E6.2 · Assessment pending.

**Worked scenario:** A new project repeats a preference from an unrelated client conversation.

**Decision and reasoning:** Inspect scoped instructions, memory and source context; correct or remove the unrelated preference using supported controls and retest in fresh chats.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context).

## S02 — Knowledge sources

### C01 — Connect versus upload

ID: D05-L03-S02-C01 · E5.2 E3.1 · Assessment pending.

**Worked scenario:** A recurring report uses an uploaded copy but the authoritative spreadsheet changes weekly.

**Decision and reasoning:** Use an approved live connector if appropriate or a controlled refresh procedure; record the version used on each run.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search).

### C02 — Curate, refresh and remove noise

ID: D05-L03-S02-C02 · E5.2 E5.4 · Assessment pending.

**Worked scenario:** A newly uploaded policy conflicts with an old draft and Claude cites both as valid.

**Decision and reasoning:** Confirm authoritative status, remove or segregate the old draft, state precedence, and re-run a controlled test.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search).

### C03 — Permissions and relevance

ID: D05-L03-S02-C03 · E5.2 E6.1 E6.2 · Assessment pending.

**Worked scenario:** A shared service credential exposes more records than the requesting user needs.

**Decision and reasoning:** Use narrower permission scope or user-based authorization where available; remove excessive access and re-evaluate the use case.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

## S03 — Instruction design

### C01 — Global, project and task instructions

ID: D05-L03-S03-C01 · E5.3 · Assessment pending.

**Worked scenario:** An instruction to always use bullet points conflicts with a particular requested CSV deliverable.

**Decision and reasoning:** Clarify scope and permitted exceptions. Make the required machine-readable output explicit and test; do not assume all persistent rules have the same priority.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills).

### C02 — Skill construction, testing and versioning

ID: D05-L03-S03-C02 · E5.1 E5.3 E4.3 · Assessment pending.

**Worked scenario:** A new Skill version changes report scope and starts pulling unrelated sources.

**Decision and reasoning:** Suspend rollout, inspect diff and permissions, restore a known-good version where appropriate, then rerun regression cases.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

## S04 — Configuration lifecycle

### C01 — Stale knowledge and instruction drift

ID: D05-L03-S04-C01 · E5.4 E1.3 · Assessment pending.

**Worked scenario:** An old template remains in the knowledge base after instructions were revised.

**Decision and reasoning:** Remove/label stale source, reconcile persistent rules, rerun baseline tests; document fix and owner.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills).

### C02 — Skill changes and cross-workstream memory

ID: D05-L03-S04-C02 · E5.4 E3.3 · Assessment pending.

**Worked scenario:** A recurring workflow suddenly uses another team's output style.

**Decision and reasoning:** Inspect project scope and memory, Skill version and persistent instructions. Restore the correct scope rather than deleting every source.

**Transfer check:** vary one material constraint, explain the resulting decision and verification method. Reference: [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

## Closed-book domain assessment

Without notes, explain the following and request an original 5–10 question scenario quiz with answers withheld until attempted.

1. Project configuration: compare Scoped instructions and project boundaries with Scoped memory and isolation in a realistic scenario. Identify the appropriate choice, evidence and review requirement.

2. Knowledge sources: compare Connect versus upload with Permissions and relevance in a realistic scenario. Identify the appropriate choice, evidence and review requirement.

3. Instruction design: compare Global, project and task instructions with Skill construction, testing and versioning in a realistic scenario. Identify the appropriate choice, evidence and review requirement.

4. Configuration lifecycle: compare Stale knowledge and instruction drift with Skill changes and cross-workstream memory in a realistic scenario. Identify the appropriate choice, evidence and review requirement.

Record assessment results, misconception type and retest in Progress.md. No mastery inferred.
