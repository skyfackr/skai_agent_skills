# Changelog Format

Read this file before creating or extending the workflow changelog.

## File Selection

- Reuse an existing repo-defined changelog or task log if repo rules, developer instructions, or an existing file already define one.
- Otherwise create a new project-level `changelog.md`.
- Follow the repository's language and ordering conventions when they exist. If nothing defines the language, default to English.
- The selected changelog or task-log path becomes a workflow-owned artifact for the active run.
- If the workflow creates a new changelog or task-log file because none existed, that file may still be untracked until a later checkpoint, but blocked-round cleanup must not delete or rename it.

## Workflow Block

Append in chronological order unless the repo's existing changelog rules say otherwise.

Keep one workflow block per run. Separate it from earlier content with at least one blank line.

Use this structure unless an existing file already establishes an equivalent format:

```text
**************Self-reflective iterative development changelog*****************
- workflow start time: yyyy-MM-dd hh:mm:ss T+-xxxx TZ
- task objective: <developer request summary>
*****************End of Self-reflective iterative development changelog - [yyyy-MM-dd]******************
```

Always insert new content above the closing line. Never overwrite earlier lines or write outside the workflow block.

Do not open a workflow block for a request that the workflow rejects before start, including unsupported `no-commit` requests.

## Sublog Structure

Mutating subagents should write their own sublog blocks inside the workflow block.

Reviewer sublogs are the exception: reviewers stay read-only, and the main agent or one dedicated mutating helper may serialize reviewer findings only after the entire review round has been classified as `completed-with-findings` and the workflow is actually allowed to enter the repair loop. Those reviewer sublogs are the raw archival record for that round and should not be deduplicated, merged, or rewritten to match later repair grouping.

The main agent may open the workflow block, may add one aggregate note for parallel read-only work, may add reviewer sublogs, and may add one aggregated reviewer issue map sublog, but it should not rewrite or replace a mutating subagent's own sublog after the fact.

Use the global subagent counter `x` and the per-role counter `y` supplied by the main agent.

When no repo-specific equivalent already exists, the wrapper lines, `Parse` line, and inner indentation below are required. Flat prose entries such as `developer 1 / subagent 2: ...` are not valid sublogs.

### Aggregated Reviewer Issue Map Sublog

Use this main-agent-written sublog immediately after reviewer archival and before launching the repair-loop researcher. It is the durable changelog copy of the canonical aggregated issue queue.

```text
- ****aggregated reviewer issue map start*****
- - Parse: main agent
- - summary: Built 2 aggregated issues for repair triage.
- - aggregated issues:
- - - aggregated issue 1:
- - - - issue id: agg-3
- - - - canonical summary: Empty-input guard bug reported by multiple reviewers.
- - - - source findings:
- - - - - source 1:
- - - - - - reviewer sublog range: 60-82
- - - - - - finding number: 1
- - - - - - review scope: commit
- - - - - - review target: commit abc1234
- - - - - - title: Null dereference on empty input
- - - - - - location: src/foo.py:42
- - - - - source 2:
- - - - - - reviewer sublog range: 83-101
- - - - - - finding number: 2
- - - - - - review scope: diff
- - - - - - review target: branch diff vs main
- - - - - - title: Empty-input path still dereferences the first item
- - - - - - location: src/foo.py:42
- - - aggregated issue 2:
- - - - issue id: agg-4
- - - - canonical summary: Missing regression coverage for the new empty-input path.
- - - - source findings:
- - - - - source 1:
- - - - - - reviewer sublog range: 60-82
- - - - - - finding number: 1
- - - - - - review scope: commit
- - - - - - review target: commit abc1234
- - - - - - title: Missing regression coverage for the new empty-input path
- - - - - - location: tests/test_foo.py:18
- ****aggregated reviewer issue map end*****
```

Record every canonical aggregated `issue_id` and the exact source-finding mapping for that issue. Merge only truly equivalent duplicates in this sublog; keep related but distinct findings as separate aggregated issues. This sublog is the durable recovery source for pause-resume, compaction, and blocked repair-loop cases that need to rebuild `{{REVIEWER_FINDINGS_JSON}}`.

### Researcher Sublog

```text
- ****researcher start*****
- - Parse: subagent 5, researcher 2
- - summary: Triaged 3 repair decisions across 2 aggregated issues.
- - triage decisions:
- - - decision 1:
- - - - issue id: agg-8.1
- - - - aggregated issue id: agg-8
- - - - source finding refs:
- - - - - ref 1:
- - - - - - reviewer sublog range: 60-82
- - - - - - finding number: 1
- - - - decision: fix
- - - - reason: the validation path still dereferences the first item before checking for empty input.
- - - - repair plan: guard the empty-input case and add focused regression coverage.
- - - decision 2:
- - - - issue id: agg-8.2
- - - - aggregated issue id: agg-8
- - - - source finding refs:
- - - - - ref 1:
- - - - - - reviewer sublog range: 60-82
- - - - - - finding number: 2
- - - - decision: not-a-bug
- - - - reason: the reported follow-up duplicates existing automated coverage in the same round.
- - - - repair plan: none
- - - decision 3:
- - - - issue id: agg-9
- - - - aggregated issue id: agg-9
- - - - source finding refs:
- - - - - ref 1:
- - - - - - reviewer sublog range: 83-101
- - - - - - finding number: 1
- - - - decision: fix
- - - - reason: the new validation branch skips required normalization.
- - - - repair plan: restore normalization before validation and add a regression test.
- ****researcher parse 5 end*****
```

When a repair-loop researcher triages aggregated issues, record every triage decision individually inside the researcher sublog. Each decision must include `issue_id`, `aggregated_issue_id`, `source finding refs`, `decision`, `reason`, and `repair_plan`. If no split is needed, the decision `issue_id` may equal the parent aggregated issue id. If one aggregated issue is split into multiple repair decisions, record the parent `aggregated_issue_id` plus every derived child `issue_id` and the exact `source finding refs` that belong to each child decision.

### Reviewer Sublog

```text
- ****reviewer start*****
- - Parse: subagent 7, reviewer 3
- - review scope: commit
- - review target: commit abc1234
- - summary: Found 2 actionable issues in the current round checkpoint commit.
- - findings:
- - - finding 1:
- - - - severity: high
- - - - title: Null dereference on empty input
- - - - reasoning: the code reads `items[0]` before validating length.
- - - - description: Empty input now throws before the new path can exit safely.
- - - - location: src/foo.py:42
- - - - is_regression_of: none
- - - - suggested_next_step: guard the empty case and add regression coverage.
- - - finding 2:
- - - - severity: medium
- - - - title: Missing regression coverage for the new empty-input path
- - - - reasoning: the changed behavior is currently untested.
- - - - description: The newly changed path has no direct automated coverage.
- - - - location: tests/test_foo.py:18
- - - - is_regression_of: none
- - - - suggested_next_step: add a focused regression test.
- ****reviewer parse 7 end*****
```

### Developer Sublog

```text
- ****developer start*****
- - Parse: subagent 2, developer 1
- - summary: Implemented the approved task changes.
- - changed files: src/task_metrics.py, tests/test_task_metrics.py
- - checks: python -m unittest discover -s tests -v
- ****developer parse 2 end*****
```

Do not create an empty developer sublog just to report a blocked or failed round. If a developer returns without a retained developer sublog at exit, omit the developer sublog and use `null` developer changelog metadata in the JSON result, including `changelog_path`, `written_line_start`, `written_line_end`, and `changelog_format_ok`. If the developer tentatively wrote a sublog and then removed it during blocked-round cleanup, still report null retained metadata. Null line metadata does not authorize deleting the workflow-owned changelog or task-log file itself when that file is protected for the active run.

Do not create an empty researcher sublog just to report a blocked or failed fix-triage round. If a fix-triage researcher returns without a retained researcher sublog at exit, keep the active changelog path and use `null` line ranges and `null` changelog-format metadata in the JSON result. If the researcher tentatively wrote a sublog and then removed it during blocked-round cleanup, still report null retained line metadata. Null line metadata does not authorize deleting the workflow-owned changelog or task-log file itself when that file is protected for the active run.

The extra inner `- ` indentation is required for lines inside the sublog. Reviewer finding field lines use one extra `- ` level below each `finding N:` wrapper. Do not collapse structured reviewer fields into free text. The returned line range must cover the entire sublog from the wrapper start line through the wrapper end line.

For reviewer sublogs, `review target` must match the actual scope the reviewer inspected. For `commit` review, record the checkpoint commit hash created for that same round.

## Who Writes

- Read-only subagents do not write sublogs.
- Parallel read-only subagents still increment the `x` and `y` counters even though they do not write.
- If a parallel read-only group produces information that must be preserved in the changelog, the main agent should aggregate that information into one concise entry instead of asking those subagents to write.
- Reviewer sublogs are written by the main agent or one dedicated mutating helper only after the entire review round has been classified as `completed-with-findings`.
- The aggregated reviewer issue map sublog is written by the main agent immediately after reviewer archival for that findings round and before the repair-loop researcher runs.
- If an unsupported `no-commit` request would stop the next round, do not serialize reviewer sublogs for that findings round because that archival write is itself a mutation.
- Do not write a reviewer sublog for an empty findings array.
- Do not write any reviewer sublog for a round where any reviewer was blocked, failed, or returned `needs_user_input = true`, even if another reviewer in that same round returned non-empty findings.
- When multiple archived reviewer findings describe the same underlying defect, keep all of them in the reviewer sublogs. Perform deduplication only in the separate aggregated issue queue that is handed off as `{{REVIEWER_FINDINGS_JSON}}` and persisted in the aggregated reviewer issue map sublog for the repair-loop researcher.
- Do not rely on transient `{{REVIEWER_FINDINGS_JSON}}` alone for traceability. Persist the canonical aggregated issue queue and its source-finding mapping in the aggregated reviewer issue map sublog.
- Preserve the exact `review target` and every reviewer finding field when serializing reviewer sublogs. When a reviewer field is `null`, write `none`.
- When multiple reviewers in the same `completed-with-findings` round return non-empty findings, append their reviewer sublogs in a deterministic order, preferably the launch order for that round.
- A researcher in the repair loop may write because that stage is explicitly mutating.
- If a fix-triage researcher splits one aggregated reviewer issue into multiple child decisions, keep the reviewer sublogs unchanged and record the split plus each child decision's exact `source finding refs` only in the researcher output and researcher sublog.
- A developer that is required to update the changelog should write its own developer sublog instead of asking the main agent to summarize it later.
- A fix-triage researcher that returns blocked or failed may omit a researcher sublog entirely only if no retained researcher sublog remains at exit and the protected workflow-owned changelog or task-log file still exists. Do not create an empty sublog or placeholder changelog entry just to record the blockage.
- A developer that returns blocked or failed before checkpointing may omit a developer sublog entirely only if no retained developer sublog remains at exit and any protected workflow-owned changelog or task-log file still exists. Do not create an empty sublog or placeholder checkpoint entry just to record the blockage.

## Line Tracking

- Ask every mutating subagent to return the start and end line numbers it wrote.
- Track the full workflow block range and the latest sublog range so later agents can read the right context.
- Track reviewer sublog ranges separately and pass the relevant reviewer range or ranges to the repair-loop researcher when they exist.
- Track the aggregated reviewer issue map sublog range separately and pass it to the repair-loop researcher when it exists.
- Track any workflow-owned changelog or task-log path that must continue to exist between rounds, even when that file is currently untracked.
- Treat reported line ranges as retained-at-exit ranges only. Tentative sublog content that was fully removed during blocked-round cleanup should not be reported as a retained range.
- When building the deduplicated aggregated reviewer issue list for the repair-loop researcher, assign each aggregated issue a canonical stable `issue_id` and persist enough provenance in the aggregated reviewer issue map sublog to map each aggregated issue back to the supporting reviewer sublog range or ranges and the source finding identity.
- Track the latest completed repair-loop researcher sublog range separately from the pre-triage aggregated reviewer issue map so pause-resume logic can choose the correct durable recovery source.
- When a fix-triage researcher splits an aggregated issue, record the mapping from `aggregated_issue_id` to each derived child `issue_id` and that child's exact `source finding refs` in the researcher output and researcher sublog.
- If no completed repair-loop researcher sublog exists yet for the active findings round, recover the transient triage input from the aggregated reviewer issue map sublog and reviewer sublogs.
- If a completed repair-loop researcher sublog already exists for the active findings round and the next developer checkpoint has not replaced it, use that researcher sublog as the durable recovery source for the exact triage decisions, including child `issue_id` values, decisions, and `source finding refs`.
- If the durable aggregated reviewer issue map sublog and the transient `{{REVIEWER_FINDINGS_JSON}}` handoff disagree before a completed researcher sublog exists for that round, stop and repair the mismatch before continuing the repair loop.
- Give the developer the exact researcher-written line range during the repair loop.
- Verify the sublog text inside the reported line range before relying on it in later steps.
- When a blocked developer retains no developer sublog at exit, use null developer changelog metadata instead of inventing a synthetic range, but still require any protected workflow-owned changelog or task-log file to exist.
- When a blocked fix-triage researcher retains no researcher sublog at exit, keep the active changelog path and use null line-range and changelog-format metadata instead of inventing synthetic values, but still require any protected workflow-owned changelog or task-log file to exist.
