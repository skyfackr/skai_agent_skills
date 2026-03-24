---
name: self-reflective-iterative-development
description: Coordinate a guarded multi-subagent implementation, review, and repair workflow with strict JSON contracts, changelog tracking, commit checkpoints, and repeated researcher-developer-reviewer loops. Use only when the user explicitly asks for this heavyweight self-reflective iterative development process or a similar multi-agent auto-review workflow, only if the agent can spawn and manage subagents, and only inside a git work tree. Do not invoke implicitly because it can consume many tokens and create broad code changes.
---

# Self-Reflective Iterative Development

## Overview

Run an explicit, heavyweight workflow for tasks that need multi-agent research, implementation, review, and repair loops until reviewers stop finding actionable issues.

Read [references/output-schemas.md](references/output-schemas.md) before launching any subagent. Read [references/changelog-format.md](references/changelog-format.md) before creating or updating the workflow changelog block. Before launching a `researcher`, `developer`, or `reviewer`, read the matching instruction template file, fill every placeholder, and remove or replace any section that does not apply. When a subagent may write to the changelog, include [references/changelog-format.md](references/changelog-format.md) in that subagent's must-read items or restate the exact required wrapper lines in the prompt.

## Safety Gate

- Use this skill only after an explicit user request for this workflow or a clearly equivalent request.
- Refuse implicit invocation. This workflow is expensive in tokens and may cause broad project changes.
- Start only if you can spawn, wait on, message, and close subagents. If those capabilities are unavailable, do not start this skill.
- Before opening the workflow block or launching any subagent, verify that the current working directory is inside a git work tree.
- If the current directory is not inside a git work tree, stop immediately. Tell the user this skill cannot run without git, tell them to create a repository here or switch to an existing git repository, and wait for user instruction. Do not open the workflow block, do not launch subagents, and do not partially execute the workflow.
- If the user requests `no-commit`, stop immediately before opening the workflow changelog block or launching any subagent. Explain that this workflow requires a fresh local commit checkpoint for every completed implementation round.
- Ask for confirmation before whole-project review when the current branch is the main branch, the user sets the current branch as the review base, or the user explicitly requests a whole-project audit.
- Make only the minimum necessary changes required by the developer's request. Avoid unrelated edits.
- Keep writes inside the target repo or sandbox unless a tool unavoidably emits ephemeral files into its own predefined auto-clean temp directory. Forbid persistent writes outside the repo, including global git config, editor or plugin memory stores, workspace state folders, home-directory notes, or similar side effects.
- When any agent reaches a blocking ambiguity, conflicting instruction, or forced choice, stop and ask the developer. A subagent that cannot ask directly must return a JSON payload asking the main agent to relay the question.
- Developer instructions have higher priority, but if a developer instruction conflicts with an explicit rule in this skill, ask for a second confirmation before following it unless that rule explicitly says developer instructions may override it directly.
- If this skill is partially lost due to context compaction or instruction loss, reopen this `SKILL.md` and any needed references before continuing.

## Core Contracts

- Write this skill and all subagent instructions in English.
- Give every subagent an explicit JSON schema and require JSON output. Allow non-JSON output only for irrecoverable failure.
- Independently verify machine-checkable subagent claims that affect control flow, especially changelog line ranges, exact sublog shape, git status, reported commit creation, and the latest commit hash when those claims matter to later steps.
- Use an existing repo changelog or task log when repo rules, developer guidance, or an existing file defines one. Otherwise create a new project-level `changelog.md`.
- Treat changelog writes as mutations.
- Allow only one mutating subagent at a time in normal operation.
- Allow parallel subagents only when every parallel subagent is strictly read-only. Say that explicitly in the prompt. Forbid all writes, including writes outside the repo such as databases, caches, services, or generated datasets.
- Every review round has three valid outcomes only: `completed-with-findings`, `completed-clean`, or `blocked-or-failed`. Treat any reviewer with `status != "completed"` or `needs_user_input = true` as `blocked-or-failed`, even if its `findings` array is empty.
- Reject `no-commit` before any mutation. That includes before opening the workflow changelog block for the initial round and before launching any later mutating repair-loop subagent. Explain that the workflow requires a fresh local commit as the review checkpoint for every completed implementation round.
- When a mutating subagent returns `blocked`, `failed`, or `needs_user_input = true`, still validate any machine-checkable side effects it reports before stopping. Validate any reported changelog line range and sublog format, and for blocked developer rounds also verify that `HEAD` did not advance and that no checkpoint commit was created. Treat malformed sublogs or blocked-round checkpoint commits as failures, not as normal blocked exits.
- When git safety or environment issues appear, use per-command flags, repo-local config, or sandbox-local workarounds. Do not write machine-global configuration such as `git config --global`.
- Track two counters across the whole workflow: `x` for the global subagent sequence and `y` for the per-role sequence.
- If subagent slots are exhausted, wait for running agents to finish or explicitly close completed agents.
- If the main agent writes reviewer archival sublogs into the changelog, treat that as a mutation and do not overlap it with any mutating subagent.

## Subagent Model and Reasoning Policy

- Apply this section only when the spawn tool lets you choose a subagent `model` and/or `reasoning_effort`. If those controls are unavailable, inherit the main-agent configuration and continue.
- Developer instructions may override this section directly.
- Before every spawn, choose the subagent `model` and `reasoning_effort` deliberately. Do not rely on accidental defaults when an explicit choice is available.
- Default to exact parity with the main agent. Any lower setting must be justified as clearly sufficient for that role and task. Any higher setting must be justified as clearly necessary.
- If model-family ordering is unclear, treat "same level" as "the same exact model" instead of guessing that another family is stronger or weaker.
- Respect the selected model's supported reasoning levels. If an exact inherited reasoning level is unavailable, choose the closest supported level that still honors the role-specific rule below and note why.
- `researcher` and `reviewer`: use the same model and same reasoning as the main agent by default. Raise either only when the task clearly needs deeper analysis. Do not lower either unless a higher-priority developer instruction requires it or the exact inherited setting is unavailable and the fallback is still clearly sufficient.
- `developer`: use the same model as the main agent. Reasoning may stay the same, go higher, or go lower by at most one level when the assigned task is clearly simpler than the main task. Example: if the main agent uses `high`, a developer may use `medium`, `high`, or `xhigh`.
- Extra helper subagents: use the same model or a clearly stronger model by default. Use the same reasoning or higher reasoning by default. Lower either only when the task is narrow enough that the weaker configuration is clearly sufficient and a stronger configuration is unnecessary.

## Prompt Templates

- Use [references/researcher-instruction-template.md](references/researcher-instruction-template.md) when launching any researcher. Choose the correct variant inside the file and fill every placeholder before sending it.
- Use [references/developer-instruction-template.md](references/developer-instruction-template.md) when launching any developer. Fill every placeholder and set `COMMIT_REQUIREMENT` to `create one local git commit and do not push when the round completes successfully; do not create a placeholder checkpoint commit for blocked or failed returns`.
- Use [references/reviewer-instruction-template.md](references/reviewer-instruction-template.md) when launching any reviewer. Choose the correct review scope variant and keep the deep-review wording intact.
- When a role may write to the changelog, include the changelog-format reference in its must-read items and repeat any exact wrapper lines that must be preserved.
- Never send raw placeholder tokens such as `{{TASK_OBJECTIVE}}` to a subagent. Replace them with concrete values or delete the unused line.
- Keep the matching schema from [references/output-schemas.md](references/output-schemas.md) embedded in the prompt you send to the subagent.

## Roles

- `researcher`: Study the repo, documentation, and online sources, then return conclusions, plan, risks, and references. Initial planning researchers are read-only and may run in parallel. A repair-loop researcher may write the changelog. Base the prompt on [references/researcher-instruction-template.md](references/researcher-instruction-template.md).
- `developer`: Implement the plan, run relevant checks, update the changelog when required, and create a local git commit without pushing when it completes a checkpointable round. Launch this role even when the researcher decides no source-code change is needed; the developer may still need to checkpoint changelog-only workflow updates when the workflow requires a commit-backed checkpoint. If the developer must return `blocked`, `failed`, or `needs_user_input = true`, it must not create a placeholder checkpoint commit just to satisfy the workflow. Base the prompt on [references/developer-instruction-template.md](references/developer-instruction-template.md).
- `reviewer`: Perform deep review without time pressure or artificial scope narrowing. Keep reviewers strictly read-only. Only after a review round is classified as `completed-with-findings` may the main agent or one dedicated mutating helper serialize the non-empty findings from that round's completed reviewers into reviewer changelog sublogs. Use a `commit` reviewer as the primary implementation reviewer, plus a `changelog` or fix-trace reviewer and a PR-style `diff` reviewer or confirmed `full-project` reviewer when the workflow requires them. For `commit` review, pass the checkpoint commit created in the immediately preceding developer step so the reviewer inspects the current round's work instead of an older target. Base the prompt on [references/reviewer-instruction-template.md](references/reviewer-instruction-template.md).
- You may create extra specialized helper subagents when they materially improve efficiency or reduce context usage. Keep those helpers read-only when they run in parallel. Allow mutation only when that helper is the single intentionally mutating subagent for the current step.

## Workflow

1. Prepare: confirm explicit opt-in and subagent capability; if the user requests `no-commit`, stop immediately before opening the workflow changelog block or launching any subagent. Then verify that the current working directory is inside a git work tree; stop and ask the user to create or enter a git repository if it is not. Then discover repo rules, branch state, and changelog location; open the workflow changelog block; run one or more read-only researchers; merge the resulting plan into context or untracked temporary storage that stays inside the repo or a tool-managed ephemeral temp directory.
2. Initial implementation: launch one developer; require implementation, changelog update when needed, relevant checks, and a local commit only when the developer completes the round. If the developer returns `status != "completed"` or `needs_user_input = true`, validate any reported developer side effects before stopping: if the developer reported a changelog line range, verify that range and the strict sublog format; if the developer reported no changelog write, require null developer changelog metadata, including `changelog_path`, `written_line_start`, `written_line_end`, and `changelog_format_ok`. Also verify that `HEAD` did not advance and that no checkpoint commit was created for the blocked round. If a blocked round created a commit, advanced `HEAD`, or reported malformed changelog metadata, treat it as a workflow failure instead of a normal stop. Otherwise relay the question or failure and do not launch reviewers. If the developer completed, verify that any required developer sublog matches the strict changelog format, that the reported line range covers the full sublog, that a checkpoint commit was created for the completed round, and that any reported git state or commit claim is true when later steps depend on it. If any check fails, send the work back for repair before review.
3. Initial review: launch the primary `commit` reviewer on the new commit created by the immediately preceding developer step. Add a `diff` reviewer only when branch comparison is required. Add a `full-project` reviewer only when whole-project review is required and already confirmed. Then classify the review round. If any reviewer returned `status != "completed"` or `needs_user_input = true`, do not declare success, do not write reviewer sublogs, and follow the failure path or relay the user question. If all reviewers completed and at least one reviewer returned non-empty findings, first check whether the next round is blocked by an unsupported `no-commit` request. If so, stop before serializing reviewer findings or launching the repair-loop researcher, because reviewer archival is itself a mutation. Otherwise serialize only those successful reviewers' findings into reviewer changelog sublogs in a deterministic order, and preserve the concrete `review target` plus every structured reviewer finding field, before launching the repair-loop researcher. If all reviewers completed and every findings array is empty, finish the workflow without an extra repair loop.
4. Repair loop: when completed reviewers returned actionable issues and the next round is allowed to proceed, launch exactly one mutating researcher to classify each issue, decide fix or no-fix, append the changelog, and return the written line range. Give that researcher the exact reviewer changelog range or ranges when they exist. If the researcher returns `status != "completed"` or `needs_user_input = true`, validate any reported researcher side effects before stopping: if the researcher reported a changelog line range, verify that range and the strict sublog format; if the researcher reported no changelog write, accept the active changelog path with null researcher line-range and changelog-format metadata. If the reported metadata is malformed, treat it as a workflow failure instead of a normal stop. Otherwise relay the question or failure and do not launch the developer. If the researcher completed, verify that researcher sublog before launching the developer. Then launch one developer regardless of that outcome and require it to read the exact researcher-written range. The developer may still need to create the required local commit even when no source-file change is needed if the workflow already contains changelog updates that must be checkpointed. If that developer returns `status != "completed"` or `needs_user_input = true`, validate any reported developer side effects before stopping: if the developer reported a changelog line range, verify that range and the strict sublog format; if the developer reported no changelog write, require null developer changelog metadata, including `changelog_path`, `written_line_start`, `written_line_end`, and `changelog_format_ok`. Also verify that `HEAD` did not advance and that no checkpoint commit was created for the blocked round. If a blocked round created a commit, advanced `HEAD`, or reported malformed changelog metadata, treat it as a workflow failure instead of a normal stop. Otherwise relay the question or failure without relaunching reviewers. If the developer completed, verify the developer changelog sublog, the required commit metadata for the completed round, and the next review inputs before relaunching reviewers: `commit` on the new developer commit, plus `changelog` or fix-trace, and `diff` only when branch comparison is required, plus optional `full-project` when already confirmed. Classify the new review round the same way as step 3 and repeat until no actionable issues remain.

## Timeouts and Failures

- Assume subagents may need substantial time. Use the current environment's supported multi-agent wait tool with long wait windows by default instead of reflexively polling. Use especially long waits for heavy implementation passes, deep review, and full-project review.
- When you need to steer a running subagent without changing or cancelling its task, send follow-up input without interrupting it. Use an interrupt only when you intentionally need to change the assignment, stop the current work, or demand an immediate status report after an abnormal delay.
- After repeated long waits, interrupt the subagent and request an immediate JSON status report with completed work, remaining work, and partial artifacts.
- Treat any reviewer that returns `blocked`, `failed`, or `needs_user_input = true` as a review-stage failure rather than a clean review. Retry when safe, or stop and ask the developer to intervene.
- Continue from that progress with a new subagent when safe. If the repo state or agent state cannot be repaired confidently, stop and ask the developer to intervene.

## Changelog

- Follow [references/changelog-format.md](references/changelog-format.md).
- The main agent may open or close the workflow block, may add one aggregate entry for parallel read-only work, and may serialize reviewer findings into reviewer sublogs. All other mutating subagent sublogs must be written by the mutating subagent itself.
- Read-only subagents do not write sublogs.
- If multiple read-only subagents in parallel produce information worth preserving, aggregate one concise main-agent entry instead of separate read-only sublogs.
- Only after a review round is classified as `completed-with-findings` and the workflow is allowed to enter the repair loop may the main agent serialize reviewer sublogs for that round. When multiple reviewers in that round returned non-empty findings, serialize those reviewer sublogs in a deterministic order, preserve the concrete review target and every reviewer finding field, and track the exact written ranges for the repair-loop researcher.
- Do not write any reviewer sublog for a round that is `blocked-or-failed`. In a `completed-with-findings` round, skip only the reviewers whose findings arrays are empty.
- Ask each mutating subagent to return the line range it wrote.
- When a blocked mutating subagent reports side effects, validate the reported sublog metadata and any blocked-round commit side effects before stopping. Do not treat malformed metadata or blocked-round checkpoint commits as normal blocked exits.
- Do not silently normalize a malformed mutating sublog after the fact. Send that role back to repair the changelog entry before continuing.

## Reporting

When the workflow finishes, report what was implemented, file modification statistics, lines changed, commit count, any relevant commit hashes when later steps depended on them, and any unresolved risks or user decisions that blocked further change.
