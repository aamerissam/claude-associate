# D03 / L02 — Operate

[Domain overview](index.md) · [Coverage matrix](../Resources/Coverage-Matrix.md) · [Progress](../Progress.md)

**Status:** authored independent preparation; study and validation pending. Partner navigation defines scope; publicly accessible Anthropic references support the independent study notes. Private module bodies are not reproduced or assumed inspected. Check current feature availability and organizational permission. Use synthetic data for labs.

## Operating method

Recall the corresponding L01 section without notes. Follow the matching S/C sequence. Confirm approved feature access, perform the synthetic exercise, verify its result against acceptance criteria and clean up test objects. If no access, mark theory-only and work through the procedure on paper. None of the following exercises is claimed to have been completed or to reproduce a private course exercise.

## S01 — Effective prompts

### C01 — Role and context

ID: D03-L02-S01-C01 · E1.1 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Compare 'Act as a security analyst; assess this' with a prompt supplying a fictional alert, its timestamp, verified events, intended reader and explicit unknowns.

**Expected result and verification:** The second response should distinguish facts and uncertainty; verify all facts against input and avoid invented incident conclusions.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C02 — Task and audience

ID: D03-L02-S01-C02 · E1.1 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Use facts 'five open tickets, two overdue, no confirmed outage'; request an executive summary and a technician checklist in separate runs with explicit acceptance criteria.

**Expected result and verification:** Each version must preserve facts and adapt level of detail. Check that the executive text is not a fabricated technical diagnosis.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C03 — Output format

ID: D03-L02-S01-C03 · E1.1 E2.4 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Provide three synthetic tickets and ask for a table with Ticket, Owner, Severity and Due date; require 'unknown' for missing values. Then request JSON with the same fields.

**Expected result and verification:** Compare row count, values, unknowns and schema. Independently parse or inspect the JSON; a well-formed object is not proof the facts are correct.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Claude 101](https://academy.claude.com/courses/claude-101).

### C04 — Constraints and source evidence

ID: D03-L02-S01-C04 · E1.1 E6.2 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Ask for a draft from a synthetic policy with section numbers. Require quotations for key claims, no external facts, unknowns flagged and no sending/publishing.

**Expected result and verification:** Trace each important claim to the correct section; ensure no new factual assertions or unauthorized action. Revise any contradictory constraints.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

## S02 — Decomposition

### C01 — Staged prompting and task sequencing

ID: D03-L02-S02-C01 · E1.2 E4.1 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Turn a synthetic incident pack into a brief: extract a timeline, verify the evidence, classify known/unknown facts, draft, and review against source. Use separate turns and approve each stage.

**Expected result and verification:** No stage uses unverified claims from an earlier stage. Check time ordering and reconcile the final brief with the accepted timeline.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations).

### C02 — Intermediate validation and checkpoints

ID: D03-L02-S02-C02 · E1.2 E2.1 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Give a fictional CSV A=4, B=6, C missing. First request a validated table, then totals only over known values and a missing-data flag, then a short report.

**Expected result and verification:** Known total 10; C remains unknown, not zero. The final report must not convert missing values to confirmed zero.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

### C03 — Research and analysis strategies

ID: D03-L02-S02-C03 · E1.2 E3.1 E4.1 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Ask a bounded research question using two approved public documents; separately calculate rates from synthetic counts. Require a source table for research and a reproducible calculation for analysis.

**Expected result and verification:** Check sources directly and independently recompute rates. Do not treat a citation as proof without examining it.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Research](https://support.claude.com/en/articles/11088861-use-research-on-claude) · [Discernment toolkit](https://academy.claude.com/tutorials/discernment-toolkit).

### C04 — Drafting and brainstorming strategies

ID: D03-L02-S02-C04 · E1.2 E1.1 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Generate six ideas for improving a fictional onboarding process, then rank them against effort, privacy risk and benefit. Draft a short message using only the selected idea and confirmed facts.

**Expected result and verification:** Ensure distinct options; justify ranking against stated criteria; distinguish speculative ideas from approved commitments.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [AI Fluency framework](https://academy.claude.com/courses/ai-fluency-framework-foundations) · [Claude 101](https://academy.claude.com/courses/claude-101).

## S03 — Diagnostic iteration

### C01 — Missing or ambiguous requirements

ID: D03-L02-S03-C01 · E1.3 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Start with 'Summarize the situation' and synthetic notes with no audience or time window. Record what is ambiguous, then add just audience, deadline and required source references.

**Expected result and verification:** Compare results to the new explicit acceptance criteria. Separate missing evidence from missed instructions.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) · [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations).

### C02 — Revise versus restart

ID: D03-L02-S03-C02 · E1.3 E3.3 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Intentionally create conflicting instructions in a synthetic chat. Compare a focused correction with a fresh conversation containing a validated handoff and final requirements.

**Expected result and verification:** Check which version preserves the correct decisions and obeys current constraints. Do not remove necessary evidence in the restart.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

### C03 — Persistent versus task-level instructions

ID: D03-L02-S03-C03 · E5.3 E1.3 · Practice pending.

**Prerequisites:** corresponding L01 concept; approved access or theory-only simulation; fresh test context.

**Exercise:** Separate a recurring output standard ('use a facts/risks/actions structure') from a one-time request ('report the November test'). Apply both to two different synthetic tasks.

**Expected result and verification:** The format remains consistent without carrying over the November date or facts to the second task.

**Evidence:** record settings, observed result, deviations, corrective action and actual practice status. Reference: [Projects](https://support.claude.com/en/articles/9517075-what-are-projects) · [Skills](https://support.claude.com/en/articles/12512176-what-are-skills) · [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).

## Exit check

Verify each exercise against the stated criteria and record actual observations or theory-only status. For a failure, isolate the cause, patch the relevant concept and retest. Do not confuse a described procedure with hands-on evidence.
