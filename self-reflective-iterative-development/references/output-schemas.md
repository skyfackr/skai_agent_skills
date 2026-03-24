# Output Schemas

Use these JSON Schema templates as starting points. Extend them when needed, but always give each subagent an explicit schema in the prompt.

## Common Rules

- Keep prompts in English.
- State the role, task scope, read-only or mutating status, relevant git context, and any changelog path or line range.
- Include `needs_user_input` and `user_question` whenever a blocking decision is possible.
- Reviewer findings should explain both the issue and why it is a real problem.
- When reviewer results are archived into the changelog, preserve the concrete review target and every structured reviewer finding field without lossy summarization.
- Do not force placeholder commits or empty changelog entries just to satisfy schema fields. Use `false` and `null` values only when a blocked round truly created no checkpoint commit and wrote no changelog sublog; otherwise return the real side-effect metadata.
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

Blocked or failed fix-triage researcher results may validly report the active `changelog_path` with `written_line_start`, `written_line_end`, and `changelog_format_ok` set to `null` when no researcher sublog was written. If the researcher already wrote a sublog before blocking, it must return the real line range and format result.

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

Blocked or failed developer results may validly report `commit_created: false` and `commit_hash: null` only when no checkpoint commit was actually created. If the developer did not write a changelog sublog, `changelog_path`, `written_line_start`, `written_line_end`, and `changelog_format_ok` may also be `null`. If the developer already wrote a sublog or created a commit before blocking, it must return the real metadata.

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
