# Output Schemas

Use these JSON Schema templates as starting points. Extend them when needed, but always give each subagent an explicit schema in the prompt.

## Common Rules

- Keep prompts in English.
- State the role, task scope, read-only or mutating status, relevant git context, and any changelog path or line range.
- Include `needs_user_input` and `user_question` whenever a blocking decision is possible.
- Reviewer findings should explain both the issue and why it is a real problem.
- For fix-triage prompts, `{{REVIEWER_FINDINGS_JSON}}` must be a deduplicated aggregated issue list with canonical stable `issue_id` values and provenance back to the source reviewer findings. Reviewer sublogs remain the raw archival record and are not the same artifact as the triage issue list.
- When an aggregated reviewer issue map sublog exists in the changelog, `{{REVIEWER_FINDINGS_JSON}}` must be its transient mirror. If the two disagree, repair the handoff before continuing the repair loop.
- When reviewer results are archived into the changelog, preserve the concrete review target and every structured reviewer finding field without lossy summarization.
- Do not force placeholder commits or empty changelog entries just to satisfy schema fields. These metadata fields describe retained-at-exit state. Use `false` and `null` values only when a blocked round exits without a retained checkpoint commit or retained changelog sublog; if cleanup failed and retained side effects still exist at exit, return the real retained metadata. Protected workflow-owned changelog or task-log file existence is main-agent state and must still be preserved even when line metadata is `null`.
- Treat non-JSON output as failure unless the subagent explicitly reports an irrecoverable error.

## Read-Only Researcher

Pair this schema with [researcher-instruction-template.md](researcher-instruction-template.md) using the read-only planning variant.

```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string", "enum": ["completed", "blocked", "failed"] },
    "summary": { "type": "string" },
    "findings": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "topic": { "type": "string" },
          "conclusion": { "type": "string" },
          "evidence": { "type": "array", "items": { "type": "string" } }
        },
        "required": ["topic", "conclusion", "evidence"],
        "additionalProperties": false
      }
    },
    "implementation_plan": { "type": "array", "items": { "type": "string" } },
    "risks": { "type": "array", "items": { "type": "string" } },
    "must_read": { "type": "array", "items": { "type": "string" } },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["status", "summary", "findings", "implementation_plan", "risks", "must_read", "needs_user_input", "user_question"],
  "additionalProperties": false
}
```

## Fix-Triage Researcher

Pair this schema with [researcher-instruction-template.md](researcher-instruction-template.md) using the fix-triage variant.

The fix-triage prompt must supply `{{REVIEWER_FINDINGS_JSON}}` as a deduplicated aggregated issue list. Merge only equivalent duplicate findings. Each aggregated issue must include a canonical stable `issue_id` assigned by the main agent and preserve source metadata such as review scope, review target, title, and location for every merged finding so the researcher can trace it back to the archived reviewer sublogs.

When the changelog already contains an aggregated reviewer issue map sublog, the fix-triage prompt should also pass that line range to the researcher. The researcher should treat that durable map as the recovery source for canonical aggregated issue ids and source-finding membership if the transient handoff is missing or the workflow resumes before the fix-triage researcher completes. Once a completed researcher sublog exists for that active repair round, use that researcher sublog as the durable recovery source for the exact triage output until the next developer checkpoint supersedes it.

`issue_decisions` must reference those aggregated issues deterministically. Most aggregated issues should produce one decision. If the researcher discovers that one aggregated issue actually contains multiple distinct actionable findings, it may emit multiple child decisions linked to the same `aggregated_issue_id`. True duplicates should stay consolidated. Every `issue_decisions` item must also preserve exact source membership via `source_finding_refs`, which identifies the original reviewer findings that support that decision.

`issue_id` in the output schema is the decision identifier. When no split is needed, use the aggregated issue's canonical `issue_id` as both `issue_id` and `aggregated_issue_id`. When a split is needed, keep `aggregated_issue_id` equal to the parent aggregated issue id and derive deterministic child `issue_id` values such as `<aggregated_issue_id>.1`, `<aggregated_issue_id>.2`. In both cases, `source_finding_refs` must name the exact reviewer finding or findings that belong to that decision; split child decisions must not rely only on the shared parent `aggregated_issue_id` for traceability.

Blocked or failed fix-triage researcher results may validly report the active `changelog_path` with `written_line_start`, `written_line_end`, and `changelog_format_ok` set to `null` when no retained researcher sublog exists at exit. If cleanup failed and a researcher sublog still exists at exit, it must return the real retained line range and format result so the main agent can fail the round. Null line metadata does not authorize deleting the active workflow-owned changelog or task-log file.

```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string", "enum": ["completed", "blocked", "failed"] },
    "summary": { "type": "string" },
    "issue_decisions": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "issue_id": { "type": "string" },
          "aggregated_issue_id": { "type": "string" },
          "source_finding_refs": {
            "type": "array",
            "minItems": 1,
            "items": {
              "type": "object",
              "properties": {
                "reviewer_sublog_range": { "type": "string" },
                "finding_number": { "type": "integer", "minimum": 1 }
              },
              "required": ["reviewer_sublog_range", "finding_number"],
              "additionalProperties": false
            }
          },
          "decision": { "type": "string", "enum": ["fix", "not-a-bug", "accept-risk", "need-user-input"] },
          "reason": { "type": "string" },
          "repair_plan": { "type": ["string", "null"] }
        },
        "required": ["issue_id", "aggregated_issue_id", "source_finding_refs", "decision", "reason", "repair_plan"],
        "additionalProperties": false
      }
    },
    "changelog_path": { "type": "string" },
    "written_line_start": { "type": ["integer", "null"], "minimum": 1 },
    "written_line_end": { "type": ["integer", "null"], "minimum": 1 },
    "changelog_format_ok": { "type": ["boolean", "null"] },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["status", "summary", "issue_decisions", "changelog_path", "written_line_start", "written_line_end", "changelog_format_ok", "needs_user_input", "user_question"],
  "additionalProperties": false
}
```

## Developer

Pair this schema with [developer-instruction-template.md](developer-instruction-template.md).

Blocked or failed developer results may validly report `commit_created: false` and `commit_hash: null` only when no retained checkpoint commit exists at exit. If the developer has no retained changelog sublog at exit, `changelog_path`, `written_line_start`, `written_line_end`, and `changelog_format_ok` may also be `null`. If cleanup failed and a retained sublog or retained commit still exists at exit, it must return the real retained metadata so the main agent can fail the round. Null developer changelog metadata does not authorize deleting a protected workflow-owned changelog or task-log file.

```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string", "enum": ["completed", "blocked", "failed"] },
    "summary": { "type": "string" },
    "changed_files": { "type": "array", "items": { "type": "string" } },
    "checks": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "status": { "type": "string", "enum": ["passed", "failed", "not-run"] },
          "details": { "type": "string" }
        },
        "required": ["name", "status", "details"],
        "additionalProperties": false
      }
    },
    "commit_created": { "type": "boolean" },
    "commit_hash": { "type": ["string", "null"] },
    "changelog_path": { "type": ["string", "null"] },
    "written_line_start": { "type": ["integer", "null"], "minimum": 1 },
    "written_line_end": { "type": ["integer", "null"], "minimum": 1 },
    "changelog_format_ok": { "type": ["boolean", "null"] },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["status", "summary", "changed_files", "checks", "commit_created", "commit_hash", "changelog_path", "written_line_start", "written_line_end", "changelog_format_ok", "needs_user_input", "user_question"],
  "additionalProperties": false
}
```

## Reviewer

Pair this schema with [reviewer-instruction-template.md](reviewer-instruction-template.md).

```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string", "enum": ["completed", "blocked", "failed"] },
    "summary": { "type": "string" },
    "review_scope": { "type": "string", "enum": ["commit", "changelog", "diff", "full-project"] },
    "findings": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "severity": { "type": "string", "enum": ["critical", "high", "medium", "low"] },
          "title": { "type": "string" },
          "reasoning": { "type": "string" },
          "description": { "type": "string" },
          "location": { "type": "string" },
          "is_regression_of": { "type": ["string", "null"] },
          "suggested_next_step": { "type": "string" }
        },
        "required": ["severity", "title", "reasoning", "description", "location", "is_regression_of", "suggested_next_step"],
        "additionalProperties": false
      }
    },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["status", "summary", "review_scope", "findings", "needs_user_input", "user_question"],
  "additionalProperties": false
}
```
