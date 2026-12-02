# D05 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D05 Configuration and Knowledge Management))
    s1[🔵 S01 Project configuration]
      c1_1[🟢 C01 Scoped instructions and project boundaries]
      c1_2[🟢 C02 Knowledge and Skills]
      c1_3[🟢 C03 Scoped memory and isolation]
    s2[🔵 S02 Knowledge sources]
      c2_1[🟢 C01 Connect versus upload]
      c2_2[🟢 C02 Curate, refresh and remove noise]
      c2_3[🟢 C03 Permissions and relevance]
    s3[🔵 S03 Instruction design]
      c3_1[🟢 C01 Global, project and task instructions]
      c3_2[🟢 C02 Skill construction, testing and versioning]
    s4[🔵 S04 Configuration lifecycle]
      c4_1[🟢 C01 Stale knowledge and instruction drift]
      c4_2[🟢 C02 Skill changes and cross-workstream memory]
```

🟣 Domain · 🔵 Section · 🟢 Concept. Theme determines rendering.

## Key relationships and distinctions

- Instructions specify how to behave; knowledge supplies factual references; Skills encapsulate procedures; connectors enable external access.
- Persistent project context must be scoped by audience, purpose, permissions and source authority.
- Configuration lifecycle requires versioned sources, tests and a controlled rollback when behavior degrades.

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support the independent study notes. Private module bodies are not reproduced or assumed inspected. Check current feature availability and organizational permission. Use synthetic data for labs.

**Purpose:** Configure a repeatable Claude workspace with appropriately scoped instructions, knowledge, Skills, connectors and memory; maintain its quality and diagnose degradation.

Academic: organize conceptual knowledge before application. Simply: know the features and why they exist. Reconstruct the map from memory after study.


**Module 5 alignment (learner-supplied outline, 2026-12-02):** S01 corresponds to Configuring Projects; S02 to Connectors & Uploaded Knowledge; S03 to System-Level Instructions That Stick; S04 to Maintaining Configurations. The section/lesson crosswalk and official quiz/completion checkpoints are in the [domain overview](index.md). Exact lesson bodies are not verified.

**Academic explanation:** A configured baseline is a reusable initial state combining scoped instructions, authoritative knowledge and procedural guidance. Separating durable context from task-specific inputs reduces repeated setup and makes configuration changes testable. Configuration improves consistency but cannot guarantee accuracy; source freshness, authorization and regression checks remain necessary.

**Simply:** Prepare the workspace once, supply only the new task facts each time, and keep its rules and references up to date.

## S01 — Project configuration

### C01 — Scoped instructions and project boundaries

ID: D05-L01-S01-C01 · E5.1 E5.3 · Status: authored, validation pending.

**Academic explanation:** A Project groups related work around a goal and scoped standing instructions. Scope limits unintended reuse; a single project for unrelated clients can carry irrelevant or unauthorized context.

**Simply:** Give each recurring workstream its own workspace and rules.

**Worked distinction:** A finance project begins applying HR-specific wording after a reused instruction. Separate workstreams, remove misplaced instructions and test each scope with synthetic examples.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Knowledge and Skills

ID: D05-L01-S01-C02 · E5.1 E5.2 · Status: authored, validation pending.

**Academic explanation:** Project knowledge contains evidence and background; a Skill contains reusable task procedure and optional supporting resources. Retrieval may select relevant passages rather than load all documents; verify citations and exact source versions.

**Simply:** Store facts in the knowledge base and reusable methods in Skills.

**Worked distinction:** A Skill embeds obsolete policy text in its procedure and contradicts the current source. Separate stable procedure from current authoritative policy knowledge; remove stale embedded facts and regression-test.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Scoped memory and isolation

ID: D05-L01-S01-C03 · E5.1 E3.3 E6.2 · Status: authored, validation pending.

**Academic explanation:** Persistent memory is product-managed carryover, distinct from current conversation context and uploaded knowledge. Isolation depends on actual project/version and sharing rules; do not assume memory or access is automatically confined.

**Simply:** Keep separate projects and check what can carry across conversations.

**Worked distinction:** A new project repeats a preference from an unrelated client conversation. Inspect scoped instructions, memory and source context; correct or remove the unrelated preference using supported controls and retest in fresh chats.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S02 — Knowledge sources

### C01 — Connect versus upload

ID: D05-L01-S02-C01 · E5.2 E3.1 · Status: authored, validation pending.

**Academic explanation:** An upload supplies a point-in-time reference copy; a connector retrieves from an external source subject to its permissions and behavior. Choose based on freshness, reproducibility, access and sensitivity.

**Simply:** Use a file for a controlled snapshot; use an approved connection when you need changing information.

**Worked distinction:** A recurring report uses an uploaded copy but the authoritative spreadsheet changes weekly. Use an approved live connector if appropriate or a controlled refresh procedure; record the version used on each run.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Curate, refresh and remove noise

ID: D05-L01-S02-C02 · E5.2 E5.4 · Status: authored, validation pending.

**Academic explanation:** Knowledge quality depends on authority, freshness, relevance and consistency. Duplicate and stale documents can compete during retrieval; remove obsolete material or label archival status and effective dates.

**Simply:** Clean the knowledge base so Claude does not choose the wrong version.

**Worked distinction:** A newly uploaded policy conflicts with an old draft and Claude cites both as valid. Confirm authoritative status, remove or segregate the old draft, state precedence, and re-run a controlled test.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Permissions and relevance

ID: D05-L01-S02-C03 · E5.2 E6.1 E6.2 · Status: authored, validation pending.

**Academic explanation:** Connected source access is governed by authentication, source permissions and connector design. Shared credentials can broaden scope; retrieval relevance is separate from authorization. Enforce least privilege and verify sharing settings.

**Simply:** Claude should only reach what the user and organization authorize, not everything it could technically find.

**Worked distinction:** A shared service credential exposes more records than the requesting user needs. Use narrower permission scope or user-based authorization where available; remove excessive access and re-evaluate the use case.

**Sources:** [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S03 — Instruction design

### C01 — Global, project and task instructions

ID: D05-L01-S03-C01 · E5.3 · Status: authored, validation pending.

**Academic explanation:** Global guidance applies broadly; project guidance is specific to recurring work; task prompts express current requirements. Persistent instructions should be compact, stable and non-conflicting. Exact product precedence must be verified, not assumed.

**Simply:** Put universal preferences globally, project rules in the project, and one-off details in the request.

**Worked distinction:** An instruction to always use bullet points conflicts with a particular requested CSV deliverable. Clarify scope and permitted exceptions. Make the required machine-readable output explicit and test; do not assume all persistent rules have the same priority.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Skill construction, testing and versioning

ID: D05-L01-S03-C02 · E5.1 E5.3 E4.3 · Status: authored, validation pending.

**Academic explanation:** A reusable Skill has a well-defined trigger, instructions, optional resources and acceptance tests. Validate trigger fit, correct behavior and non-trigger behavior; version changes and inspect third-party instructions/code for unsafe actions.

**Simply:** Teach Claude your workflow, test it, and record what changed before sharing.

**Worked distinction:** A new Skill version changes report scope and starts pulling unrelated sources. Suspend rollout, inspect diff and permissions, restore a known-good version where appropriate, then rerun regression cases.

**Sources:** [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S04 — Configuration lifecycle

### C01 — Stale knowledge and instruction drift

ID: D05-L01-S04-C01 · E5.4 E1.3 · Status: authored, validation pending.

**Academic explanation:** Configuration degradation is the decline of output fitness as sources, requirements or persistent instructions change. Diagnose via controlled comparisons against a known baseline, not by indiscriminately increasing effort.

**Simply:** If the same task gets worse, check what changed.

**Worked distinction:** An old template remains in the knowledge base after instructions were revised. Remove/label stale source, reconcile persistent rules, rerun baseline tests; document fix and owner.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Skill changes and cross-workstream memory

ID: D05-L01-S04-C02 · E5.4 E3.3 · Status: authored, validation pending.

**Academic explanation:** Unexpected differences may come from a revised Skill, changed connector access, newly retrieved knowledge or memory carryover. Treat them as separate configuration variables and minimize exposure while diagnosing.

**Simply:** Check procedure, access, sources and memory separately.

**Worked distinction:** A recurring workflow suddenly uses another team's output style. Inspect project scope and memory, Skill version and persistent instructions. Restore the correct scope rather than deleting every source.

**Sources:** [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## Exit check

- Reconstruct the mind map from memory and explain every concept, its purpose and limits.
- Explain the key relationships and use the linked L02/L03 sections to address gaps.
