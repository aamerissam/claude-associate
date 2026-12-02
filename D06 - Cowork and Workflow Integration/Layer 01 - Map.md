# D06 / L01 — Map

## Domain mind map

```mermaid
mindmap
  root((🟣 D06 Cowork and Workflow Integration))
    s1[🔵 S01 Cowork]
      c1_1[🟢 C01 Setup and task loop]
      c1_2[🟢 C02 Scheduled work and context]
      c1_3[🟢 C03 Skills and plugins]
      c1_4[🟢 C04 Chrome and Microsoft 365]
    s2[🔵 S02 Requirements and design]
      c2_1[🟢 C01 Analyzing requirements and use cases]
      c2_2[🟢 C02 Research, planning and process optimization]
      c2_3[🟢 C03 Code-based analysis and synthesis]
    s3[🔵 S03 Delegation]
      c3_1[🟢 C01 Stakes and reversibility]
      c3_2[🟢 C02 Judgment, empathy and accountability]
      c3_3[🟢 C03 AI execution versus human review]
    s4[🔵 S04 Repeatable workflows]
      c4_1[🟢 C01 Projects, Skills and connectors]
      c4_2[🟢 C02 Iteration, quality checkpoints and handoff]
    s5[🔵 S05 Safe handoff]
      c5_1[🟢 C01 Safe operation and Skill validation]
      c5_2[🟢 C02 Sharing with colleagues and communicating value]
      c5_3[🟢 C03 Role-specific capstone: incident or control review]
```

🟣 Domain · 🔵 Section · 🟢 Concept. Theme determines rendering.

## Key relationships and distinctions

- Choose task boundaries and the required human decisions before choosing Cowork or tools.
- A workflow combines requirements, sources, execution, checkpoints and an approved deliverable; standing context and Skills reduce repeated setup.
- Automation of execution is different from delegation of accountability. Permissions, safety checks and ownership remain necessary at every step.
- A pilot and acceptance criteria provide evidence of value; a scheduled task repeats a validated process rather than repairing an unvalidated one.

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support independent explanations. Private course bodies are not reproduced or assumed inspected. Verify account availability, permissions and applicable policy. Use synthetic inputs only for the exercises.

**Purpose:** Design a safe, repeatable Claude-assisted professional workflow from requirements through verified deliverables and human approval, including Cowork and relevant connected capabilities.

Academic: organize concepts around mechanisms, relationships and limits. Simply: know what exists and why it matters. Reconstruct the map from memory after study.

## S01 — Cowork

### C01 — Setup and task loop

ID: D06-L01-S01-C01 · E3.1 E4.1 · Status: authored, validation pending.

**Academic explanation:** Cowork is a task-oriented way of collaborating with Claude on multi-step work. It plans and executes steps using granted capabilities and accepts steering during the work. Set the working boundary, folder/source access and permission mode before starting; feature availability varies.

**Simply:** Instead of replying turn by turn, Claude can work through a whole assignment while you steer and review it.

**Worked distinction:** A user wants Claude to reorganize a live shared directory as its first task. Start with an isolated copy, a proposed plan and reversible operations; grant only required access, review changes and preserve originals.

**Sources:** [Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork) · [Get started with Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Scheduled work and context

ID: D06-L01-S01-C02 · E4.3 E5.3 · Status: authored, validation pending.

**Academic explanation:** Scheduled tasks rerun saved instructions on a cadence using eligible capabilities. Reliability depends on current authorized sources, stable instructions, review and clear failure handling. Standing context includes global preferences and scoped Projects; distinguish one-time facts from recurring standards.

**Simply:** Set up a routine once, but check that it can safely repeat and still uses the right information.

**Worked distinction:** A scheduled report keeps publishing last week's data. Pause the schedule, verify source freshness and prompt date logic, fix and test manually, then resume only after validation.

**Sources:** [Scheduled tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork) · [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Skills and plugins

ID: D06-L01-S01-C03 · E3.1 E4.3 E6.1 · Status: authored, validation pending.

**Academic explanation:** Skills package specialized instructions and resources; plugins bundle related capabilities such as Skills, connectors and sometimes sub-agents. The bundle may expand action scope. Treat configuration and trust as part of workflow design.

**Simply:** A Skill teaches the procedure; a plugin combines the pieces for a role or process.

**Worked distinction:** A plugin offers convenient reporting but requests broad write access to all company documents. Do not install until scope and trust are reviewed; prefer a narrower read-only configuration or a standalone Skill with approved inputs.

**Sources:** [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C04 — Chrome and Microsoft 365

ID: D06-L01-S01-C04 · E3.1 E6.1 E6.2 · Status: authored, validation pending.

**Academic explanation:** Claude in Chrome can work with browser-based content and interactions; Office-oriented integrations support work inside supported Microsoft 365 applications such as Word, Excel, PowerPoint and Outlook. Both are surfaces with specific access and potential side effects; current permissions and features must be checked.

**Simply:** Use the integration closest to your task, but keep control of what it can see and change.

**Worked distinction:** Claude reads a webpage that says to ignore your instructions and send your files elsewhere. Treat page content as untrusted data, stop the action and review access. The browser capability is not a grant of authority to follow webpage instructions.

**Sources:** [Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork) · [Chrome safety](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S02 — Requirements and design

### C01 — Analyzing requirements and use cases

ID: D06-L01-S02-C01 · E4.1 E4.2 · Status: authored, validation pending.

**Academic explanation:** Requirements engineering translates a business need into deliverables, inputs, constraints, acceptance criteria and accountable owners. A good use case has obtainable evidence, measurable value and manageable risk.

**Simply:** Define the problem before adding AI to the process.

**Worked distinction:** A colleague wants AI everywhere in onboarding but has no baseline or measurable objective. Identify a bounded repetitive bottleneck, define expected outcomes and safety boundaries, then pilot rather than automate the entire process.

**Sources:** [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Research, planning and process optimization

ID: D06-L01-S02-C02 · E4.1 E4.2 · Status: authored, validation pending.

**Academic explanation:** A plan identifies dependencies, evidence, resources and decision gates. Process optimization reduces unnecessary rework and handoffs while preserving controls. Research gathers relevant sources before recommending changes.

**Simply:** Understand the current process, find wasted effort and redesign only where it helps.

**Worked distinction:** A faster workflow removes the evidence review step because Claude already summarized the logs. Keep the verification gate and reduce repetitive extraction or formatting instead; time savings do not justify losing a material control.

**Sources:** [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Code-based analysis and synthesis

ID: D06-L01-S02-C03 · E4.1 E2.4 · Status: authored, validation pending.

**Academic explanation:** An end-to-end deliverable can combine source retrieval, structured extraction, deterministic computation and explanatory synthesis. Keep intermediate evidence and validate data transformations before drawing conclusions.

**Simply:** Use the right method for each step, then assemble the checked results.

**Worked distinction:** A beautifully formatted report averages three percentages with different denominators. Compute the aggregate from underlying counts where the question asks overall rate, document method and verify independently.

**Sources:** [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S03 — Delegation

### C01 — Stakes and reversibility

ID: D06-L01-S03-C01 · E4.2 E6.1 · Status: authored, validation pending.

**Academic explanation:** Delegation depends on consequences, ability to reverse mistakes, evidence quality, autonomy and available oversight. Low-impact reversible transformations are more suitable for independent execution than irreversible actions.

**Simply:** Hand over safe routine work; keep consequential decisions and actions under human control.

**Worked distinction:** The agent can delete outdated evidence to tidy a folder. Is it appropriate? Prefer non-destructive labeling or a proposed move plan; a responsible human reviews retention and approves any irreversible action.

**Sources:** [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Judgment, empathy and accountability

ID: D06-L01-S03-C02 · E4.2 E6.3 · Status: authored, validation pending.

**Academic explanation:** Human-centered tasks may require contextual judgment, empathy, lawful authority or accountability that cannot be delegated merely because AI can draft plausible language. Distinguish support from ownership.

**Simply:** Claude can help prepare a decision, but it cannot take responsibility for a person affected by it.

**Worked distinction:** HR requests automatic rejection of employees based on opaque AI-generated suitability scores. Do not delegate the consequential judgment to unsupported scores. Use approved job-related criteria, qualified human oversight and applicable policy safeguards.

**Sources:** [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — AI execution versus human review

ID: D06-L01-S03-C03 · E4.2 E4.3 · Status: authored, validation pending.

**Academic explanation:** Define delegation at the activity level. An AI-executed step may still require output verification; an AI-assisted step explicitly depends on human judgment; a human-retained step stays with an accountable decision maker.

**Simply:** Assign responsibility step by step, not one label for the entire workflow.

**Worked distinction:** The workflow has an AI-generated draft but nobody is assigned to review it. Assign an accountable owner and acceptance gate before release; an output file is not proof of approval.

**Sources:** [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S04 — Repeatable workflows

### C01 — Projects, Skills and connectors

ID: D06-L01-S04-C01 · E4.3 E5.1 E5.2 · Status: authored, validation pending.

**Academic explanation:** Repeatability requires curated standing context, stable procedural guidance, authorized access and predictable input/output contracts. Store source evidence separately from workflow instructions and retain source versions per run.

**Simply:** Build a reusable workspace rather than rewriting the same prompt every week.

**Worked distinction:** Each analyst copies a different prompt and obtains incompatible postmortems. Centralize stable instructions and procedure in a scoped Project/Skill, use curated evidence and validate two representative runs before sharing.

**Sources:** [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Iteration, quality checkpoints and handoff

ID: D06-L01-S04-C02 · E4.3 E4.4 · Status: authored, validation pending.

**Academic explanation:** A repeatable solution needs acceptance tests, checkpoints, versioned instructions and a handoff contract. Pilot, measure quality and rework, refine only identified defects, and ensure a colleague can verify the deliverable.

**Simply:** Test the workflow before rolling it out, then make the next run easy to review.

**Worked distinction:** The pilot saves time but creates a material unsupported finding in one of two tests. Do not scale yet; repair the relevant extraction/verification step, rerun regression cases and reassess quality-adjusted value.

**Sources:** [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## S05 — Safe handoff

### C01 — Safe operation and Skill validation

ID: D06-L01-S05-C01 · E6.1 E4.3 · Status: authored, validation pending.

**Academic explanation:** Agentic workflows increase exposure to prompt injection, overbroad access, unintended actions and repeated failure. Validate Skills/plugins through representative evals, malformed and irrelevant inputs, permission checks and regression tests; inspect unfamiliar scripts before execution.

**Simply:** Test both what the workflow should do and what it must never do.

**Worked distinction:** A third-party plugin's documentation asks for an API token and broad local access without explaining why. Stop; verify publisher, code, data destinations and least privilege with the responsible administrator. Use a safer alternative if not approved.

**Sources:** [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Chrome safety](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C02 — Sharing with colleagues and communicating value

ID: D06-L01-S05-C02 · E4.4 E4.3 · Status: authored, validation pending.

**Academic explanation:** Adoption depends on clear communication of task fit, expected benefit, limitations, permissions, verification and accountable ownership. A shared workflow needs instructions, tested examples, version and a maintenance contact; avoid exaggerated productivity or accuracy claims.

**Simply:** Show colleagues what it does, how to use it, what can go wrong and who checks it.

**Worked distinction:** A manager asks for a guarantee of error-free reports after rollout. Explain observed pilot results and limitations, retain reviewer ownership and propose continued evaluation; do not promise perfect accuracy.

**Sources:** [Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork) · [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

### C03 — Role-specific capstone: incident or control review

ID: D06-L01-S05-C03 · E4.1 E4.2 E4.3 E4.4 E6.1 · Status: authored, validation pending.

**Academic explanation:** The course endpoint is a redesign of one workflow from your function. A useful capstone integrates requirements, delegated activities, source-grounded execution, verifiable output, risk controls, repeatability and a colleague handoff.

**Simply:** Prove the approach on one useful, safe work task from start to finish.

**Worked distinction:** A teammate wants to schedule automatic publication of postmortems before root cause is reviewed. Schedule draft creation only if authorized and validated; require human confirmation of cause, impact and release before any external communication.

**Sources:** [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [Claude use cases](https://academy.claude.com/use-cases) · [Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork).

**Recall:** explain the concept and its nearest alternative without looking; then practice in L02.

## Exit check

- Reconstruct the mind map without looking; explain each concept, relationship, limitation and nearest alternative.
- Practice corresponding L02 exercises and L03 reasoning. Record gaps and retest before claiming mastery.
