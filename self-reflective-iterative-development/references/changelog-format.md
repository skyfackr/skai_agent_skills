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

## Sublog Structure

Mutating subagents should write their own sublog blocks inside the workflow block.

The main agent may open the workflow block and may add one aggregate note for parallel read-only work, but it should not rewrite or replace a mutating subagent's own sublog after the fact.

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

### Developer Sublog

```text
- ****developer start*****
- - Parse: subagent 2, developer 1
- - summary: Implemented the approved task changes.
- - changed files: src/task_metrics.py, tests/test_task_metrics.py
- - checks: python -m unittest discover -s tests -v
- ****developer parse 2 end*****
```

The extra inner `- ` indentation is required for lines inside the sublog. The returned line range must cover the entire sublog from the wrapper start line through the wrapper end line.

## Who Writes

- Read-only subagents do not write sublogs.
- Parallel read-only subagents still increment the `x` and `y` counters even though they do not write.
- If a parallel read-only group produces information that must be preserved in the changelog, the main agent should aggregate that information into one concise entry instead of asking those subagents to write.
- A researcher in the repair loop may write because that stage is explicitly mutating.
- A developer that is required to update the changelog should write its own developer sublog instead of asking the main agent to summarize it later.

## Line Tracking

- Ask every mutating subagent to return the start and end line numbers it wrote.
- Track the full workflow block range and the latest sublog range so later agents can read the right context.
- Give the developer the exact researcher-written line range during the repair loop.
- Verify the sublog text inside the reported line range before relying on it in later steps.
