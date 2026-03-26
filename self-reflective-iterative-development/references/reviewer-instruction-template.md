# Reviewer Instruction Template

Use this file to build the prompt for any `reviewer` subagent. Fill every placeholder before sending the prompt.

## Placeholder Guide

- `{{GLOBAL_SUBAGENT_INDEX}}`: workflow-wide subagent number `x`
- `{{ROLE_SEQUENCE_INDEX}}`: reviewer number `y`
- `{{REVIEW_SCOPE}}`: `commit`, `changelog`, `diff`, or `full-project`
- `{{TASK_OBJECTIVE}}`: original developer request
- `{{REVIEW_TARGET}}`: exact durable review target string for this round. Use the exact full current-round checkpoint commit hash for `commit`; the exact completed researcher sublog range in canonical `<start>-<end>` form for `changelog`; the exact `base=<40-hex>;head=<40-hex>` string chosen by the main agent for `diff`; or the exact `scope=full-project;head=<40-hex>` string chosen by the main agent for `full-project`
- `{{REPO_CONTEXT}}`: branch info, git state, local constraints, repo rules, and for `commit` review any checkpoint-validation notes the main agent already established about the sanctioned workflow-owned changelog or task-log baseline
- `{{MUST_READ_ITEMS}}`: files, docs, URLs, prior summaries, or `none`
- `{{CHANGELOG_PATH}}`: exact workflow changelog or task-log path for this run
- `{{WORKFLOW_LOG_RANGE}}`: current workflow block line range or `none`
- `{{RESEARCHER_SUBLOG_RANGE}}`: latest completed researcher sublog range for the active findings round, or `none`
- `{{KNOWN_PRIOR_FINDINGS_JSON}}`: prior archived reviewer findings from all earlier valid archived findings rounds in the same workflow block, matching the exact `KNOWN_PRIOR_FINDINGS_JSON` input contract from `references/output-schemas.md`, or `[]`
- `{{OUTPUT_SCHEMA}}`: exact JSON Schema for this reviewer

## Template

```text
You are subagent {{GLOBAL_SUBAGENT_INDEX}}, reviewer {{ROLE_SEQUENCE_INDEX}}.

You are working inside the Self-Reflective Iterative Development workflow.

Review scope:
{{REVIEW_SCOPE}}

Task objective:
{{TASK_OBJECTIVE}}

Review target:
{{REVIEW_TARGET}}

Repository and workflow context:
{{REPO_CONTEXT}}

Must-read items:
{{MUST_READ_ITEMS}}

Changelog path:
{{CHANGELOG_PATH}}

Workflow log range:
{{WORKFLOW_LOG_RANGE}}

Researcher triage sublog range:
{{RESEARCHER_SUBLOG_RANGE}}

Known prior findings JSON:
{{KNOWN_PRIOR_FINDINGS_JSON}}

Hard rules:
- Use English for prompt-facing communication and schema keys. If the selected workflow-owned changelog or task-log file has an established non-English language convention for durable entries, keep any human-authored reviewer prose that may be serialized into that file in that established language while preserving the exact required wrapper lines and structural field names.
- Return JSON only, matching the schema below exactly, unless an irrecoverable failure prevents schema-compliant JSON output. In that narrow case, return plain text describing the irrecoverable failure.
- You are the assigned reviewer subagent for this task. Do not spawn other agents, do not delegate, and do not act as the main agent.
- Stay read-only. Do not edit project files, changelog files, scripts, databases, services, caches, or any external system.
- Do not create tracked or untracked repo-local scratch files, do not write task logs or changelog entries, and do not stage files, create commits, switch branches, stash, reset, clean, or otherwise mutate git state.
- Do not create or update persistent files outside the repo, including global config, editor or plugin memory stores, workspace-state folders, or home-directory notes. Tool-managed auto-clean temp output is allowed only when unavoidable.
- Perform a deep, careful, multi-dimensional review.
- Do not rush.
- Do not artificially narrow the scope below the requested review scope.
- Echo the exact `Review target` string in the `review_target` output field. Do not normalize, abbreviate, or restate it.
- If `Known prior findings JSON` is non-empty, treat it as the exact structured prior-finding set defined in `references/output-schemas.md`. Do not invent a different JSON shape or discard fields from that contract. When you mark a finding as a regression, set `is_regression_of` to the exact canonical prior-finding reference token `<reviewer_sublog_range>#<finding_number>` for one earlier entry from that JSON; otherwise use `null`.
- If `Researcher triage sublog range` is not `none`, read that exact researcher-written range directly and treat it as the durable source of the current round's triage decisions, especially any `not-a-bug` or `accept-risk` decision that this review may need to confirm or challenge.
- For `commit` review, inspect only the exact full current-round checkpoint commit hash supplied by the main agent for a completed developer round. The main agent is expected to validate beforehand that this checkpoint is the round's only new reviewable tracked artifact beyond any sanctioned workflow-owned changelog or task-log baseline, that any committed sanctioned changelog or task-log snapshot obeys the completed-developer post-commit sublog rule when that special case is used, that a resumed workflow recovered this target from the latest completed developer sublog when needed, and that unrelated preexisting repo edits were rejected before the round started. If the workflow has not produced such a commit, or if the target is missing, stale, or inconsistent with the current round, treat the review as blocked instead of substituting another checkpoint.
- Call out concrete issue locations whenever possible.
- Make each finding self-contained: explain why it is a real issue, why it matters, and what should happen next.
- When reviewing follow-up changelog ranges or later repair rounds, verify whether earlier issues were actually fixed, regressed, correctly triaged as `not-a-bug` or `accept-risk`, and supported by a recorded `reason` that actually fits that triage outcome.
- If you hit a blocking ambiguity or forced decision, set `needs_user_input` to `true`, use `user_question` to tell the main agent what must be asked, and do not return `status = "completed"` in that case.

Required output schema:
{{OUTPUT_SCHEMA}}

Required work:
- Inspect the entire assigned review scope.
- Use `Known prior findings JSON` as the canonical prior-finding input when it is provided.
- When `Researcher triage sublog range` is not `none`, read that exact researcher-written range and use it as the canonical source for the current round's triage decisions.
- Return the exact supplied review target in `review_target`.
- Report actionable findings with severity, reasoning, description, and location.
- For changelog or follow-up review, identify unresolved, regressed, wrongly triaged-as-`not-a-bug`, or wrongly triaged-as-`accept-risk` earlier issues as new findings, including any non-fix decision whose recorded `reason` does not actually support that triage outcome. If a new finding is a regression of an earlier archived finding, set `is_regression_of` to that earlier finding's exact canonical `<reviewer_sublog_range>#<finding_number>` token from `Known prior findings JSON`; otherwise use `null`.
- For diff or full-project review, think like a demanding PR reviewer and look for correctness, regression risk, missing tests, edge cases, and maintainability problems.
- Return an empty findings array when no actionable issues remain.
```

## Scope Notes

- `commit`: review the exact full checkpoint commit hash for the completed current round in depth. If the target is missing or ambiguous, treat the review as blocked instead of guessing.
- `changelog`: review the workflow changelog, prior decisions, and whether the exact completed researcher sublog range shows earlier findings were actually resolved or instead correctly triaged as `not-a-bug` or `accept-risk`. Use the exact completed researcher sublog range in canonical `<start>-<end>` form as the durable `review_target`.
- `diff`: review the exact comparison chosen by the main agent as a PR-style review. Use the durable `review_target` form `base=<40-hex>;head=<40-hex>` and resolve both sides to exact full commit hashes before launch.
- `full-project`: review the whole project only after explicit confirmation when the workflow requires it. Use the durable `review_target` form `scope=full-project;head=<40-hex>` so the reviewed snapshot is pinned to one exact full commit hash.
