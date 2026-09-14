---
name: tedflow-finalize-plan
description: Condense a completed coding plan into a historical record of outcomes, decisions, verification, and follow-ups. Use only when asked to finalize, archive, or mark the plan complete.
---

# Finalize Plan

## Scope

- Edit only the plan being archived. Do not change implementation code.
- Inspect current code, git evidence, and test results as needed to establish completion.
- Do not mark the plan complete when required implementation or verification evidence is missing. Report the missing evidence instead.

## Confirm Completion

1. Resolve the plan from the request or conversation context; ask only if the target is unclear.
2. Read the plan and review validation evidence against current code and git changes. Reuse checks that still apply; do not rerun validation solely to archive unchanged work.
3. If completion is uncertain, use `tedflow-validate-plan` when available, or verify the missing criteria read-only before editing the plan.
4. Continue only when implementation is complete, relevant automated checks pass or have explained irrelevant failures, and manual checks are confirmed, explicitly accepted as pending, or unnecessary.

## Archive the Plan

1. Add or update this block after YAML frontmatter, using the current date:

```markdown
> **Status:** Completed
> **Completed:** YYYY-MM-DD
> **Summary:** [One sentence describing the shipped outcome]
```

2. Condense each phase to delivered behavior, including material code removal, and verification status.
3. Remove placeholders, implementation scaffolding, code examples, and step-by-step instructions now represented in the code.
4. Preserve completed acceptance criteria and record human checks as confirmed or explicitly accepted pending. Retain real unresolved follow-ups, including useful removal opportunities from validation, without performing them during archival.
5. Add or update this summary, omitting empty sections and consolidating evidence already retained in phases instead of repeating it:

```markdown
---

## Implementation Summary

### Outcome

- [Component or behavior]: [concise shipped outcome]

### Key Files

- `path/to/file.ext` - [Created, changed, or removed; purpose]

### Decisions and Notes

- [Decision or gotcha]: [brief rationale or maintenance note]

### Verification

- `[command]` - [result]

### Follow-ups

- [Only unresolved work]
```

Keep the archive concise by default. Expand only for migrations, risky decisions, material manual evidence, or unresolved work.

## Complete

Report the finalized plan path, the archived outcome, verification status, and any follow-up that remains. Do not make further code changes.
