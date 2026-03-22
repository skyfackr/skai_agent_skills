# No-Git Mode

Read this file only when the target working directory is not inside a git work tree and the user explicitly confirmed continuing without git.

## Mode Selection

- If the target is inside a git work tree, stay in git mode. Do not use this file as an optional shortcut.
- Enter confirmed no-git mode only after warning the user that commit checkpoints and git-backed review targets are unavailable.
- Keep one workflow run in one mode. Do not switch between git mode and confirmed no-git mode mid-run. If the environment changes, restart the workflow instead of mixing rules.

## Baselines

- Capture two baseline types in confirmed no-git mode.
- `session baseline`: capture once immediately before the first mutating developer step. Use it as the cumulative baseline for the whole workflow run.
- `cycle baseline`: capture immediately before every mutating developer step, including the first one. The first cycle baseline may be the same capture as the session baseline.
- Use a deterministic project-local scratch root at `.self-reflective-iterative-development/no-git-state/`.
- Create one workflow scratch directory inside that root named `run-<workflow-start-utc-compact>`. Reuse that same directory for the full workflow run.
- Store the authoritative workflow manifest at `<workflow-scratch-dir>/manifest.json`.
- Prefer to store baseline artifacts inside that workflow scratch directory. If a tool-managed auto-clean temporary directory is unavoidable for a large artifact, still record the exact artifact location and fallback copy policy in the manifest.
- Always exclude `.self-reflective-iterative-development/no-git-state/` recursively from covered paths, baseline capture, delta generation, and reviewer handoff artifacts.
- If the safe boundary widens to the project root or any ancestor of the scratch root, keep that recursive exclusion active instead of reviewing workflow scratch artifacts.
- Capture the smallest safe path set that covers the developer's allowed write scope. If the safe boundary is unclear, widen it until it is safe rather than risk missing a changed file.
- Preserve enough information to reconstruct an exact review target. For text files, prefer before-state snapshots that can produce unified diffs. For binary or diff-hostile files, keep before and after copies and list those paths explicitly in the review handoff.
- Persist baseline metadata in the manifest, not only in main-agent context.
- Record at minimum: workflow start time, mode, scratch-root exclusion rule, session baseline artifact path, session covered paths, session capture time, each cycle baseline artifact path, each cycle covered paths, each cycle capture time, and the current active cycle index.
- When a review batch is frozen, also record any frozen changelog snapshot path and any delta artifact paths needed to rerun reviewers against the same inputs.
- Reload the manifest from disk after context compaction, restart, or recovery work before reconstructing any session-delta or cycle-delta review target. Do not ask read-only subagents to infer missing baseline metadata.
- If you cannot build a reliable baseline for the intended write scope, stop and ask the user instead of improvising a weaker review target.
- Treat session-baseline, cycle-baseline, manifest-persistence, and exact-delta reconstruction as main-agent-owned handoff integrity. Do not ask a developer or reviewer to repair a broken no-git baseline by making more workspace mutations.
- A baseline integrity failure includes a missing artifact, corrupted snapshot data, manifest-artifact mismatch, or inability to reconstruct the exact promised session or cycle delta.
- You may attempt local baseline-handoff repair with manifest data, preserved artifacts, or one read-only helper subagent, but do not mutate the workspace during that repair.
- If a required baseline or manifest check fails before the next mutating developer launch, do not launch that developer until baseline integrity is verified.
- If a required baseline or exact delta cannot be reconstructed confidently after a developer has already mutated the workspace, preserve the scratch directory, append a main-agent pause note, stop the workflow, and ask the user to intervene. Do not send the task back through another developer loop and do not weaken the review scope.

## Review Targets

- After each mutating developer finishes, compute the exact delta from the relevant baseline to the current state before launching the replacement reviewer.
- Before launching the first reviewer in any review batch, freeze the current workflow changelog state for that batch. Do not mutate the changelog until every reviewer in that batch has returned.
- In the initial review, confirmed no-git mode uses one `diff` reviewer on the delta between the session baseline and the current state. That first diff also covers the first cycle baseline.
- In each repair loop, confirmed no-git mode uses three sequential reviewers:
- `cycle diff reviewer`: review the delta between the current cycle baseline and the current state. This replaces the git-mode commit reviewer.
- `changelog or fix-trace reviewer`: review the workflow changelog, prior decisions, and whether follow-up fixes actually addressed earlier findings.
- `session diff reviewer`: review the delta between the session baseline and the current state, unless the workflow already has explicit confirmation for a full-project reviewer. This replaces the git-mode PR-style reviewer.
- Every no-git `diff` reviewer must receive the exact delta artifact, the covered path list, the scratch-root exclusion rule, the same frozen workflow changelog state for that batch, and this reference file in its must-read inputs.
- When a no-git `diff` reviewer sees the frozen workflow changelog state, treat the supplied delta as the primary review boundary. Widen scope only when the delta suggests a concrete spillover risk or a likely missed file outside the captured boundary.
- After the full review batch finishes, the main agent may transcribe one separate reviewer-formatted changelog entry for each reviewer with actionable findings.
- Do not silently fall back from baseline-derived delta review to changed-files-only review. If the delta is unreliable, stop and repair the baseline handoff or ask the user.

## Prompt Construction

- Include this file in must-read items for any developer or reviewer prompt that depends on confirmed no-git mode behavior.
- For developers in confirmed no-git mode, set `COMMIT_REQUIREMENT` to `none because the user explicitly confirmed no-git mode`.
- For reviewers in confirmed no-git mode, set `REVIEW_SCOPE` to `diff` for both cycle-delta and session-delta reviews. Use `full-project` only after the separate confirmation already required by the main skill.
- In git mode, do not use these substitutions. Keep commit-based and git-diff-based reviewers.

## Cleanup

- Remove the workflow scratch directory only after successful workflow completion.
- If the workflow pauses or fails, preserve the workflow scratch directory and report its path to the user.
- Report any leftover temporary artifact path if cleanup was not possible.
