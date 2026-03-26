# Changelog Format

Read this file before creating or extending the workflow changelog.

Unless a rule explicitly distinguishes file names, generic references below to the workflow `changelog` mean the selected workflow-owned changelog or task-log path for the active run.

## File Selection

- Reuse an existing repo-defined changelog or task log if repo rules, developer instructions, or an existing file already define one.
- Otherwise create a new project-level `changelog.md`.
- Follow the repository's language and ordering conventions for human-authored prose fields when they exist. If nothing defines the language, default those prose fields to English. The workflow block headers, sublog wrapper lines, and structural field names defined below are literal and must not be translated or replaced.
- The selected changelog or task-log path becomes a workflow-owned artifact for the active run.
- If the workflow creates a new changelog or task-log file because none existed, that file may still be untracked until a later checkpoint, but non-completed-round cleanup must not delete or rename it. When a later completed round checkpoints that same protected file for the first time, that first transition from no index entry to a tracked snapshot is allowed only in one of two cases: either the tracked file bytes still differ from the pre-checkpoint worktree bytes only by the declared append-only workflow sublog change, or, for the completed-developer post-commit-append flow defined below, the tracked snapshot exactly matches the pre-checkpoint worktree bytes and only the retained post-commit worktree differs from that tracked snapshot by the single sanctioned developer-sublog append at the active insertion point.
- Do not create separate repo-local scratch files outside the selected workflow-owned changelog or task-log path just to preserve planning context across rounds.

## Workflow Block

Append in chronological order unless the repo's existing changelog rules say otherwise.

Keep one workflow block per run. Separate it from earlier content with at least one blank line.

Use this exact workflow-block structure:

```text
**************Self-reflective iterative development changelog*****************
- workflow start time: yyyy-MM-dd hh:mm:ss T+-xxxx TZ
- task objective: <developer request summary>
*****************End of Self-reflective iterative development changelog - [yyyy-MM-dd]******************
```

Always insert new content above the closing line. Never overwrite earlier lines or write outside the workflow block.

When a mutating subagent writes to the changelog or task log, it may append only its new sublog at that active insertion point above the closing line. Do not rewrite earlier workflow-block lines, alter previously accepted sublogs, or make extra changelog/task-log edits outside the reported sublog range.

Do not open a workflow block for a request that the workflow rejects before start, including unsupported `no-commit` requests.

## Sublog Structure

Mutating subagents must write their own sublog blocks inside the workflow block.

Reviewer sublogs are the exception: reviewers stay read-only, and only the main agent may serialize reviewer findings after the entire review round has been classified as `completed-with-findings` and the workflow is actually allowed to enter the repair loop. Those reviewer sublogs are the raw archival record for that round and should not be deduplicated, merged, or rewritten to match later repair grouping.

The main agent may open the workflow block, may add one review archival plan sublog for each archived findings round, may add reviewer sublogs, and may add one aggregated reviewer issue map sublog for each archived findings round, but it must not rewrite or replace a mutating subagent's own sublog after the fact.

Use the global subagent counter `x` and the per-role counter `y` supplied by the main agent.

The wrapper lines, `Parse` line, and inner indentation below are required. Flat prose entries such as `developer 1 / subagent 2: ...` are not valid sublogs.

For the review archival plan sublog, the reviewer sublog, the aggregated reviewer issue map sublog, and the researcher sublog, every string-valued structural field that belongs to the mirrored JSON contract or the review archival plan contract must be serialized as a single-line JSON string literal on one physical changelog line. Do not use raw unescaped prose, multi-line continuations, or ad hoc quoting for those structural string values. The bare token `null` is reserved for actual JSON `null` and may appear only where the schema allows it, such as `is_regression_of` or `repair_plan`.

In the ordering rules below, `ascending raw string order` means ordinal comparison of the exact decoded string values with no locale-specific normalization, case folding, whitespace folding, punctuation stripping, or natural-number collation.

### Review Archival Plan Sublog

Use this main-agent-written sublog immediately before reviewer archival for any `completed-with-findings` review round. It durably records the exact ordered set of non-empty reviewer results that are supposed to be archived for that findings round.

```text
- ****review archival plan start*****
- - Parse: main agent
- - summary: "Archiving 2 non-empty reviewer results for this findings round."
- - archived_reviewers:
- - - planned_reviewer 1:
- - - - review_scope: "commit"
- - - - review_target: "0123456789abcdef0123456789abcdef01234567"
- - - - finding_count: 2
- - - planned_reviewer 2:
- - - - review_scope: "diff"
- - - - review_target: "base=89abcdef0123456789abcdef0123456789abcdef;head=0123456789abcdef0123456789abcdef01234567"
- - - - finding_count: 1
- ****review archival plan end*****
```

List only non-empty completed reviewer results in the exact canonical reviewer launch order for that round: `commit`, then `changelog`, then `diff`, then `full-project`, skipping absent or empty scopes. Preserve each listed reviewer's exact `review_scope`, exact `review_target`, and exact `finding_count`.

If the workflow pauses or resumes after this review archival plan sublog was written but before every listed reviewer sublog was archived completely and in order, do not rebuild the aggregated reviewer issue map from that partial reviewer prefix. Treat that archival attempt as incomplete durable evidence and rerun the whole review round on the same durable target before entering the repair loop. Only when the archived reviewer sublogs can be proven to satisfy this exact plan may a missing aggregated reviewer issue map sublog be rebuilt from reviewer archival.

The wrapper label `archived_reviewers:` is the serialized container for the planned archived reviewer list. The wrapper label `planned_reviewer N:` is a text serialization wrapper for one planned archived reviewer item. `Parse:` and `summary:` are envelope metadata for the changelog entry and are not part of the structural reviewer set being validated.

### Aggregated Reviewer Issue Map Sublog

Use this main-agent-written sublog immediately after reviewer archival that satisfies the immediately preceding review archival plan and before launching the repair-loop researcher. It is the durable changelog copy of the canonical aggregated issue queue.

This sublog is bound to the same active findings round as the immediately preceding review archival plan plus the reviewer archival that satisfies that plan and, through that archival ordering, to the latest completed developer sublog whose checkpoint triggered that review round. It does not need a separate serialized checkpoint field. Resume logic should use that structural binding instead of guessing from live `HEAD`.

```text
- ****aggregated reviewer issue map start*****
- - Parse: main agent
- - summary: "Built 2 aggregated issues for repair triage."
- - aggregated_issues:
- - - aggregated_issue 1:
- - - - issue_id: "agg-3"
- - - - canonical_summary: "Null dereference on empty input"
- - - - source_findings:
- - - - - source_finding 1:
- - - - - - reviewer_sublog_range: "60-82"
- - - - - - finding_number: 1
- - - - - - review_scope: "commit"
- - - - - - review_target: "0123456789abcdef0123456789abcdef01234567"
- - - - - - title: "Null dereference on empty input"
- - - - - - location: "src/foo.py:42"
- - - - - - suggested_next_step: "guard the empty-input path and keep the dereference unreachable."
- - - - - source_finding 2:
- - - - - - reviewer_sublog_range: "83-101"
- - - - - - finding_number: 2
- - - - - - review_scope: "diff"
- - - - - - review_target: "base=89abcdef0123456789abcdef0123456789abcdef;head=0123456789abcdef0123456789abcdef01234567"
- - - - - - title: "Null dereference on empty input"
- - - - - - location: "src/foo.py:42"
- - - - - - suggested_next_step: "guard the empty-input path and keep the dereference unreachable."
- - - aggregated_issue 2:
- - - - issue_id: "agg-4"
- - - - canonical_summary: "Missing regression coverage for the new empty-input path"
- - - - source_findings:
- - - - - source_finding 1:
- - - - - - reviewer_sublog_range: "60-82"
- - - - - - finding_number: 2
- - - - - - review_scope: "commit"
- - - - - - review_target: "0123456789abcdef0123456789abcdef01234567"
- - - - - - title: "Missing regression coverage for the new empty-input path"
- - - - - - location: "tests/test_foo.py:18"
- - - - - - suggested_next_step: "add focused regression coverage for the empty-input path."
- ****aggregated reviewer issue map end*****
```

Record every canonical aggregated `issue_id` and the exact source-finding mapping for that issue. Merge only truly equivalent duplicates in this sublog: archived reviewer findings whose `title`, `location`, and `suggested_next_step` match exactly after duplicate-normalization that trims only leading and trailing ASCII space, tab, carriage return, and line feed, collapses each internal maximal run of those same characters to a single ASCII space, and lowercases ASCII `A-Z` only. Keep related but distinct findings as separate aggregated issues. Set each aggregated issue's `canonical_summary` to the exact `title` of its first `source_findings` entry under the canonical source ordering. Semantic uniqueness invariants also apply here: top-level aggregated `issue_id` values must be unique; within one aggregated issue, `source_findings` must not repeat the same `(reviewer_sublog_range, finding_number)` pair; and across the full aggregated issue list, one source finding must not appear under more than one aggregated issue. This sublog is the durable recovery source for pause-resume, compaction, and blocked, failed, or `needs_user_input = true` repair-loop cases that need to rebuild `{{REVIEWER_FINDINGS_JSON}}`.

Treat this sublog as the durable structural source for `{{REVIEWER_FINDINGS_JSON}}`, not as a loose prose summary. The transient JSON must preserve the same aggregated-issue order, the same per-issue `source_findings` order, and the same logical field values using the exact schema from `references/output-schemas.md`: each aggregated issue has `issue_id`, `canonical_summary`, and ordered `source_findings`, and each source finding has `reviewer_sublog_range`, `finding_number`, `review_scope`, `review_target`, `title`, `location`, and `suggested_next_step`.

The wrapper label `aggregated_issues:` is the serialized container for the top-level JSON array. The wrapper labels `aggregated_issue N:` and `source_finding N:` are text serialization wrappers for array items. `Parse:` and `summary:` are envelope metadata for the changelog entry and are not part of the structural mirror. When checking whether the durable sublog and the transient JSON match, compare the logical fields, values, and ordering after decoding the required single-line JSON string literals for structural string fields, instead of treating those wrapper labels or envelope lines as schema fields.

### Researcher Sublog

```text
- ****researcher start*****
- - Parse: subagent 5, researcher 2
- - summary: "Triaged 3 repair decisions across 2 aggregated issues."
- - issue_decisions:
- - - decision 1:
- - - - issue_id: "agg-8.1"
- - - - aggregated_issue_id: "agg-8"
- - - - source_finding_refs:
- - - - - ref 1:
- - - - - - reviewer_sublog_range: "60-82"
- - - - - - finding_number: 1
- - - - decision: "fix"
- - - - reason: "the validation path still dereferences the first item before checking for empty input."
- - - - repair_plan: "guard the empty-input case and add focused regression coverage."
- - - decision 2:
- - - - issue_id: "agg-8.2"
- - - - aggregated_issue_id: "agg-8"
- - - - source_finding_refs:
- - - - - ref 1:
- - - - - - reviewer_sublog_range: "60-82"
- - - - - - finding_number: 2
- - - - decision: "not-a-bug"
- - - - reason: "the reported follow-up duplicates existing automated coverage in the same round."
- - - - repair_plan: null
- - - decision 3:
- - - - issue_id: "agg-9"
- - - - aggregated_issue_id: "agg-9"
- - - - source_finding_refs:
- - - - - ref 1:
- - - - - - reviewer_sublog_range: "83-101"
- - - - - - finding_number: 1
- - - - decision: "fix"
- - - - reason: "the new validation branch skips required normalization."
- - - - repair_plan: "restore normalization before validation and add a regression test."
- ****researcher parse 5 end*****
```

When a repair-loop researcher triages aggregated issues, record every triage decision individually inside the researcher sublog. Each decision must include `issue_id`, `aggregated_issue_id`, `source_finding_refs`, `decision`, `reason`, and `repair_plan`. Completed `fix` decisions must use a non-null implementation-ready `repair_plan`; completed `not-a-bug` and `accept-risk` decisions must serialize `repair_plan: null`. If no split is needed, the decision `issue_id` must equal the parent aggregated issue id exactly. If one aggregated issue is split into multiple repair decisions, record the parent `aggregated_issue_id` plus every derived child `issue_id` and the exact `source_finding_refs` that belong to each child decision.

When one aggregated issue is split into multiple child decisions, sort those child decisions in the canonical child-decision order before assigning child ids: compare their ordered `source_finding_refs` lists lexicographically by parsed `reviewer_sublog_range` start line, parsed end line, and `finding_number`, with the shorter list first if one list is a strict prefix of the other. Break any remaining ties by `decision` ascending in raw string order, then by `repair_plan` with `null` before any string and strings compared in raw string order, then by `reason` ascending in raw string order. If two would still tie on all of those fields, they are not distinct child decisions for this workflow and must be merged instead of receiving separate child ids. Then assign child ids as `<aggregated_issue_id>.1`, `<aggregated_issue_id>.2`, and so on in that order with no gaps. A completed researcher sublog must form a complete non-overlapping partition of every parent aggregated issue's `source_findings`: no `source_finding_ref` may appear under more than one decision for the same parent, every referenced finding must belong to that parent aggregated issue, and the union of those refs must equal the parent's full source set exactly.

Treat this sublog as the durable structural source for completed fix-triage decision content, not as a loose prose summary. The serialized changelog text must preserve the same decision order, the same per-decision `source_finding_refs` order, and the same logical field values as the completed researcher JSON under the researcher-sublog serialization rules.

The wrapper label `issue_decisions:` is the serialized container for the `issue_decisions` array. The wrapper labels `decision N:` and `ref N:` are text serialization wrappers for array items. `Parse:` and `summary:` are envelope metadata for the changelog entry and are not part of the structural mirror. The literal text `null` in `repair_plan:` serializes JSON `null`. When checking whether the durable researcher sublog and the completed researcher JSON match, compare the logical fields, values, and ordering after decoding the required single-line JSON string literals for structural string fields, instead of treating those wrapper labels or envelope lines as schema fields.

### Reviewer Sublog

```text
- ****reviewer start*****
- - Parse: subagent 7, reviewer 3
- - review scope: "commit"
- - review target: "0123456789abcdef0123456789abcdef01234567"
- - summary: "Found 2 actionable issues in the current round checkpoint commit."
- - findings:
- - - finding 1:
- - - - severity: "high"
- - - - title: "Null dereference on empty input"
- - - - reasoning: "the code reads `items[0]` before validating length."
- - - - description: "Empty input now throws before the new path can exit safely."
- - - - location: "src/foo.py:42"
- - - - is_regression_of: null
- - - - suggested_next_step: "guard the empty case and add regression coverage."
- - - finding 2:
- - - - severity: "medium"
- - - - title: "Missing regression coverage for the new empty-input path"
- - - - reasoning: "the changed behavior is currently untested."
- - - - description: "The newly changed path has no direct automated coverage."
- - - - location: "tests/test_foo.py:18"
- - - - is_regression_of: null
- - - - suggested_next_step: "add a focused regression test."
- ****reviewer parse 7 end*****
```

### Developer Sublog

```text
- ****developer start*****
- - Parse: subagent 2, developer 1
- - summary: "Implemented the approved task changes."
- - checkpoint commit: 0123456789abcdef0123456789abcdef01234567
- - changed files: src/task_metrics.py, tests/test_task_metrics.py
- - checks: python -m unittest discover -s tests -v
- ****developer parse 2 end*****
```

Every completed developer round must write a developer sublog, and that sublog must include the exact `checkpoint commit` hash created for that round so the workflow block retains a durable pointer to the reviewed checkpoint even when later reviewer sublogs are absent. To avoid circular hash logic, the normal completed-round order is: create the checkpoint commit first, then append the developer sublog containing that real hash. In that special completed-round flow, the developer sublog is a sanctioned post-commit append on the workflow-owned changelog or task-log path: the retained index state for that path must still match the checkpoint commit snapshot, while the retained worktree may differ from that snapshot only by that one developer sublog append at the active insertion point. Do not create an empty developer sublog just to report a blocked, failed, or `needs_user_input = true` round. If a developer returns without a retained developer sublog at exit, omit the developer sublog and use `null` developer changelog metadata in the JSON result, including `changelog_path`, `written_line_start`, `written_line_end`, and `changelog_format_ok`. If the developer tentatively wrote a sublog and then removed it during non-completed-round cleanup, still report null retained metadata. Null line metadata does not authorize deleting the workflow-owned changelog or task-log file itself when that file is protected for the active run.

Do not create an empty researcher sublog just to report a blocked, failed, or `needs_user_input = true` fix-triage round. If a fix-triage researcher returns without a retained researcher sublog at exit, keep the active workflow log path and use `null` line ranges and `null` changelog-format metadata in the JSON result. If cleanup also retained a commit, `HEAD` drift, or other retained side-effect metadata, still keep those line-range and changelog-format fields `null` because no retained researcher sublog exists, and report the real retained side-effect metadata separately. If the researcher tentatively wrote a sublog and then removed it during non-completed-round cleanup, still report null retained line metadata. Null line metadata does not authorize deleting the workflow-owned changelog or task-log file itself when that file is protected for the active run.

The extra inner `- ` indentation is required for lines inside the sublog. Reviewer finding field lines use one extra `- ` level below each `finding N:` wrapper. Do not collapse structured reviewer fields into free text. The returned line range must cover the entire sublog from the wrapper start line through the wrapper end line.

Treat reviewer sublogs as the durable raw archival record for reviewer output. Serialize `review scope`, `review target`, reviewer `summary`, and every reviewer finding string field as single-line JSON string literals. The literal text `null` in `is_regression_of:` serializes JSON `null`; when `is_regression_of` is non-null, serialize the exact canonical prior-finding reference token `<reviewer_sublog_range>#<finding_number>` as a single-line JSON string literal.

When rebuilding or validating `KNOWN_PRIOR_FINDINGS_JSON`, use the reviewer-sublog serialization rules explicitly. The spaced changelog labels `review scope` and `review target` map to the JSON fields `review_scope` and `review_target`. The wrapper label `findings:` is the serialized container for that reviewer sublog's findings array. Each `finding N:` wrapper is a text serialization wrapper for one finding item and contributes the canonical `finding_number` value `N`. `Parse:` and reviewer `summary` are envelope metadata and are not part of the JSON contract.

For reviewer sublogs, `review target` must match the actual scope the reviewer inspected. For `commit` review, record the exact full checkpoint commit hash string created for that same round, with no prose prefix such as `commit `. For follow-up `changelog` review keyed to one completed researcher sublog, record that exact researcher sublog range in canonical `<start>-<end>` form. For `diff` review, record the exact durable `base=<40-hex>;head=<40-hex>` string for that round using exact full commit hashes, not movable refs. For `full-project` review, record the exact durable `scope=full-project;head=<40-hex>` string for that round using the exact full commit hash of the reviewed snapshot.

## Who Writes

- Read-only subagents do not write sublogs.
- Parallel read-only subagents still increment the `x` and `y` counters even though they do not write.
- If a parallel read-only group produces information worth keeping between steps, preserve it only in context or a tool-managed ephemeral temp location. Do not write a read-only planning aggregate note into the changelog.
- The review archival plan sublog is written only by the main agent immediately before reviewer archival for a `completed-with-findings` review round.
- Reviewer sublogs are written only by the main agent after the entire review round has been classified as `completed-with-findings`.
- The aggregated reviewer issue map sublog is written by the main agent immediately after reviewer archival that satisfies the immediately preceding review archival plan for that findings round and before the repair-loop researcher runs.
- If the workflow pauses after the review archival plan sublog is written but before the archived reviewer sublogs can be proven to satisfy that plan completely, do not rebuild the aggregated reviewer issue map from the partial reviewer prefix. Resume by rerunning that review round on the same durable target instead.
- If the workflow pauses after reviewer archival for a findings round and the archived reviewer sublogs can be proven to satisfy the immediately preceding review archival plan, but before the aggregated reviewer issue map sublog is written and validated, resume by deterministically rebuilding that missing map from the archived reviewer sublogs for that round before launching the repair-loop researcher.
- If the latest aggregated reviewer issue map sublog candidate for that findings round is partial, malformed, or otherwise fails validation under the aggregated-issue-map serialization rules, treat that attempted map append as abandoned recovery evidence. Do not use it for handoff, pause-resume recovery, or later `agg-*` root allocation. If the archived reviewer sublogs can still be proven to satisfy the immediately preceding review archival plan, rebuild and validate a fresh aggregated reviewer issue map sublog from those reviewer sublogs; otherwise rerun that review round on the same durable target instead of guessing from the invalid map text.
- If an unsupported `no-commit` request would stop the next round, do not serialize reviewer sublogs for that findings round because that archival write is itself a mutation.
- Do not write a reviewer sublog for an empty findings array.
- Do not write any reviewer sublog for a round where any reviewer was blocked, failed, or returned `needs_user_input = true`, even if another reviewer in that same round returned non-empty findings.
- When multiple archived reviewer findings describe the same underlying defect, keep all of them in the reviewer sublogs. Perform deduplication only in the separate aggregated issue queue that is handed off as `{{REVIEWER_FINDINGS_JSON}}` and persisted in the aggregated reviewer issue map sublog for the repair-loop researcher.
- Do not rely on transient `{{REVIEWER_FINDINGS_JSON}}` alone for traceability. Persist the canonical aggregated issue queue and its source-finding mapping in the aggregated reviewer issue map sublog, and keep the durable sublog structurally aligned with the exact `REVIEWER_FINDINGS_JSON` schema from `references/output-schemas.md` under the aggregated-issue-map serialization rules above.
- Preserve the exact `review target` and every reviewer finding field when serializing reviewer sublogs. Serialize reviewer string fields as single-line JSON string literals, and when a reviewer field is `null`, write the bare token `null`.
- Treat reviewer sublogs as the durable structural source for `KNOWN_PRIOR_FINDINGS_JSON` in later follow-up review rounds. Rebuild that prior-findings JSON from reviewer sublogs under the reviewer-sublog serialization rules above instead of reconstructing it from memory alone, but never from an abandoned partial reviewer archival prefix that cannot be proven to satisfy the immediately preceding review archival plan for that findings round. Unless a higher-priority workflow rule narrows the set further, include every earlier archived reviewer finding in the same workflow block whose review round can be proven to satisfy its immediately preceding review archival plan, and order that prior-findings JSON by workflow-block archival order, then reviewer-sublog order, then `finding_number`.
- When multiple reviewers in the same `completed-with-findings` round return non-empty findings, append their reviewer sublogs in the exact reviewer launch order for that round. Reviewer launch order is itself canonical: `commit`, then `changelog`, then `diff`, then `full-project`, skipping absent scopes.
- A researcher in the repair loop may write because that stage is explicitly mutating.
- If a fix-triage researcher splits one aggregated reviewer issue into multiple child decisions, keep the reviewer sublogs unchanged and record the split plus each child decision's exact `source_finding_refs` only in the researcher output and researcher sublog.
- A completed developer round must write its own developer sublog instead of asking the main agent to summarize it later, even when no other changelog update was required for that round. That sublog must include the exact checkpoint commit hash for the completed round.
- A fix-triage researcher that returns blocked, failed, or `needs_user_input = true` may omit a researcher sublog entirely only if no retained researcher sublog remains at exit and the protected workflow-owned changelog or task-log file still exists. Do not create an empty sublog or placeholder changelog entry just to record the blockage.
- A developer that returns blocked, failed, or `needs_user_input = true` before checkpointing may omit a developer sublog entirely only if no retained developer sublog remains at exit and any protected workflow-owned changelog or task-log file still exists. Do not create an empty sublog or placeholder checkpoint entry just to record the blockage.

## Line Tracking

- Ask every mutating subagent to return the start and end line numbers it wrote.
- Track the full workflow block range and the latest sublog range so later agents can read the right context.
- Track the latest completed developer sublog range and its exact `checkpoint commit` field so a resumed workflow can recover the pending `commit` review target from durable changelog state instead of inferring it from live `HEAD`.
- Track the review archival plan sublog range separately from reviewer sublog ranges so resume logic can distinguish a complete archived findings round from an interrupted archival prefix.
- Track reviewer sublog ranges separately and pass the exact active findings-round reviewer range or ranges to the repair-loop researcher before that researcher is launched.
- Track the aggregated reviewer issue map sublog range separately and pass that exact active findings-round range to the repair-loop researcher before that researcher is launched.
- Track any workflow-owned changelog or task-log path that must continue to exist between rounds, even when that file is currently untracked.
- Treat reported line ranges as retained-at-exit ranges only. Tentative sublog content that was fully removed during non-completed-round cleanup should not be reported as a retained range.
- When building the deduplicated aggregated reviewer issue list for the repair-loop researcher, assign each aggregated issue a canonical stable `issue_id`, include `canonical_summary`, and persist the exact ordered `source_findings` needed to map each aggregated issue back to the supporting reviewer sublog range or ranges and the source finding identity.
- Write every `reviewer_sublog_range` in canonical decimal `<start>-<end>` form with no zero padding and no extra text, and require `end >= start`.
- On the first write for a findings round, merge only equivalent duplicates whose `title`, `location`, and `suggested_next_step` match exactly after duplicate-normalization that trims only leading and trailing ASCII space, tab, carriage return, and line feed, collapses each internal maximal run of those same characters to a single ASCII space, and lowercases ASCII `A-Z` only. Then sort `source_findings` by parsed `reviewer_sublog_range` start line ascending, then parsed end line ascending, then `finding_number` ascending, then `review_scope`, `review_target`, `title`, `location`, and `suggested_next_step` ascending in raw string order. Set each aggregated issue's `canonical_summary` to the exact `title` of its first `source_findings` entry under that source ordering. Then sort aggregated issues by their first `source_findings` entry under that source ordering, break ties by `canonical_summary` ascending in raw string order, and assign new `agg-<n>` ids in that sorted order where the root integer `n` starts at one plus the maximum root integer already used by any structured `issue_id` or `aggregated_issue_id` field value preserved in validated aggregated reviewer issue map sublogs or completed researcher sublogs within the workflow block. Never backfill gaps and ignore free-text mentions of `agg-*` tokens outside those validated structural fields.
- When a fix-triage researcher emits completed `issue_decisions`, preserve a canonical order: first by the parent `aggregated_issue_id` order from `{{REVIEWER_FINDINGS_JSON}}`, then by parsed child identifier order within that parent where the unsplit parent id sorts first when present and child ids sort by their parsed positive integer suffix ascending. Within each decision, sort `source_finding_refs` by parsed `reviewer_sublog_range` start line ascending, then parsed end line ascending, then `finding_number` ascending.
- Track the latest completed repair-loop researcher sublog range separately from the pre-triage aggregated reviewer issue map so pause-resume logic can choose the correct durable recovery source.
- When a fix-triage researcher splits an aggregated issue, record the mapping from `aggregated_issue_id` to each derived child `issue_id` and that child's exact `source_finding_refs` in the researcher output and researcher sublog. Use the canonical child-decision ordering rule above before assigning child ids, and number those child ids as `<aggregated_issue_id>.1`, `<aggregated_issue_id>.2`, and so on with no gaps.
- If no completed repair-loop researcher sublog exists yet for the active findings round, recover the transient triage input from the validated aggregated reviewer issue map sublog and reviewer sublogs. If reviewer archival exists for that round but the aggregated reviewer issue map sublog is still missing, or only a partial, malformed, or otherwise invalid candidate exists, first prove that the archived reviewer sublogs satisfy the immediately preceding review archival plan exactly. If they do not, rerun that review round instead of rebuilding from a partial archival prefix. If they do, rebuild and validate the missing map from the reviewer sublogs using the canonical duplicate-merging, ordering, and `agg-*` allocation rules, then recover the transient triage input from the rebuilt durable map plus the reviewer sublogs.
- If a completed repair-loop researcher sublog already exists for the active findings round and the next developer checkpoint has not replaced it, use that researcher sublog as the durable recovery source for the exact triage decisions, including child `issue_id` values, decisions, and `source_finding_refs`.
- If a completed developer sublog exists for the active round and no later durable artifact for that same checkpoint proves that review already advanced beyond raw `commit` review, recover that `commit` review target from the latest completed developer sublog's exact `checkpoint commit` field. Durable proof includes a review archival plan plus reviewer archival sublogs for that checkpoint, a matching aggregated reviewer issue map sublog derived from that checkpoint's review round, or a completed repair-loop researcher sublog derived from that checkpoint's archived findings. If a prior clean `commit` review for that checkpoint finished without durable archival, rerunning that review on resume is intentional and acceptable.
- If a required follow-up `changelog` review keyed to an exact completed researcher sublog range finished cleanly without durable archival, rerunning that same clean follow-up `changelog` review on resume is intentional and acceptable until later durable artifacts prove the workflow already moved past that exact researcher-written range.
- If a clean `diff` review keyed to an exact `base=<40-hex>;head=<40-hex>` target or a clean `full-project` review keyed to an exact `scope=full-project;head=<40-hex>` target finished without durable archival, rerunning that same exact clean review on resume is intentional and acceptable until later durable artifacts prove the workflow already moved past that exact target.
- If the exact reviewer sublog range or ranges for the active findings round are missing from the fix-triage handoff, or if the validated durable aggregated reviewer issue map sublog and the transient `{{REVIEWER_FINDINGS_JSON}}` handoff disagree before a completed researcher sublog exists for that round, stop and repair the mismatch before continuing the repair loop. A mismatch includes changed logical fields, changed field values, changed item order after applying the aggregated-issue-map serialization rules above, or any aggregated `source_finding` that cannot be structurally cross-checked back to an archived reviewer finding with the same `review_scope`, `review_target`, `title`, `location`, and `suggested_next_step`.
- Give the developer the exact researcher-written line range during the repair loop.
- Verify the sublog text inside the reported line range before relying on it in later steps.
- When a blocked, failed, or `needs_user_input = true` developer retains no developer sublog at exit, use null developer changelog metadata instead of inventing a synthetic range, but still require any protected workflow-owned changelog or task-log file to exist.
- When a blocked, failed, or `needs_user_input = true` fix-triage researcher retains no researcher sublog at exit, keep the active workflow log path and use null line-range and changelog-format metadata instead of inventing synthetic values, but still require any protected workflow-owned changelog or task-log file to exist.
