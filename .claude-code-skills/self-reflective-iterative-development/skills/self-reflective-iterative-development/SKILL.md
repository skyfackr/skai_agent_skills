---
name: self-reflective-iterative-development
description: Coordinate a guarded multi-agent implementation, review, and repair workflow with strict JSON contracts, changelog tracking, checkpoint commits, and repeated researcher-developer-reviewer loops. Use only when the user explicitly asks for this heavyweight self-reflective iterative development process or a clearly equivalent multi-agent auto-review workflow inside a git work tree. Do not invoke implicitly.
disable-model-invocation: true
argument-hint: "[task or repair objective]"
---

# Self-Reflective Iterative Development

This skill ports the repository's original Codex workflow into a Claude Code plugin without changing its core operating contracts.

The migration changes the packaging and orchestration surface only:

- Claude Code skill packaging replaces the Codex skill package.
- Claude plugin agents replace ad hoc runtime role selection.
- The main Claude thread remains the workflow coordinator.

The durable workflow contracts remain in the copied reference files:

- `references/output-schemas.md`
- `references/changelog-format.md`
- `references/researcher-instruction-template.md`
- `references/developer-instruction-template.md`
- `references/reviewer-instruction-template.md`

Treat those references as authoritative for JSON shapes, sublog structure, reviewer issue mapping, and role prompt templates.

## Main-Thread Only

Run this skill only from the main Claude Code conversation.

Do not run the whole workflow inside a forked skill context or a subagent:

- the coordinator must be able to launch and manage workflow agents
- Claude subagents cannot recursively manage later subagents the way this workflow requires

## When To Use

Use this skill only when all of the following are true:

- the user explicitly asks for this workflow or a clearly equivalent guarded multi-agent implementation-and-review loop
- the current directory is inside a git work tree
- the coordinator can launch the plugin agents listed below
- the coordinator can wait on running workflow agents
- the coordinator can send follow-up input to running workflow agents
- the coordinator can close completed workflow agents

Do not invoke it implicitly. It is expensive, mutating, and broader than normal coding assistance.

## Workflow Agents

Use these plugin agents and do not silently substitute other roles:

- `srid-researcher`
- `srid-fix-triage-researcher`
- `srid-developer`
- `srid-reviewer`

Role mapping:

- `srid-researcher`: read-only planning research
- `srid-fix-triage-researcher`: repair-loop triage when explicitly authorized to mutate only the workflow log
- `srid-developer`: tightly scoped implementation, checks, checkpoint commit creation, and developer sublog append
- `srid-reviewer`: read-only commit, changelog, diff, or full-project review

If these plugin agents are unavailable, stop and tell the user. Do not degrade to a looser workflow without confirmation.

## Required Reads

Before launching any workflow agent:

1. Read `references/output-schemas.md`.
2. Read `references/changelog-format.md`.
3. Before launching a specific role, read the matching role template file and fill every placeholder before dispatching the agent.

Use the copied reference files directly from this skill directory. Do not paraphrase a template when the exact template can be supplied.

## Agent Configuration Policy

Use Claude-native settings that stay as close as possible to the original workflow's parent-parity policy:

- use `model: inherit` for workflow agents unless a higher-priority instruction explicitly requires another model
- omit explicit `effort` so the active session policy can flow into the workflow agents unless a higher-priority instruction explicitly requires an override
- if the runtime cannot launch, wait on, message, or close workflow agents with these settings, stop instead of silently downgrading the workflow

This plugin does not hardcode a fixed role-level reasoning policy by default because the original workflow preferred parent parity when observable and used fallback logic only when the runtime required it.

## Safety Gate

Stop immediately if any of these conditions fails:

- not in a git work tree
- the user requests `no-commit`
- the workflow agents are unavailable

Additional gates:

- Ask for confirmation before whole-project review when the current branch is `main`, when the user sets the current branch as the review base, or when the user explicitly requests a whole-project audit.
- Make only the minimum necessary change set required by the user task.
- Keep all persistent writes inside the target repository.
- When any workflow agent reaches a blocking ambiguity or forced choice, relay that question to the user instead of guessing.

## Core Contracts

- Keep workflow prompts and schema keys in English.
- When the workflow-owned changelog or task-log file already uses another durable language convention, preserve that language for human-authored durable log prose while keeping the exact structural wrapper lines required by `references/changelog-format.md`.
- Give every workflow agent an explicit JSON output contract.
- Independently verify machine-checkable claims that affect control flow, especially changelog line ranges, git status, retained dirty paths, and checkpoint commit hashes.
- Allow only one mutating workflow agent at a time.
- Run agents in parallel only when every parallel agent is strictly read-only.

## Baseline Capture

Before any mutating round:

1. Capture current `HEAD`.
2. Capture the git status signals used for cleanup checks.
3. Capture the retained content fingerprint for every sanctioned workflow-owned changelog or task-log path that may remain dirty.
4. Capture any protected workflow-owned changelog or task-log path that must continue to exist even if untracked.

Treat that snapshot as the accepted baseline for the round. Later validation must compare against the baseline, not just against a coarse dirty/clean label.

## Changelog And Task-Log Rules

- Use an existing repo changelog or task log when repo rules or existing files define one.
- Otherwise create a project-level `changelog.md`.
- Treat changelog writes as mutations.
- Append only new validated workflow sublogs at the active insertion point.
- Do not rewrite earlier accepted workflow text.
- If a workflow agent reports a written line range, verify it directly.

The exact wrapper format, archival plan format, reviewer sublogs, aggregated issue maps, and researcher/developer sublogs are defined in `references/changelog-format.md`.

## Agent Prompting Rules

When dispatching a workflow agent:

1. Read the matching role template from `references/`.
2. Fill every placeholder.
3. Include all must-read files explicitly.
4. Include the exact JSON schema required for that round.
5. Make the scope narrow and concrete.

Do not ask a workflow agent to improvise its own schema, role boundaries, or durable log shape.

## Execution Order

Use this fixed coordinator order:

1. Preflight safety checks.
2. Capture the accepted baseline.
3. Launch a planning researcher when implementation guidance is needed.
4. Launch one developer for the approved scope.
5. Validate the developer result and checkpoint commit.
6. Launch reviewers in canonical order:
   - `commit`
   - `changelog` when follow-up review is required
   - `diff` when branch comparison is required
   - optional `full-project` only after confirmation
7. If reviewers find actionable issues, archive and aggregate findings, run fix triage through the researcher, then loop back to the developer.
8. Finish only when the review round is clean or the workflow is blocked for user input.

## Research Phase

For planning research:

- use `srid-researcher`
- keep the run read-only
- require evidence-backed conclusions
- require a concrete implementation plan

For repair-loop triage:

- use `srid-fix-triage-researcher`
- authorize only workflow-log mutation when that round must append a researcher sublog
- require exact issue coverage based on the aggregated reviewer issue map and archived reviewer sublogs

## Developer Phase

Use `srid-developer` for every mutating implementation round.

Developer requirements:

- read the latest researcher guidance directly when provided
- keep modifications tightly scoped
- run requested checks when feasible
- create exactly one fresh local checkpoint commit only for a completed round
- append the developer sublog after the checkpoint commit when the round completes
- report retained side effects honestly when cleanup fails

## Review Phase

Use `srid-reviewer` for all review scopes.

Reviewer requirements:

- stay read-only
- review only the exact supplied target
- return self-contained actionable findings
- preserve regression references exactly when prior findings are supplied

Treat each review round as one of three outcomes only:

- `completed-with-findings`
- `completed-clean`
- `blocked-or-failed`

## Failure Handling

If a mutating workflow agent returns `blocked`, `failed`, or `needs_user_input = true`:

- validate any retained side effects before stopping
- verify that `HEAD` did not drift unless explicitly reported as a failure
- verify that no checkpoint commit was silently retained for a non-completed round
- verify that no new out-of-scope dirty path appeared
- verify that protected workflow log paths still exist
- for every sanctioned workflow-owned changelog or task-log path that may remain dirty, compare its retained content fingerprint against the accepted baseline instead of relying only on a coarse dirty or clean status signal

Malformed sublogs, missing protected workflow paths, unexpected retained commits, or retained out-of-scope dirty paths are workflow failures, not normal blocked exits.

## Reporting

When the workflow finishes, report:

- what was implemented
- which files changed
- what checks ran
- how many commits were created
- the relevant checkpoint commit hashes
- any unresolved risks or user decisions that blocked further progress

## Reference Preservation Note

This Claude plugin intentionally preserves the original workflow's heavy-duty contracts by keeping the copied `references/` files as the durable source of truth. The skill and plugin agents should adapt Claude Code behavior to those contracts, not weaken the contracts to fit a lighter workflow.
