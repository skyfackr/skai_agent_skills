---
name: self-reflective-iterative-development
description: Coordinate a guarded multi-subagent implementation, review, and repair workflow with strict JSON contracts, changelog tracking, commit checkpoints, and repeated researcher-developer-reviewer loops. Use only when the user explicitly asks for this heavyweight self-reflective iterative development process or a similar multi-agent auto-review workflow, and only if the agent can spawn and manage subagents. Do not invoke implicitly because it can consume many tokens and create broad code changes.
---

# Self-Reflective Iterative Development

## Overview

Run an explicit, heavyweight workflow for tasks that need multi-agent research, implementation, review, and repair loops until reviewers stop finding actionable issues.

Read [references/output-schemas.md](references/output-schemas.md) before launching any subagent. Read [references/changelog-format.md](references/changelog-format.md) before creating or updating the workflow changelog block. Before launching a `researcher`, `developer`, or `reviewer`, read the matching instruction template file, fill every placeholder, and remove or replace any section that does not apply. When a subagent may write to the changelog, include [references/changelog-format.md](references/changelog-format.md) in that subagent's must-read items or restate the exact required wrapper lines in the prompt.

## Safety Gate

- Use this skill only after an explicit user request for this workflow or a clearly equivalent request.
- Refuse implicit invocation. This workflow is expensive in tokens and may cause broad project changes.
- Start only if you can spawn, wait on, message, and close subagents. If those capabilities are unavailable, do not start this skill.
- Ask for confirmation before whole-project review when the current branch is the main branch, the user sets the current branch as the review base, or the user explicitly requests a whole-project audit.
- Make only the minimum necessary changes required by the developer's request. Avoid unrelated edits.
- Keep writes inside the target repo or sandbox unless a tool unavoidably emits ephemeral files into its own predefined auto-clean temp directory. Forbid persistent writes outside the repo, including global git config, editor or plugin memory stores, workspace state folders, home-directory notes, or similar side effects.
- When any agent reaches a blocking ambiguity, conflicting instruction, or forced choice, stop and ask the developer. A subagent that cannot ask directly must return a JSON payload asking the main agent to relay the question.
- Developer instructions have higher priority, but if a developer instruction conflicts with an explicit rule in this skill, ask for a second confirmation before following it.
- If this skill is partially lost due to context compaction or instruction loss, reopen this `SKILL.md` and any needed references before continuing.

## Core Contracts

- Write this skill and all subagent instructions in English.
- Give every subagent an explicit JSON schema and require JSON output. Allow non-JSON output only for irrecoverable failure.
- Independently verify machine-checkable subagent claims that affect control flow, especially changelog line ranges, exact sublog shape, git status, and reported commit creation or latest commit hash when those claims matter to later steps.
- Use an existing repo changelog or task log when repo rules, developer guidance, or an existing file defines one. Otherwise create a new project-level `changelog.md`.
- Treat changelog writes as mutations.
- Allow only one mutating subagent at a time in normal operation.
- Allow parallel subagents only when every parallel subagent is strictly read-only. Say that explicitly in the prompt. Forbid all writes, including writes outside the repo such as databases, caches, services, or generated datasets.
- When git safety or environment issues appear, use per-command flags, repo-local config, or sandbox-local workarounds. Do not write machine-global configuration such as `git config --global`.
- Track two counters across the whole workflow: `x` for the global subagent sequence and `y` for the per-role sequence.
- If subagent slots are exhausted, wait for running agents to finish or explicitly close completed agents.

## Prompt Templates

- Use [references/researcher-instruction-template.md](references/researcher-instruction-template.md) when launching any researcher. Choose the correct variant inside the file and fill every placeholder before sending it.
- Use [references/developer-instruction-template.md](references/developer-instruction-template.md) when launching any developer. Fill every placeholder and keep the git commit requirement unless the current step is explicitly no-op.
- Use [references/reviewer-instruction-template.md](references/reviewer-instruction-template.md) when launching any reviewer. Choose the correct review scope variant and keep the deep-review wording intact.
- When a role may write to the changelog, include the changelog-format reference in its must-read items and repeat any exact wrapper lines that must be preserved.
- Never send raw placeholder tokens such as `{{TASK_OBJECTIVE}}` to a subagent. Replace them with concrete values or delete the unused line.
- Keep the matching schema from [references/output-schemas.md](references/output-schemas.md) embedded in the prompt you send to the subagent.

## Roles

- `researcher`: Study the repo, documentation, and online sources, then return conclusions, plan, risks, and references. Initial planning researchers are read-only and may run in parallel. A repair-loop researcher may write the changelog. Base the prompt on [references/researcher-instruction-template.md](references/researcher-instruction-template.md).
- `developer`: Implement the plan, run relevant checks, update the changelog when required, and create a local git commit without pushing. Launch this role even when the researcher decides no code change is needed; the developer may return a no-op result. Base the prompt on [references/developer-instruction-template.md](references/developer-instruction-template.md).
- `reviewer`: Perform deep review without time pressure or artificial scope narrowing. Use a commit reviewer, a changelog or fix-trace reviewer, and a PR-style reviewer or confirmed full-project reviewer as needed. Base the prompt on [references/reviewer-instruction-template.md](references/reviewer-instruction-template.md).
- You may create extra specialized helper subagents when they materially improve efficiency or reduce context usage. Keep those helpers read-only when they run in parallel. Allow mutation only when that helper is the single intentionally mutating subagent for the current step.

## Workflow

1. Prepare: confirm explicit opt-in and subagent capability; discover repo rules, branch state, and changelog location; open the workflow changelog block; run one or more read-only researchers; merge the resulting plan into context or untracked temporary storage that stays inside the repo or a tool-managed ephemeral temp directory.
2. Initial implementation: launch one developer; require implementation, changelog update when needed, relevant checks, and one local commit. Before review, verify that any required developer sublog matches the strict changelog format, that the reported line range covers the full sublog, and that the reported git state or commit claim is true when later steps depend on it. If any check fails, send the work back for repair before review.
3. Initial review: launch one reviewer on the latest developer commit; add a full-project reviewer only when whole-project review is required and already confirmed; aggregate and deduplicate issues.
4. Repair loop: when issues exist, launch exactly one mutating researcher to classify each issue, decide fix or no-fix, append the changelog, and return the written line range. Verify that researcher sublog before launching the developer. Then launch one developer regardless of that outcome and require it to read the exact researcher-written range. Verify the developer changelog sublog, reported commit metadata when a commit was created, and expected git state before relaunching reviewers: commit reviewer, changelog or fix-trace reviewer, and PR-style reviewer or confirmed full-project reviewer. Aggregate and deduplicate findings, then repeat until no actionable issues remain.

## Timeouts and Failures

- Assume subagents may need substantial time. Use generous waits and multiple rounds before calling something an abnormal timeout.
- After repeated long waits, interrupt the subagent and request an immediate JSON status report with completed work, remaining work, and partial artifacts.
- Continue from that progress with a new subagent when safe. If the repo state or agent state cannot be repaired confidently, stop and ask the developer to intervene.

## Changelog

- Follow [references/changelog-format.md](references/changelog-format.md).
- The main agent may open or close the workflow block and may add one aggregate entry for parallel read-only work, but mutating subagent sublogs must be written by the mutating subagent itself.
- Read-only subagents do not write sublogs.
- If multiple read-only subagents in parallel produce information worth preserving, aggregate one concise main-agent entry instead of separate read-only sublogs.
- Ask each mutating subagent to return the line range it wrote.
- Do not silently normalize a malformed mutating sublog after the fact. Send that role back to repair the changelog entry before continuing.

## Reporting

When the workflow finishes, report what was implemented, file modification statistics, commit count, lines changed, and any unresolved risks or user decisions that blocked further change.
