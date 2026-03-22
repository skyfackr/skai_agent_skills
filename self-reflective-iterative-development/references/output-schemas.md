# Output Schemas

Use these JSON Schema templates as starting points. Extend them when needed, but always give each subagent an explicit schema in the prompt.

## Common Rules

- Keep prompts in English.
- State the role, task scope, read-only or mutating status, and any changelog path or line range.
- If you plan to request a progress update while a subagent is still running, embed one of the explicit JSON schemas below in that follow-up message. Do not request plain-text or bullet-point heartbeat replies.
- Include `needs_user_input` and `user_question` whenever a blocking decision is possible.
- Treat any response with `needs_user_input: true` as an incomplete result that requires user interaction before that logical slot can complete.
- Treat non-JSON output as failure unless the subagent explicitly reports an irrecoverable error.

## Timeout Follow-Ups

Use one of these explicit schemas when asking an in-flight subagent for progress.

### Heartbeat

Use this for lower-tier models or when you only need a minimal liveness check.

```json
{
  "type": "object",
  "properties": {
    "kind": { "type": "string", "enum": ["heartbeat"] },
    "status": { "type": "string", "enum": ["working", "blocked", "failed"] },
    "summary": { "type": "string" },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["kind", "status", "summary", "needs_user_input", "user_question"],
  "additionalProperties": false
}
```

### Stage Report

Use this when a more detailed progress report is necessary, especially after an extended overrun where the main agent needs proof of forward progress instead of a bare heartbeat.

```json
{
  "type": "object",
  "properties": {
    "kind": { "type": "string", "enum": ["stage-report"] },
    "status": { "type": "string", "enum": ["working", "blocked", "failed"] },
    "summary": { "type": "string" },
    "since_reference": { "type": "string", "enum": ["task-start", "previous-stage-report"] },
    "progress_since_reference": { "type": "array", "items": { "type": "string" } },
    "remaining_work": { "type": "array", "items": { "type": "string" } },
    "forward_progress_evidence": { "type": "array", "items": { "type": "string" } },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["kind", "status", "summary", "since_reference", "progress_since_reference", "remaining_work", "forward_progress_evidence", "needs_user_input", "user_question"],
  "additionalProperties": false
}
```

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
          "decision": { "type": "string", "enum": ["fix", "not-a-bug", "accept-risk", "need-user-input"] },
          "reason": { "type": "string" },
          "repair_plan": { "type": ["string", "null"] }
        },
        "required": ["issue_id", "decision", "reason", "repair_plan"],
        "additionalProperties": false
      }
    },
    "changelog_path": { "type": "string" },
    "written_line_start": { "type": "integer", "minimum": 1 },
    "written_line_end": { "type": "integer", "minimum": 1 },
    "changelog_format_ok": { "type": "boolean" },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["status", "summary", "issue_decisions", "changelog_path", "written_line_start", "written_line_end", "changelog_format_ok", "needs_user_input", "user_question"],
  "additionalProperties": false
}
```

## Developer

Pair this schema with [developer-instruction-template.md](developer-instruction-template.md).

In confirmed no-git mode, return `commit_created: false` and `commit_hash: null`.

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

In confirmed no-git mode, use `review_scope: "diff"` for both cycle-delta and session-delta reviewers supplied by [no-git-mode.md](no-git-mode.md).

The main agent writes reviewer-formatted changelog entries after the full review batch finishes. The reviewer schema does not report changelog line numbers or changelog write status.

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
          "description": { "type": "string" },
          "location": { "type": "string" },
          "is_regression_of": { "type": ["string", "null"] },
          "suggested_next_step": { "type": "string" }
        },
        "required": ["severity", "title", "description", "location", "is_regression_of", "suggested_next_step"],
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
