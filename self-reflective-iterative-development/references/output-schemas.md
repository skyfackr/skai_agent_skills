# Output Schemas

Use these JSON Schema templates as starting points. Extend them when needed, but always give each subagent an explicit schema in the prompt.

Unless a rule explicitly distinguishes file names, generic references below to the workflow `changelog` mean the selected workflow-owned changelog or task-log path for the active run.

## Common Rules

- Keep prompts in English.
- State the role, task scope, read-only or mutating status, relevant git context, and any changelog path or line range.
- Include `needs_user_input` and `user_question` whenever a blocking decision is possible.
- Reviewer findings should explain both the issue and why it is a real problem.
- For fix-triage prompts, `{{REVIEWER_FINDINGS_JSON}}` must match the exact input contract defined below. Reviewer sublogs remain the raw archival record and are not the same artifact as the triage issue list.
- When a validated aggregated reviewer issue map sublog exists in the changelog, `{{REVIEWER_FINDINGS_JSON}}` must be its transient structural mirror under the changelog serialization rules in [changelog-format.md](changelog-format.md): same aggregated-issue order, same per-issue source order, and the same logical fields and field values after applying the documented label mapping. If the two disagree, repair the handoff before continuing the repair loop.
- When reviewer results are archived into the changelog, preserve the concrete review target and every structured reviewer finding field without lossy summarization.
- In ordering rules in this file, `ascending raw string order` means ordinal comparison of the exact decoded string values with no locale-specific normalization, case folding, whitespace folding, punctuation stripping, or natural-number collation.
- For duplicate-normalization of reviewer finding strings, trim only leading and trailing ASCII space, tab, carriage return, and line feed; collapse each internal maximal run of those same characters to a single ASCII space; then lowercase ASCII `A-Z` only. Do not apply locale-aware or Unicode-specific case folding or any other normalization.
- Apply machine-checkable semantic invariants in addition to JSON Schema validation when a contract states them explicitly. In particular, every `reviewer_sublog_range` string must also satisfy the semantic rule `end >= start` after parsing the canonical `<start>-<end>` form, and every retained changelog line range with both `written_line_start` and `written_line_end` non-null must satisfy `written_line_end >= written_line_start` and must cover the full retained sublog from wrapper start through wrapper end.
- Do not force placeholder commits or empty changelog entries just to satisfy schema fields. These metadata fields describe retained-at-exit state. Use `false` and `null` values only when the retained-at-exit state truly has no retained checkpoint commit or no retained changelog sublog. That can happen in blocked, failed, or `needs_user_input = true` rounds, and for changelog metadata it can also happen in completed rounds only when that subagent role's completed-path contract does not retain its own changelog sublog, such as a read-only reviewer run. Completed mutating rounds that require a retained sublog must report the real retained metadata instead of null placeholders. If cleanup failed and retained side effects still exist at exit, return the real retained metadata. Protected workflow-owned changelog or task-log file existence is main-agent state and must still be preserved even when line metadata is `null`.
- Treat non-JSON output as failure unless the subagent explicitly reports an irrecoverable error.
- When a mutating subagent uses that irrecoverable plain-text escape hatch, missing structured metadata is not evidence of a clean exit. The main agent must independently reconstruct the machine-checkable exit state from repo and changelog inspection, including `HEAD`, retained commits, retained sublogs, protected workflow-owned path existence, dirty-path signals, and sanctioned retained-content drift. If that reconstruction cannot prove the non-completed-round safety conditions, treat the round as a workflow failure rather than a normal stop.

## Read-Only Researcher

Pair this schema with [researcher-instruction-template.md](researcher-instruction-template.md) using the read-only planning variant.
The main agent must validate the read-only planning baseline after every read-only researcher result, including `blocked`, `failed`, and `needs_user_input = true`: `HEAD` must remain unchanged, no new dirty path may appear, every protected workflow-owned changelog or task-log path must still exist, and any sanctioned retained content fingerprint must still match the pre-launch baseline. This schema does not authorize retained repo mutations or retained side-effect metadata.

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
  "additionalProperties": false,
  "allOf": [
    {
      "if": {
        "properties": {
          "needs_user_input": { "const": true }
        },
        "required": ["needs_user_input"]
      },
      "then": {
        "properties": {
          "status": { "enum": ["blocked", "failed"] },
          "user_question": { "type": "string" }
        }
      }
    }
  ]
}
```

## `REVIEWER_FINDINGS_JSON` Input Contract

Use this exact schema whenever the main agent passes `{{REVIEWER_FINDINGS_JSON}}` into a fix-triage prompt. Do not rename fields, change nesting, or reorder items arbitrarily.

- The top-level array order is canonical. When a validated aggregated reviewer issue map sublog exists, this array order must match the aggregated-issue order in that durable sublog exactly.
- Within each aggregated issue, `source_findings` order is canonical. When a validated aggregated reviewer issue map sublog exists, this array order must match that issue's `source_findings` order in the durable sublog exactly under the aggregated-issue-map serialization rules from [changelog-format.md](changelog-format.md).
- Write every `reviewer_sublog_range` in canonical decimal `<start>-<end>` form with no zero padding and no extra text, and require `end >= start`.
- Merge reviewer findings into one aggregated issue only when they are equivalent duplicates: their `title`, `location`, and `suggested_next_step` match exactly after applying the duplicate-normalization rule above. Do not merge merely related but distinct findings.
- When first building `source_findings` for a new findings round, sort them by parsed `reviewer_sublog_range` start line ascending, then parsed end line ascending, then `finding_number` ascending, then `review_scope`, `review_target`, `title`, `location`, and `suggested_next_step` ascending in raw string order.
- When first building aggregated issues for a new findings round, set each aggregated issue's `canonical_summary` to the exact `title` of its first `source_findings` entry under that source ordering, then sort aggregated issues by their first `source_findings` entry under that source ordering, then by `canonical_summary` ascending in raw string order.
- Assign canonical aggregated `issue_id` values only after that aggregated-issue ordering is fixed. Compute the next available root integer `n` as one plus the maximum root integer already used by any structured `issue_id` or `aggregated_issue_id` field value preserved in validated aggregated reviewer issue map sublogs or completed researcher sublogs within the workflow block. Consume those new `agg-<n>` values in the sorted aggregated-issue order, never backfill gaps, ignore free-text mentions of `agg-*` tokens outside those validated structural fields, and preserve those ids unchanged once the validated aggregated reviewer issue map sublog exists for that findings round.
- Semantic uniqueness invariants also apply to this contract: top-level aggregated `issue_id` values must be unique; within one aggregated issue, `source_findings` must not repeat the same `(reviewer_sublog_range, finding_number)` pair; and across the full top-level array, one source finding must not appear under more than one aggregated issue.
- `additionalProperties` is `false` everywhere in this contract.

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "issue_id": { "type": "string", "pattern": "^agg-[1-9][0-9]*$" },
      "canonical_summary": { "type": "string" },
      "source_findings": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "properties": {
            "reviewer_sublog_range": { "type": "string", "pattern": "^[1-9][0-9]*-[1-9][0-9]*$" },
            "finding_number": { "type": "integer", "minimum": 1 },
            "review_scope": { "type": "string", "enum": ["commit", "changelog", "diff", "full-project"] },
            "review_target": { "type": "string" },
            "title": { "type": "string" },
            "location": { "type": "string" },
            "suggested_next_step": { "type": "string" }
          },
          "required": ["reviewer_sublog_range", "finding_number", "review_scope", "review_target", "title", "location", "suggested_next_step"],
          "additionalProperties": false,
          "allOf": [
            {
              "if": {
                "properties": {
                  "review_scope": { "const": "commit" }
                },
                "required": ["review_scope"]
              },
              "then": {
                "properties": {
                  "review_target": { "type": "string", "pattern": "^[0-9a-fA-F]{40}$" }
                }
              }
            },
            {
              "if": {
                "properties": {
                  "review_scope": { "const": "changelog" }
                },
                "required": ["review_scope"]
              },
              "then": {
                "properties": {
                  "review_target": { "type": "string", "pattern": "^[1-9][0-9]*-[1-9][0-9]*$" }
                }
              }
            },
            {
              "if": {
                "properties": {
                  "review_scope": { "const": "diff" }
                },
                "required": ["review_scope"]
              },
              "then": {
                "properties": {
                  "review_target": { "type": "string", "pattern": "^base=[0-9a-fA-F]{40};head=[0-9a-fA-F]{40}$" }
                }
              }
            },
            {
              "if": {
                "properties": {
                  "review_scope": { "const": "full-project" }
                },
                "required": ["review_scope"]
              },
              "then": {
                "properties": {
                  "review_target": { "type": "string", "pattern": "^scope=full-project;head=[0-9a-fA-F]{40}$" }
                }
              }
            }
          ]
        }
      }
    },
    "required": ["issue_id", "canonical_summary", "source_findings"],
    "additionalProperties": false
  }
}
```

## Fix-Triage Researcher

Pair this schema with [researcher-instruction-template.md](researcher-instruction-template.md) using the fix-triage variant.

The fix-triage prompt must supply `{{REVIEWER_FINDINGS_JSON}}` in the exact `REVIEWER_FINDINGS_JSON` Input Contract defined above. Merge only equivalent duplicate findings. Each aggregated issue must include the canonical stable `issue_id` assigned by the main agent, a `canonical_summary`, and ordered `source_findings` entries so the researcher can trace the aggregate back to the archived reviewer sublogs.

By the time the fix-triage researcher is launched, the changelog must already contain the review archival plan sublog, the reviewer sublogs that satisfy that plan, and the validated aggregated reviewer issue map sublog for the active findings round, and the fix-triage prompt must pass both the exact reviewer-sublog range or ranges and the exact aggregated-issue-map range to the researcher. If that archived reviewer evidence, validated durable map, or either range is missing, treat the handoff as malformed instead of proceeding from transient `{{REVIEWER_FINDINGS_JSON}}` alone. Before triage proceeds, every aggregated `source_finding` entry must also structurally cross-check back to the archived reviewer sublogs for the active findings round: the referenced `reviewer_sublog_range` and `finding_number` must exist, and the archived finding's `review_scope`, `review_target`, `title`, `location`, and `suggested_next_step` must match the durable map and the transient JSON exactly. The researcher should treat those reviewer sublogs plus that validated durable map as the recovery source for canonical aggregated issue ids and source-finding membership if the transient handoff is missing or the workflow resumes before the fix-triage researcher completes. Once a completed researcher sublog exists for that active repair round, use that researcher sublog as the durable recovery source for the exact triage decision content until the next developer checkpoint supersedes it under the researcher-sublog serialization rules from [changelog-format.md](changelog-format.md).

`issue_decisions` must reference those aggregated issues deterministically. Most aggregated issues should produce one decision. If the researcher discovers that one aggregated issue actually contains multiple distinct actionable findings, it may emit multiple child decisions linked to the same `aggregated_issue_id`. True duplicates should stay consolidated. Every `issue_decisions` item must also preserve exact source membership via `source_finding_refs`, which identifies the original reviewer findings that support that decision. If any aggregated issue cannot be classified without user input, do not encode that as a completed per-issue decision value; instead return a top-level blocked or `needs_user_input = true` researcher result. Non-completed fix-triage results may therefore use an empty `issue_decisions` array when triage stopped before any valid retained decision content existed at exit; completed fix-triage results must still return a non-empty `issue_decisions` array.

For completed fix-triage decision content, order `issue_decisions` by the parent `aggregated_issue_id` order in `{{REVIEWER_FINDINGS_JSON}}`, then by parsed child identifier order within that parent: the unsplit parent id sorts first when present, and child ids sort by their parsed positive integer suffix ascending. Within each decision, order `source_finding_refs` by parsed `reviewer_sublog_range` start line ascending, then parsed end line ascending, then `finding_number` ascending. The completed researcher sublog must preserve that same order under the researcher-sublog serialization rules.

When one aggregated issue is split into multiple child decisions, first sort those child decisions by their ordered `source_finding_refs` lists, comparing each list lexicographically by parsed `reviewer_sublog_range` start line, parsed end line, and `finding_number`, with the shorter list first if one list is a strict prefix of the other. Break any remaining ties by `decision` ascending in raw string order, then by `repair_plan` with `null` before any string and strings compared in raw string order, then by `reason` ascending in raw string order. If two child decisions for the same parent would still tie on all of those fields, they are not distinct decisions for this workflow and must be merged instead of receiving separate child ids. Assign child `issue_id` values as `<aggregated_issue_id>.1`, `<aggregated_issue_id>.2`, and so on in that canonical child-decision order with no gaps, and preserve them unchanged once the completed researcher sublog exists for that round.

`issue_id` in the output schema is the decision identifier. When no split is needed, use the aggregated issue's canonical root `issue_id` as both `issue_id` and `aggregated_issue_id`. When a split is needed, keep `aggregated_issue_id` equal to the parent aggregated issue id and assign child `issue_id` values using the canonical `<aggregated_issue_id>.<child>` numbering rule above. In both cases, `source_finding_refs` must name the exact reviewer finding or findings that belong to that decision; split child decisions must not rely only on the shared parent `aggregated_issue_id` for traceability.

For completed fix-triage output, enforce this completeness invariant before accepting the handoff: for each aggregated issue from `{{REVIEWER_FINDINGS_JSON}}`, there must be one or more decisions whose `aggregated_issue_id` equals that parent id; within that parent, every `source_finding_refs` entry must belong to that parent's `source_findings`, no reference may appear in more than one decision, and the union of those refs must equal the parent's full `source_findings` set exactly. The unsplit parent id may appear as `issue_id` only when it is the sole decision for that parent and covers the full parent source set. Otherwise every child `issue_id` must be unique and follow the canonical `<aggregated_issue_id>.<n>` numbering with no duplicates or gaps. Reject completed output that violates this invariant.

Blocked, failed, or `needs_user_input = true` fix-triage researcher results may validly report the active `changelog_path` with `written_line_start`, `written_line_end`, and `changelog_format_ok` all set to `null`, `commit_created: false`, `commit_hash: null`, and `retained_side_effects: null` when no retained researcher sublog, retained commit, sanctioned-workflow-path fingerprint drift, `HEAD` drift, or other cleanup-failure side effect exists at exit. If cleanup failed and a researcher sublog, retained commit, out-of-scope dirty path, drifted sanctioned workflow-owned log path, missing protected workflow-owned log path, or `HEAD` drift still exists at exit, it must return the real retained metadata so the main agent can fail the round. When `retained_side_effects` is non-null, `head_drifted` is required and must be `true` exactly when `HEAD` moved relative to the accepted pre-launch baseline for that round, otherwise `false`. In retained-side-effect reporting, `out_of_scope_dirty_paths` contains only dirty paths outside the sanctioned workflow-owned log-path set, while `drifted_sanctioned_workflow_paths` contains only sanctioned workflow-owned log paths whose dirty-state signal or retained content fingerprint drift exceeded the accepted baseline; do not list the same sanctioned workflow-owned path in both arrays. Line metadata is all-or-nothing: if no retained sublog remains, keep `written_line_start`, `written_line_end`, and `changelog_format_ok` all `null`; if any retained sublog remains, return all three real values together. Null line metadata does not authorize deleting the active workflow-owned changelog or task-log file.

```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string", "enum": ["completed", "blocked", "failed"] },
    "summary": { "type": "string" },
    "issue_decisions": {
      "type": "array",
      "minItems": 0,
      "items": {
        "type": "object",
        "properties": {
          "issue_id": { "type": "string", "pattern": "^agg-[1-9][0-9]*(\\.[1-9][0-9]*)?$" },
          "aggregated_issue_id": { "type": "string", "pattern": "^agg-[1-9][0-9]*$" },
          "source_finding_refs": {
            "type": "array",
            "minItems": 1,
            "uniqueItems": true,
            "items": {
              "type": "object",
              "properties": {
                "reviewer_sublog_range": { "type": "string", "pattern": "^[1-9][0-9]*-[1-9][0-9]*$" },
                "finding_number": { "type": "integer", "minimum": 1 }
              },
              "required": ["reviewer_sublog_range", "finding_number"],
              "additionalProperties": false
            }
          },
          "decision": { "type": "string", "enum": ["fix", "not-a-bug", "accept-risk"] },
          "reason": { "type": "string" },
          "repair_plan": { "type": ["string", "null"] }
        },
        "required": ["issue_id", "aggregated_issue_id", "source_finding_refs", "decision", "reason", "repair_plan"],
        "additionalProperties": false,
        "allOf": [
          {
            "if": {
              "properties": {
                "decision": { "const": "fix" }
              },
              "required": ["decision"]
            },
            "then": {
              "properties": {
                "repair_plan": { "type": "string" }
              }
            }
          },
          {
            "if": {
              "properties": {
                "decision": { "enum": ["not-a-bug", "accept-risk"] }
              },
              "required": ["decision"]
            },
            "then": {
              "properties": {
                "repair_plan": { "const": null }
              }
            }
          }
        ]
      }
    },
    "commit_created": { "type": "boolean" },
    "commit_hash": { "type": ["string", "null"], "pattern": "^[0-9a-fA-F]{40}$" },
    "changelog_path": { "type": "string" },
    "written_line_start": { "type": ["integer", "null"], "minimum": 1 },
    "written_line_end": { "type": ["integer", "null"], "minimum": 1 },
    "changelog_format_ok": { "type": ["boolean", "null"] },
    "retained_side_effects": {
      "type": ["object", "null"],
      "properties": {
        "out_of_scope_dirty_paths": { "type": "array", "items": { "type": "string" } },
        "drifted_sanctioned_workflow_paths": { "type": "array", "items": { "type": "string" } },
        "missing_protected_workflow_paths": { "type": "array", "items": { "type": "string" } },
        "head_drifted": { "type": "boolean" }
      },
      "required": ["out_of_scope_dirty_paths", "drifted_sanctioned_workflow_paths", "missing_protected_workflow_paths", "head_drifted"],
      "additionalProperties": false
    },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["status", "summary", "issue_decisions", "commit_created", "commit_hash", "changelog_path", "written_line_start", "written_line_end", "changelog_format_ok", "retained_side_effects", "needs_user_input", "user_question"],
  "additionalProperties": false,
  "allOf": [
    {
      "if": {
        "properties": {
          "status": { "const": "completed" },
          "needs_user_input": { "const": false }
        },
        "required": ["status", "needs_user_input"]
      },
      "then": {
        "properties": {
          "issue_decisions": { "minItems": 1 },
          "commit_created": { "const": false },
          "commit_hash": { "const": null },
          "changelog_path": { "type": "string" },
          "written_line_start": { "type": "integer", "minimum": 1 },
          "written_line_end": { "type": "integer", "minimum": 1 },
          "changelog_format_ok": { "type": "boolean" },
          "retained_side_effects": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "commit_created": { "const": true }
        },
        "required": ["commit_created"]
      },
      "then": {
        "properties": {
          "commit_hash": { "type": "string", "pattern": "^[0-9a-fA-F]{40}$" },
          "retained_side_effects": { "type": "object" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "commit_created": { "const": false }
        },
        "required": ["commit_created"]
      },
      "then": {
        "properties": {
          "commit_hash": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "status": { "enum": ["blocked", "failed"] },
          "retained_side_effects": { "type": "null" }
        },
        "required": ["status", "retained_side_effects"]
      },
      "then": {
        "properties": {
          "commit_created": { "const": false },
          "commit_hash": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "status": { "enum": ["blocked", "failed"] },
          "written_line_start": { "type": "integer" }
        },
        "required": ["status", "written_line_start"]
      },
      "then": {
        "properties": {
          "retained_side_effects": { "type": "object" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "written_line_start": { "type": "null" }
        },
        "required": ["written_line_start"]
      },
      "then": {
        "properties": {
          "written_line_end": { "const": null },
          "changelog_format_ok": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "written_line_end": { "type": "null" }
        },
        "required": ["written_line_end"]
      },
      "then": {
        "properties": {
          "written_line_start": { "const": null },
          "changelog_format_ok": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "written_line_start": { "type": "integer" }
        },
        "required": ["written_line_start"]
      },
      "then": {
        "properties": {
          "changelog_path": { "type": "string" },
          "written_line_end": { "type": "integer", "minimum": 1 },
          "changelog_format_ok": { "type": "boolean" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "written_line_end": { "type": "integer" }
        },
        "required": ["written_line_end"]
      },
      "then": {
        "properties": {
          "changelog_path": { "type": "string" },
          "written_line_start": { "type": "integer", "minimum": 1 },
          "changelog_format_ok": { "type": "boolean" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "needs_user_input": { "const": true }
        },
        "required": ["needs_user_input"]
      },
      "then": {
        "properties": {
          "status": { "enum": ["blocked", "failed"] },
          "user_question": { "type": "string" }
        }
      }
    }
  ]
}
```

## Developer

Pair this schema with [developer-instruction-template.md](developer-instruction-template.md).

Blocked, failed, or `needs_user_input = true` developer results may validly report `commit_created: false`, `commit_hash: null`, and `retained_side_effects: null` only when no retained checkpoint commit, out-of-scope dirty path, sanctioned-workflow-path fingerprint drift, `HEAD` drift, or missing protected workflow-owned log path exists at exit. Completed developer rounds must return `commit_created: true`, a real `commit_hash`, retained changelog metadata for the completed-round developer sublog that durably records that checkpoint commit hash, and `retained_side_effects: null`. Blocked, failed, or `needs_user_input = true` developer results may use null changelog metadata only when no retained developer sublog exists at exit. If cleanup failed and a retained sublog, retained commit, out-of-scope dirty path, drifted sanctioned workflow-owned log path, missing protected workflow-owned log path, or `HEAD` drift still exists at exit, it must return the real retained metadata so the main agent can fail the round. When `retained_side_effects` is non-null, `head_drifted` is required and must be `true` exactly when `HEAD` moved relative to the accepted pre-launch baseline for that round, otherwise `false`. In retained-side-effect reporting, `out_of_scope_dirty_paths` contains only dirty paths outside the sanctioned workflow-owned log-path set, while `drifted_sanctioned_workflow_paths` contains only sanctioned workflow-owned log paths whose dirty-state signal or retained content fingerprint drift exceeded the accepted baseline; do not list the same sanctioned workflow-owned path in both arrays. Developer changelog metadata is all-or-nothing: if no retained developer sublog remains, keep `changelog_path`, `written_line_start`, `written_line_end`, and `changelog_format_ok` all `null`; if any retained developer sublog remains, return all four real values together. Null developer changelog metadata does not authorize deleting a protected workflow-owned changelog or task-log file.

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
    "commit_hash": { "type": ["string", "null"], "pattern": "^[0-9a-fA-F]{40}$" },
    "changelog_path": { "type": ["string", "null"] },
    "written_line_start": { "type": ["integer", "null"], "minimum": 1 },
    "written_line_end": { "type": ["integer", "null"], "minimum": 1 },
    "changelog_format_ok": { "type": ["boolean", "null"] },
    "retained_side_effects": {
      "type": ["object", "null"],
      "properties": {
        "out_of_scope_dirty_paths": { "type": "array", "items": { "type": "string" } },
        "drifted_sanctioned_workflow_paths": { "type": "array", "items": { "type": "string" } },
        "missing_protected_workflow_paths": { "type": "array", "items": { "type": "string" } },
        "head_drifted": { "type": "boolean" }
      },
      "required": ["out_of_scope_dirty_paths", "drifted_sanctioned_workflow_paths", "missing_protected_workflow_paths", "head_drifted"],
      "additionalProperties": false
    },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["status", "summary", "changed_files", "checks", "commit_created", "commit_hash", "changelog_path", "written_line_start", "written_line_end", "changelog_format_ok", "retained_side_effects", "needs_user_input", "user_question"],
  "additionalProperties": false,
  "allOf": [
    {
      "if": {
        "properties": {
          "status": { "const": "completed" },
          "needs_user_input": { "const": false }
        },
        "required": ["status", "needs_user_input"]
      },
      "then": {
        "properties": {
          "commit_created": { "const": true },
          "commit_hash": { "type": "string" },
          "changelog_path": { "type": "string" },
          "written_line_start": { "type": "integer", "minimum": 1 },
          "written_line_end": { "type": "integer", "minimum": 1 },
          "changelog_format_ok": { "type": "boolean" },
          "retained_side_effects": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "commit_created": { "const": true }
        },
        "required": ["commit_created"]
      },
      "then": {
        "properties": {
          "commit_hash": { "type": "string", "pattern": "^[0-9a-fA-F]{40}$" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "commit_created": { "const": false }
        },
        "required": ["commit_created"]
      },
      "then": {
        "properties": {
          "commit_hash": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "status": { "enum": ["blocked", "failed"] },
          "retained_side_effects": { "type": "null" }
        },
        "required": ["status", "retained_side_effects"]
      },
      "then": {
        "properties": {
          "commit_created": { "const": false },
          "commit_hash": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "status": { "enum": ["blocked", "failed"] },
          "written_line_start": { "type": "integer" }
        },
        "required": ["status", "written_line_start"]
      },
      "then": {
        "properties": {
          "retained_side_effects": { "type": "object" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "written_line_start": { "type": "null" }
        },
        "required": ["written_line_start"]
      },
      "then": {
        "properties": {
          "changelog_path": { "const": null },
          "written_line_end": { "const": null },
          "changelog_format_ok": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "written_line_end": { "type": "null" }
        },
        "required": ["written_line_end"]
      },
      "then": {
        "properties": {
          "changelog_path": { "const": null },
          "written_line_start": { "const": null },
          "changelog_format_ok": { "const": null }
        }
      }
    },
    {
      "if": {
        "properties": {
          "written_line_start": { "type": "integer" }
        },
        "required": ["written_line_start"]
      },
      "then": {
        "properties": {
          "changelog_path": { "type": "string" },
          "written_line_end": { "type": "integer", "minimum": 1 },
          "changelog_format_ok": { "type": "boolean" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "written_line_end": { "type": "integer" }
        },
        "required": ["written_line_end"]
      },
      "then": {
        "properties": {
          "changelog_path": { "type": "string" },
          "written_line_start": { "type": "integer", "minimum": 1 },
          "changelog_format_ok": { "type": "boolean" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "needs_user_input": { "const": true }
        },
        "required": ["needs_user_input"]
      },
      "then": {
        "properties": {
          "status": { "enum": ["blocked", "failed"] },
          "user_question": { "type": "string" }
        }
      }
    }
  ]
}
```

## `KNOWN_PRIOR_FINDINGS_JSON` Reviewer Input Contract

Use this exact schema whenever the main agent passes `{{KNOWN_PRIOR_FINDINGS_JSON}}` into a reviewer prompt. It is the canonical ordered list of previously archived reviewer findings that the reviewer must treat as prior structured context rather than as loose notes.

- The top-level array order is canonical. When it is derived from archived reviewer sublogs, preserve reviewer-sublog order first, then `finding_number` order within each sublog.
- When it is derived from archived reviewer sublogs, use the reviewer-sublog serialization rules from [changelog-format.md](changelog-format.md): the spaced changelog labels `review scope` and `review target` map to the JSON fields `review_scope` and `review_target`, `findings:` is the serialized container for that sublog's finding array, and each `finding N:` wrapper contributes the canonical `finding_number` value `N`.
- Reviewer sublogs are the durable structural source for rebuilding and validating `KNOWN_PRIOR_FINDINGS_JSON` after compaction or pause-resume. `Parse:` and reviewer `summary` lines are envelope metadata and are not part of this JSON contract.
- Unless a higher-priority workflow rule narrows the set further, include every earlier archived reviewer finding in the same workflow block whose review round can be proven to satisfy its immediately preceding review archival plan, and order that prior-findings JSON by workflow-block archival order, then reviewer-sublog order, then `finding_number`.
- Do not seed `KNOWN_PRIOR_FINDINGS_JSON` from abandoned partial reviewer archival that cannot be proven to satisfy the immediately preceding review archival plan for that findings round. In that case rerun the review round on the same durable target instead of reusing the partial archived prefix as prior-findings input.
- Preserve the exact archived `review_scope`, `review_target`, and reviewer finding fields without lossy normalization.
- `reviewer_sublog_range` must satisfy the same canonical `<start>-<end>` form and semantic `end >= start` rule used elsewhere in this file.
- When `is_regression_of` is not `null`, it must equal the canonical prior-finding reference token `<reviewer_sublog_range>#<finding_number>` for one earlier item in the provided `KNOWN_PRIOR_FINDINGS_JSON` array.

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "reviewer_sublog_range": { "type": "string", "pattern": "^[1-9][0-9]*-[1-9][0-9]*$" },
      "finding_number": { "type": "integer", "minimum": 1 },
      "review_scope": { "type": "string", "enum": ["commit", "changelog", "diff", "full-project"] },
      "review_target": { "type": "string" },
      "severity": { "type": "string", "enum": ["critical", "high", "medium", "low"] },
      "title": { "type": "string" },
      "reasoning": { "type": "string" },
      "description": { "type": "string" },
      "location": { "type": "string" },
      "is_regression_of": { "type": ["string", "null"], "pattern": "^[1-9][0-9]*-[1-9][0-9]*#[1-9][0-9]*$" },
      "suggested_next_step": { "type": "string" }
    },
    "required": ["reviewer_sublog_range", "finding_number", "review_scope", "review_target", "severity", "title", "reasoning", "description", "location", "is_regression_of", "suggested_next_step"],
    "additionalProperties": false,
    "allOf": [
      {
        "if": {
          "properties": {
            "review_scope": { "const": "commit" }
          },
          "required": ["review_scope"]
        },
        "then": {
          "properties": {
            "review_target": { "type": "string", "pattern": "^[0-9a-fA-F]{40}$" }
          }
        }
      },
      {
        "if": {
          "properties": {
            "review_scope": { "const": "changelog" }
          },
          "required": ["review_scope"]
        },
        "then": {
          "properties": {
            "review_target": { "type": "string", "pattern": "^[1-9][0-9]*-[1-9][0-9]*$" }
          }
        }
      },
      {
        "if": {
          "properties": {
            "review_scope": { "const": "diff" }
          },
          "required": ["review_scope"]
        },
        "then": {
          "properties": {
            "review_target": { "type": "string", "pattern": "^base=[0-9a-fA-F]{40};head=[0-9a-fA-F]{40}$" }
          }
        }
      },
      {
        "if": {
          "properties": {
            "review_scope": { "const": "full-project" }
          },
          "required": ["review_scope"]
        },
        "then": {
          "properties": {
            "review_target": { "type": "string", "pattern": "^scope=full-project;head=[0-9a-fA-F]{40}$" }
          }
        }
      }
    ]
  }
}
```

## Reviewer

Pair this schema with [reviewer-instruction-template.md](reviewer-instruction-template.md).

The reviewer must echo the exact `review_target` string supplied by the main agent. Do not normalize, abbreviate, or restate it.
When `review_scope` is `commit`, `review_target` must be the exact full checkpoint commit hash string from the relevant completed developer sublog, with no prose prefix such as `commit `.
When `review_scope` is `changelog`, `review_target` must be the exact completed researcher sublog range in canonical `<start>-<end>` form for that follow-up changelog review.
When `review_scope` is `diff`, `review_target` must be the exact durable `base=<40-hex>;head=<40-hex>` string chosen by the main agent for that round, using exact full commit hashes rather than movable refs.
When `review_scope` is `full-project`, `review_target` must be the exact durable `scope=full-project;head=<40-hex>` string chosen by the main agent for that round, using the exact full commit hash of the reviewed snapshot.
When `is_regression_of` is not `null`, it must equal the canonical prior-finding reference token `<reviewer_sublog_range>#<finding_number>` for one earlier finding from `KNOWN_PRIOR_FINDINGS_JSON`.
Reviewer outputs are accepted only if the main agent's post-review validation confirms that `HEAD`, dirty-path signals, any sanctioned retained content fingerprints, and protected workflow-owned changelog or task-log path existence are unchanged from the pre-review baseline. This JSON schema does not authorize retained reviewer-side git-state mutations.
Apply that same post-review validation after every reviewer result, including `blocked`, `failed`, and `needs_user_input = true`, before treating the round as a normal stop or relaying a user question.

```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string", "enum": ["completed", "blocked", "failed"] },
    "summary": { "type": "string" },
    "review_scope": { "type": "string", "enum": ["commit", "changelog", "diff", "full-project"] },
    "review_target": { "type": "string" },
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
          "is_regression_of": { "type": ["string", "null"], "pattern": "^[1-9][0-9]*-[1-9][0-9]*#[1-9][0-9]*$" },
          "suggested_next_step": { "type": "string" }
        },
        "required": ["severity", "title", "reasoning", "description", "location", "is_regression_of", "suggested_next_step"],
        "additionalProperties": false
      }
    },
    "needs_user_input": { "type": "boolean" },
    "user_question": { "type": ["string", "null"] }
  },
  "required": ["status", "summary", "review_scope", "review_target", "findings", "needs_user_input", "user_question"],
  "additionalProperties": false,
  "allOf": [
    {
      "if": {
        "properties": {
          "review_scope": { "const": "commit" }
        },
        "required": ["review_scope"]
      },
      "then": {
        "properties": {
          "review_target": { "type": "string", "pattern": "^[0-9a-fA-F]{40}$" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "review_scope": { "const": "changelog" }
        },
        "required": ["review_scope"]
      },
      "then": {
        "properties": {
          "review_target": { "type": "string", "pattern": "^[1-9][0-9]*-[1-9][0-9]*$" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "review_scope": { "const": "diff" }
        },
        "required": ["review_scope"]
      },
      "then": {
        "properties": {
          "review_target": { "type": "string", "pattern": "^base=[0-9a-fA-F]{40};head=[0-9a-fA-F]{40}$" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "review_scope": { "const": "full-project" }
        },
        "required": ["review_scope"]
      },
      "then": {
        "properties": {
          "review_target": { "type": "string", "pattern": "^scope=full-project;head=[0-9a-fA-F]{40}$" }
        }
      }
    },
    {
      "if": {
        "properties": {
          "needs_user_input": { "const": true }
        },
        "required": ["needs_user_input"]
      },
      "then": {
        "properties": {
          "status": { "enum": ["blocked", "failed"] },
          "user_question": { "type": "string" }
        }
      }
    }
  ]
}
```
