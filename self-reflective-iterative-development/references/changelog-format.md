# Changelog Format

Read this file before creating or extending the workflow changelog.

## File Selection

- Reuse an existing repo-defined changelog or task log if repo rules, developer instructions, or an existing file already define one.
- Otherwise create a new project-level `changelog.md`.
- Follow the repository's language and ordering conventions when they exist. If nothing defines the language, default to English.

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

Reviewer sublogs are the exception: reviewers stay read-only, and the main agent or one dedicated mutating helper may serialize reviewer findings only after the entire review round has been classified as `completed-with-findings` and the workflow is actually allowed to enter the repair loop.

The main agent may open the workflow block, may add one aggregate note for parallel read-only work, and may add reviewer sublogs, but it should not rewrite or replace a mutating subagent's own sublog after the fact.

Use the global subagent counter `x` and the per-role counter `y` supplied by the main agent.

When no repo-specific equivalent already exists, the wrapper lines, `Parse` line, and inner indentation below are required. Flat prose entries such as `developer 1 / subagent 2: ...` are not valid sublogs.

### Researcher Sublog

```text
- ****researcher start*****
- - Parse: subagent 5, researcher 2
- - summary: Investigated reviewer findings 3 and 4.
- - decision: Fix finding 3, reject finding 4 as expected behavior.
- - repair plan: Update validation path and add regression coverage.
- ****researcher parse 5 end*****
```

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

Do not create an empty developer sublog just to report a blocked or failed round. If a developer returns before writing approved changelog content for a checkpointable round, omit the developer sublog and use `null` developer changelog metadata in the JSON result, including `changelog_path`, `written_line_start`, `written_line_end`, and `changelog_format_ok`.

Do not create an empty researcher sublog just to report a blocked or failed fix-triage round. If a fix-triage researcher returns before writing approved changelog content, keep the active changelog path and use `null` line ranges and `null` changelog-format metadata in the JSON result.

The extra inner `- ` indentation is required for lines inside the sublog. Reviewer finding field lines use one extra `- ` level below each `finding N:` wrapper. Do not collapse structured reviewer fields into free text. The returned line range must cover the entire sublog from the wrapper start line through the wrapper end line.

For reviewer sublogs, `review target` must match the actual scope the reviewer inspected. For `commit` review, record the checkpoint commit hash created for that same round.

## Who Writes

- Read-only subagents do not write sublogs.
- Parallel read-only subagents still increment the `x` and `y` counters even though they do not write.
- If a parallel read-only group produces information that must be preserved in the changelog, the main agent should aggregate that information into one concise entry instead of asking those subagents to write.
- Reviewer sublogs are written by the main agent or one dedicated mutating helper only after the entire review round has been classified as `completed-with-findings`.
- If an unsupported `no-commit` request would stop the next round, do not serialize reviewer sublogs for that findings round because that archival write is itself a mutation.
- Do not write a reviewer sublog for an empty findings array.
- Do not write any reviewer sublog for a round where any reviewer was blocked, failed, or returned `needs_user_input = true`, even if another reviewer in that same round returned non-empty findings.
- Preserve the exact `review target` and every reviewer finding field when serializing reviewer sublogs. When a reviewer field is `null`, write `none`.
- When multiple reviewers in the same `completed-with-findings` round return non-empty findings, append their reviewer sublogs in a deterministic order, preferably the launch order for that round.
- A researcher in the repair loop may write because that stage is explicitly mutating.
- A developer that is required to update the changelog should write its own developer sublog instead of asking the main agent to summarize it later.
- A fix-triage researcher that returns blocked or failed before writing may omit a researcher sublog entirely. Do not create an empty sublog or placeholder changelog entry just to record the blockage.
- A developer that returns blocked or failed before checkpointing may omit a developer sublog entirely. Do not create an empty sublog or placeholder checkpoint entry just to record the blockage.

## Line Tracking

- Ask every mutating subagent to return the start and end line numbers it wrote.
- Track the full workflow block range and the latest sublog range so later agents can read the right context.
- Track reviewer sublog ranges separately and pass the relevant reviewer range or ranges to the repair-loop researcher when they exist.
- Give the developer the exact researcher-written line range during the repair loop.
- Verify the sublog text inside the reported line range before relying on it in later steps.
- When a blocked developer writes no developer sublog, use null developer changelog metadata instead of inventing a synthetic range.
- When a blocked fix-triage researcher writes no researcher sublog, keep the active changelog path and use null line-range and changelog-format metadata instead of inventing synthetic values.
