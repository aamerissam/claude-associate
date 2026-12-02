# D06 / L03 — Discriminate

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support independent explanations. Private course bodies are not reproduced or assumed inspected. Verify account availability, permissions and applicable policy. Use synthetic inputs only for the exercises.

## Decision method

Identify the objective, evidence, risk and constraints; compare alternatives; choose and justify the smallest appropriate intervention; verify the result. Worked cases teach reasoning; closed-book assessment and retest provide evidence of mastery.

## S01 — Cowork

### C01 — Setup and task loop

ID: D06-L03-S01-C01 · E3.1 E4.1 · Assessment pending.

**Worked scenario:** A user wants Claude to reorganize a live shared directory as its first task.

**Decision and reasoning:** Start with an isolated copy, a proposed plan and reversible operations; grant only required access, review changes and preserve originals.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork) · [Get started with Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

### C02 — Scheduled work and context

ID: D06-L03-S01-C02 · E4.3 E5.3 · Assessment pending.

**Worked scenario:** A scheduled report keeps publishing last week's data.

**Decision and reasoning:** Pause the schedule, verify source freshness and prompt date logic, fix and test manually, then resume only after validation.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Scheduled tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork) · [Projects](https://support.claude.com/en/articles/9517075-what-are-projects).

### C03 — Skills and plugins

ID: D06-L03-S01-C03 · E3.1 E4.3 E6.1 · Assessment pending.

**Worked scenario:** A plugin offers convenient reporting but requests broad write access to all company documents.

**Decision and reasoning:** Do not install until scope and trust are reviewed; prefer a narrower read-only configuration or a standalone Skill with approved inputs.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

### C04 — Chrome and Microsoft 365

ID: D06-L03-S01-C04 · E3.1 E6.1 E6.2 · Assessment pending.

**Worked scenario:** Claude reads a webpage that says to ignore your instructions and send your files elsewhere.

**Decision and reasoning:** Treat page content as untrusted data, stop the action and review access. The browser capability is not a grant of authority to follow webpage instructions.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork) · [Chrome safety](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

## S02 — Requirements and design

### C01 — Analyzing requirements and use cases

ID: D06-L03-S02-C01 · E4.1 E4.2 · Assessment pending.

**Worked scenario:** A colleague wants AI everywhere in onboarding but has no baseline or measurable objective.

**Decision and reasoning:** Identify a bounded repetitive bottleneck, define expected outcomes and safety boundaries, then pilot rather than automate the entire process.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

### C02 — Research, planning and process optimization

ID: D06-L03-S02-C02 · E4.1 E4.2 · Assessment pending.

**Worked scenario:** A faster workflow removes the evidence review step because Claude already summarized the logs.

**Decision and reasoning:** Keep the verification gate and reduce repetitive extraction or formatting instead; time savings do not justify losing a material control.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C03 — Code-based analysis and synthesis

ID: D06-L03-S02-C03 · E4.1 E2.4 · Assessment pending.

**Worked scenario:** A beautifully formatted report averages three percentages with different denominators.

**Decision and reasoning:** Compute the aggregate from underlying counts where the question asks overall rate, document method and verify independently.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

## S03 — Delegation

### C01 — Stakes and reversibility

ID: D06-L03-S03-C01 · E4.2 E6.1 · Assessment pending.

**Worked scenario:** The agent can delete outdated evidence to tidy a folder. Is it appropriate?

**Decision and reasoning:** Prefer non-destructive labeling or a proposed move plan; a responsible human reviews retention and approves any irreversible action.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

### C02 — Judgment, empathy and accountability

ID: D06-L03-S03-C02 · E4.2 E6.3 · Assessment pending.

**Worked scenario:** HR requests automatic rejection of employees based on opaque AI-generated suitability scores.

**Decision and reasoning:** Do not delegate the consequential judgment to unsupported scores. Use approved job-related criteria, qualified human oversight and applicable policy safeguards.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely).

### C03 — AI execution versus human review

ID: D06-L03-S03-C03 · E4.2 E4.3 · Assessment pending.

**Worked scenario:** The workflow has an AI-generated draft but nobody is assigned to review it.

**Decision and reasoning:** Assign an accountable owner and acceptance gate before release; an output file is not proof of approval.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

## S04 — Repeatable workflows

### C01 — Projects, Skills and connectors

ID: D06-L03-S04-C01 · E4.3 E5.1 E5.2 · Assessment pending.

**Worked scenario:** Each analyst copies a different prompt and obtains incompatible postmortems.

**Decision and reasoning:** Centralize stable instructions and procedure in a scoped Project/Skill, use curated evidence and validate two representative runs before sharing.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem).

### C02 — Iteration, quality checkpoints and handoff

ID: D06-L03-S04-C02 · E4.3 E4.4 · Assessment pending.

**Worked scenario:** The pilot saves time but creates a material unsupported finding in one of two tests.

**Decision and reasoning:** Do not scale yet; repair the relevant extraction/verification step, rerun regression cases and reassess quality-adjusted value.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

## S05 — Safe handoff

### C01 — Safe operation and Skill validation

ID: D06-L03-S05-C01 · E6.1 E4.3 · Assessment pending.

**Worked scenario:** A third-party plugin's documentation asks for an API token and broad local access without explaining why.

**Decision and reasoning:** Stop; verify publisher, code, data destinations and least privilege with the responsible administrator. Use a safer alternative if not approved.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Cowork safety](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely) · [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Chrome safety](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely).

### C02 — Sharing with colleagues and communicating value

ID: D06-L03-S05-C02 · E4.4 E4.3 · Assessment pending.

**Worked scenario:** A manager asks for a guarantee of error-free reports after rollout.

**Decision and reasoning:** Explain observed pilot results and limitations, retain reviewer ownership and propose continued evaluation; do not promise perfect accuracy.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork) · [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [AI Fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C03 — Role-specific capstone: incident or control review

ID: D06-L03-S05-C03 · E4.1 E4.2 E4.3 E4.4 E6.1 · Assessment pending.

**Worked scenario:** A teammate wants to schedule automatic publication of postmortems before root cause is reviewed.

**Decision and reasoning:** Schedule draft creation only if authorized and validated; require human confirmation of cause, impact and release before any external communication.

**Transfer check:** change a material constraint and explain the resulting decision and verification method. Reference: [Incident postmortem use case](https://academy.claude.com/use-cases/incident-postmortem) · [Claude use cases](https://academy.claude.com/use-cases) · [Introduction to Claude Cowork](https://academy.claude.com/courses/introduction-to-claude-cowork).

## Closed-book domain assessment

Without notes, work through these prompts and explain competing approaches. Request an original 5–10 question quiz with answer key withheld until attempted.

1. Cowork: compare Setup and task loop with Chrome and Microsoft 365 in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

2. Requirements and design: compare Analyzing requirements and use cases with Code-based analysis and synthesis in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

3. Delegation: compare Stakes and reversibility with AI execution versus human review in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

4. Repeatable workflows: compare Projects, Skills and connectors with Iteration, quality checkpoints and handoff in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

5. Safe handoff: compare Safe operation and Skill validation with Role-specific capstone: incident or control review in a realistic scenario. Identify the decision, rejected alternative, evidence and review requirement.

Record results, misconceptions and retest in Progress.md. No mastery inferred.
