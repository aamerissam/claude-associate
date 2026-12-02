# D02 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D02 Claude Platform and Capabilities))
    s1[🔵 S01 Entry points]
      c1_1[🟢 C01 Claude chat and first conversations]
      c1_2[🟢 C02 Web, desktop, mobile and work modes]
      c1_3[🟢 C03 Choose the work surface]
    s2[🔵 S02 Capability layer]
      c2_1[🟢 C01 Projects and reusable workspaces]
      c2_2[🟢 C02 Artifacts and deliverables]
      c2_3[🟢 C03 Skills and connectors]
      c2_4[🟢 C04 Enterprise Search and Research]
      c2_5[🟢 C05 File and image inputs and code-executed analysis]
    s3[🔵 S03 Models and effort]
      c3_1[🟢 C01 Fable, Opus, Sonnet and Haiku]
      c3_2[🟢 C02 Availability, speed and resource consumption]
      c3_3[🟢 C03 Model versus effort]
      c3_4[🟢 C04 Cost per completed task]
    s4[🔵 S04 Context management]
      c4_1[🟢 C01 Context limits and relevant evidence]
      c4_2[🟢 C02 Summarize, restart and persistent context]
      c4_3[🟢 C03 Memory controls and incognito]
```

🟣 Domain · 🔵 Section · 🟢 Concept. Theme determines actual rendering.

## Key relationships and distinctions

- Select the work surface and required capabilities before optimizing model or effort.
- A Project organizes reusable context; a Skill encodes procedure; a connector reaches an authorized source; an Artifact is a deliverable.
- Research investigates iteratively, Enterprise Search finds organizational information, and code execution supports reproducible calculation.
- Model capability, effort, context and feature availability are separate dimensions. Verify plan and admin settings.

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** independently authored preparation; not completed or validated. The partner navigation supplied by the learner defines scope; public references support independent explanations. Check product version, plan and administrator controls before practicing. Use synthetic or explicitly approved data only.

**Purpose:** Choose an appropriate work surface, capability, model, effort and context strategy for a professional task.

Academic: build conceptual schemas before procedures. Simply: know what exists and why. Preview the map, then study one concept at a time and reconstruct it from memory at domain completion.

## S01 — Entry points

### C01 — Claude chat and first conversations

ID: D02-L01-S01-C01 · E3.1 · Status: authored, validation pending.

**Academic explanation:** A conversational assistant uses iterative user/model turns for clarifying, drafting and reviewing work. The interaction is suitable when human feedback is useful after each step.

**Simply:** Chat is for working together turn by turn.

**Worked distinction:** You need to refine a short message interactively. Should you delegate a full Cowork task? Ordinary chat is proportionate. Multi-step delegation is useful when the work needs coordinated execution rather than quick feedback.

**Sources:** [Claude 101](https://academy.claude.com/courses/claude-101).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C02 — Web, desktop, mobile and work modes

ID: D02-L01-S01-C02 · E3.1 · Status: authored, validation pending.

**Academic explanation:** Work surfaces expose different combinations of tools and execution capabilities. Chat emphasizes interaction, Cowork multi-step deliverables, and Claude Code software-development workflows. Availability can differ by account and current rollout.

**Simply:** Choose the place that can actually do your work, not just the model you prefer.

**Worked distinction:** A user needs to modify a repository with tests, while another needs a five-line email. Same surface? Use the software-oriented environment for repository work where authorized; chat for the short email. Tool access and task shape matter.

**Sources:** [Claude 101](https://academy.claude.com/courses/claude-101) · [Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C03 — Choose the work surface

ID: D02-L01-S01-C03 · E3.1 E6.1 · Status: authored, validation pending.

**Academic explanation:** Surface selection is constrained by deliverable, access, collaboration, security boundaries, and whether actions are interactive or delegated. Other Claude surfaces include role-specific tools such as Tag, Design, Microsoft 365 and Chrome; verify current availability.

**Simply:** Pick the workspace that fits the job and has the required permissions.

**Worked distinction:** A browser agent can access a sensitive live form, but the task only needs draft wording. Which surface? Use chat and synthetic/redacted data. Avoid unnecessary access or side effects; capability does not equal permission.

**Sources:** [Claude 101](https://academy.claude.com/courses/claude-101).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

## S02 — Capability layer

### C01 — Projects and reusable workspaces

ID: D02-L01-S02-C01 · E3.1 E5.1 · Status: authored, validation pending.

**Academic explanation:** Projects organize related work with persistent instructions and reference materials, reducing repeated setup. They do not automatically validate sources, and project behavior varies across versions and plans.

**Simply:** A Project keeps the background for recurring work together.

**Worked distinction:** A team repeatedly copies the same reference documents into new chats. Which capability reduces repetition? A Project with curated knowledge and instructions, not a larger model alone. Check its sharing and source scope.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C02 — Artifacts and deliverables

ID: D02-L01-S02-C02 · E2.4 E3.1 · Status: authored, validation pending.

**Academic explanation:** Artifacts are independently usable outputs such as documents, visualizations or interactive tools that can be edited and shared. They differ from the reusable input context of a Project.

**Simply:** An Artifact is something you can work on or present, rather than the background used to create it.

**Worked distinction:** You want a team to reuse a standard procedure rather than just edit a generated report. Artifact or Skill? A Skill encodes reusable steps; an Artifact is the generated result. A Project may store the procedure's reference materials.

**Sources:** [Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C03 — Skills and connectors

ID: D02-L01-S02-C03 · E3.1 E5.2 · Status: authored, validation pending.

**Academic explanation:** A Skill packages task-specific procedural guidance and optional resources; connectors provide access to external systems and tools. They complement one another but neither guarantees permissions or output correctness.

**Simply:** A Skill teaches how to do a task; a connector gives access to information or actions.

**Worked distinction:** Claude follows the reporting format but cannot read the live source. Add another Skill? No. Resolve approved connector access or supply an authorized snapshot. A procedure cannot grant access.

**Sources:** [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Claude 101](https://academy.claude.com/courses/claude-101).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C04 — Enterprise Search and Research

ID: D02-L01-S02-C04 · E3.1 E5.2 · Status: authored, validation pending.

**Academic explanation:** Enterprise Search is oriented toward retrieving organizational knowledge from authenticated connected sources; Research performs iterative investigation, potentially spanning public and connected sources. Both require evidence checking and appropriate access.

**Simply:** Search finds internal answers; Research investigates a broader question across sources.

**Worked distinction:** You need the currently approved internal expense policy, not a broad market report. What is the first choice? Use the authorized internal search or known policy repository. Research is appropriate for multi-source investigation, not a substitute for internal permissions.

**Sources:** [Enterprise Search](https://support.claude.com/en/articles/12489464-use-enterprise-search) · [Research](https://support.claude.com/en/articles/11088861-use-research-on-claude).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C05 — File and image inputs and code-executed analysis

ID: D02-L01-S02-C05 · E2.4 E3.1 · Status: authored, validation pending.

**Academic explanation:** Documents and images supply inference-time evidence; parsing and visual extraction may lose details. Code execution can compute deterministic totals from data when enabled, but input quality, generated code and outputs still require verification.

**Simply:** Give Claude the actual file, use calculations for numbers and double-check what it read.

**Worked distinction:** A report includes 2,000 rows and financial totals. Is a fluent prose estimate adequate? No. Use a permitted computation workflow, verify row count, data types, exclusions and independent totals before reliance.

**Sources:** [Claude 101](https://academy.claude.com/courses/claude-101) · [Artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

## S03 — Models and effort

### C01 — Fable, Opus, Sonnet and Haiku

ID: D02-L01-S03-C01 · E3.2 · Status: authored, validation pending.

**Academic explanation:** The model family represents different capability, resource use and speed trade-offs. The supplied Academy tutorial positions Fable for demanding extended work, Opus as its knowledge-work starting point, Sonnet for efficient bounded work and Haiku for fast high-volume workloads.

**Simply:** Use the smallest model that reliably meets the task, but do not sacrifice quality just to save usage.

**Worked distinction:** A complex ambiguous deliverable keeps failing on Sonnet despite good context and higher effort. What next? Try a more capable available model at default effort and compare quality per completed task. Do not assume Fable or Opus access.

**Sources:** [Choosing a Claude model](https://academy.claude.com/tutorials/choosing-the-right-claude-model).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C02 — Availability, speed and resource consumption

ID: D02-L01-S03-C02 · E3.1 E3.2 · Status: authored, validation pending.

**Academic explanation:** Plan entitlements, organizational controls and rollout determine the model menu and feature access. Rate limits are resource constraints, not indicators of accuracy.

**Simply:** An option mentioned in a course might not appear in your work account.

**Worked distinction:** A colleague cannot select a model shown in a course. Is this a prompt defect? No. Verify plan, rollout and administrator policy; choose an available compliant option or request access.

**Sources:** [Choosing a Claude model](https://academy.claude.com/tutorials/choosing-the-right-claude-model).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C03 — Model versus effort

ID: D02-L01-S03-C03 · E3.2 E1.3 · Status: authored, validation pending.

**Academic explanation:** Model choice changes the available capability; effort changes how thoroughly the selected model attempts the task. A higher effort setting can spend more resources without resolving missing sources, conflicting instructions or permissions.

**Simply:** First fix the input; then adjust how hard Claude works, and only then consider a different model.

**Worked distinction:** A short summary is correct but excessively long and slow. Should you immediately switch to a weaker model? Clarify desired output and try lower effort first where available; then compare a lighter model if quality remains acceptable.

**Sources:** [Choosing a Claude model](https://academy.claude.com/tutorials/choosing-the-right-claude-model).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C04 — Cost per completed task

ID: D02-L01-S03-C04 · E3.2 · Status: authored, validation pending.

**Academic explanation:** Per-token or usage cost is not the same as end-to-end cost: retries, additional context, human corrections and latency contribute. Measure quality-adjusted task completion rather than one-turn expense.

**Simply:** A cheaper answer can become expensive if you need six retries.

**Worked distinction:** A more capable model costs twice per turn but completes the task in fewer turns. Which should you choose? Measure total cost, quality, delay and human rework. Do not infer the winner from token price alone.

**Sources:** [Choosing a Claude model](https://academy.claude.com/tutorials/choosing-the-right-claude-model).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

## S04 — Context management

### C01 — Context limits and relevant evidence

ID: D02-L01-S04-C01 · E3.3 · Status: authored, validation pending.

**Academic explanation:** The available context contains instructions, selected prior messages, retrieved passages and other task inputs; application behavior can truncate, summarize or retrieve information. Relevance and placement matter as well as volume.

**Simply:** Give Claude the information it needs now, without burying it in noise.

**Worked distinction:** A long chat repeats irrelevant material and misses a requirement. First intervention? Prepare a short verified state and relevant excerpts; start a focused continuation or fresh chat. More input is not always better.

**Sources:** [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C02 — Summarize, restart and persistent context

ID: D02-L01-S04-C02 · E3.3 E5.1 · Status: authored, validation pending.

**Academic explanation:** A verified handoff summary captures task state, decisions, unresolved issues and source pointers. A restart can reduce irrelevant history; Projects provide reusable context, not an automatic record of every earlier decision.

**Simply:** Carry forward what matters rather than asking Claude to remember everything.

**Worked distinction:** A project chat has become contradictory after many revisions. Keep adding instructions? Make a verified handoff, isolate the current task and restart with current sources. Preserve approved persistent instructions.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

### C03 — Memory controls and incognito

ID: D02-L01-S04-C03 · E3.3 E6.2 · Status: authored, validation pending.

**Academic explanation:** Product memory can carry selected information across eligible conversations; its scope and controls differ from active context. Incognito limits ordinary history/memory behavior, but is not a blanket exemption from data-handling policy or retention obligations.

**Simply:** Memory is what the product carries between chats; incognito is not permission to disclose secrets.

**Worked distinction:** An employee wants to upload restricted personal data in incognito. Is that sufficient protection? No. Follow approved data classification and disclosure rules; use redaction or an approved environment. Memory and retention controls are distinct.

**Sources:** [Memory and chat search](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context).

**Recall:** explain the mechanism and its limitation without reading, then try the corresponding L02 exercise.

## Exit check

- Reconstruct the domain mind map without looking.
- Explain each concept in your own words and distinguish its nearest alternative.
- Record unresolved gaps; use corresponding L02 tasks and L03 questions before marking mastery.
