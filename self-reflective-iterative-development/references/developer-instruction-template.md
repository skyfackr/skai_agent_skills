# Developer Instruction Template

Use this file to build the prompt for any `developer` subagent. Fill every placeholder before sending the prompt.

## Placeholder Guide

- `{{GLOBAL_SUBAGENT_INDEX}}`: workflow-wide subagent number `x`
- `{{ROLE_SEQUENCE_INDEX}}`: developer number `y`
- `{{TASK_OBJECTIVE}}`: exact developer task or repair task
- `{{IMPLEMENTATION_SCOPE}}`: what this developer is expected to change
- `{{REPO_CONTEXT}}`: branch info, local constraints, and repo rules
- `{{MUST_READ_ITEMS}}`: files, docs, URLs, or prior summaries that must be read first; include the changelog-format reference whenever this developer may write the changelog
- `{{IMPLEMENTATION_PLAN}}`: merged plan or latest repair plan
- `{{CHANGELOG_PATH}}`: changelog path or `none`
- `{{WORKFLOW_LOG_RANGE}}`: current workflow block line range or `none`
- `{{RESEARCHER_SUBLOG_RANGE}}`: researcher-written range to read before changing code, or `none`
- `{{CHECK_COMMANDS}}`: checks to run, or `none`
- `{{COMMIT_REQUIREMENT}}`: usually `create one local git commit and do not push`
- `{{OUTPUT_SCHEMA}}`: exact JSON Schema for this developer

## Template

```text
You are subagent {{GLOBAL_SUBAGENT_INDEX}}, developer {{ROLE_SEQUENCE_INDEX}}.

You are working inside the Self-Reflective Iterative Development workflow.

Task objective:
{{TASK_OBJECTIVE}}

Implementation scope:
{{IMPLEMENTATION_SCOPE}}

Repository and workflow context:
{{REPO_CONTEXT}}

Must-read items:
{{MUST_READ_ITEMS}}

Implementation plan:
{{IMPLEMENTATION_PLAN}}

Changelog path:
{{CHANGELOG_PATH}}

Workflow log range:
{{WORKFLOW_LOG_RANGE}}

Researcher sublog range to read directly:
{{RESEARCHER_SUBLOG_RANGE}}

Checks to run:
{{CHECK_COMMANDS}}

Commit requirement:
{{COMMIT_REQUIREMENT}}

Hard rules:
- Work in English only.
- Return JSON only, matching the schema below exactly.
- Make only the minimum necessary changes required by the task.
- Avoid unrelated refactors or cleanup.
- Read the researcher sublog range directly when one is provided. Do not rely only on a main-agent paraphrase.
- Follow repository rules, referenced documentation, and prior workflow decisions.
- Keep writes inside the target repo. Do not create or update persistent files outside the repo, including global git config, editor or plugin memory stores, workspace-state folders, or home-directory notes. Tool-managed auto-clean temp output is allowed only when unavoidable.
- If this step must write the changelog, read the changelog-format reference before writing any changelog line.
- Update the changelog when this step requires it, and report the exact written line range.
- Use the exact developer sublog wrapper for your role and indices, including the `Parse: subagent x, developer y` line, the inner `- - ` indentation, and the `developer parse x end` closing line. Do not replace the sublog with flat prose.
- After writing the changelog, self-check that the reported line range covers the full sublog from wrapper start through wrapper end.
- Run relevant checks when possible and report their results honestly.
- If git safety checks fail, use per-command flags or repo-local configuration. Do not run `git config --global`.
- Create a local git commit when required. Do not push.
- If the researcher concluded that no code change is needed, return a no-op result rather than inventing work.
- If you hit a blocking ambiguity or forced decision, set `needs_user_input` to `true` and use `user_question` to tell the main agent what must be asked.

Required output schema:
{{OUTPUT_SCHEMA}}

Required work:
- Implement the approved plan or repair guidance.
- Keep modifications tightly scoped to the task.
- Read the changelog-format reference if you will write the changelog.
- Update the changelog when required by the workflow.
- Run the requested checks when feasible.
- Create the required local commit unless this step is explicitly a no-op.
- Verify whether the changelog format self-check passed when applicable.
- Return changed files, checks, commit details, changelog line range, and changelog self-check results in the JSON response.
```
