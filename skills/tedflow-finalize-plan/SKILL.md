---
name: tedflow-finalize-plan
description: Archive a completed coding plan as a concise historical record of shipped work, key files, decisions, verification evidence, and unresolved follow-ups. Use only when the user asks to finalize, archive, or mark a plan complete after implementation. Do not use merely because validation passed.
---

# Finalize Plan

## Scope

- Edit only the plan being archived. Do not change implementation code.
- Inspect current code, git evidence, and test results as needed to establish completion.
- Do not mark the plan complete when required implementation or verification evidence is missing. Report the missing evidence instead.

## Confirm Completion

1. Resolve the plan path from the request or recent conversation context. Ask only when no likely plan is clear or multiple plans match.
2. Read the plan completely and review available validation evidence, git changes, relevant files, and conversation context.
3. If completion is uncertain, apply the `tedflow-validate-plan` workflow read-only before editing the plan.
4. Continue only when implementation is complete, relevant automated checks pass or have explained irrelevant failures, and manual checks are confirmed, explicitly accepted as pending, or unnecessary.

## Archive the Plan

1. Add or update this block after YAML frontmatter, using the current date:

```markdown
> **Status:** Completed
> **Completed:** YYYY-MM-DD
> **Summary:** [One sentence describing the shipped outcome]
```

2. Condense each phase to shipped behavior and verification status.
3. Remove placeholders, implementation scaffolding, code examples, and step-by-step instructions now represented in the code.
4. Preserve only evidence future maintainers may need:
   - Phase names and concise shipped-work summaries.
   - Created or modified file paths.
   - Material decisions, rationale, gotchas, and maintenance notes.
   - Completed acceptance criteria and automated commands with results.
   - Human verification only when confirmed; otherwise record it as accepted pending.
   - Real unresolved follow-ups.
5. Add or update this summary, omitting empty optional sections:

```markdown
---

## Implementation Summary

### What Was Built

- [Component or behavior]: [concise shipped outcome]

### Key Files

- `path/to/file.ext` - [purpose]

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
