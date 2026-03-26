# Self-Reflective Iterative Development

Claude Code plugin that ports the repository's original Codex skill into a Claude-native package.

## Included Components

- Skill: `self-reflective-iterative-development`
- Agents:
  - `srid-researcher`
  - `srid-fix-triage-researcher`
  - `srid-developer`
  - `srid-reviewer`

## What It Does

This plugin coordinates a guarded implementation workflow for tasks that need:

- explicit planning and research
- tightly scoped code changes
- checkpoint commits
- repeated review and repair loops
- durable changelog tracking
- strict JSON handoffs between roles

## Notes

- Invoke the skill explicitly.
- Run it from the main Claude Code thread so it can coordinate the workflow agents.
- The workflow assumes a git work tree and requires a fresh local commit for each completed implementation round.
