---
name: tedflow-finalize-plan
description: Finalize and archive a completed coding plan into a concise historical record with status, shipped work, key files, decisions, verification evidence, and remaining follow-ups. Use when validation has passed or the user asks to finalize, archive, or mark a plan complete.
---

# Workflow Finalize Plan

Use this skill to turn a completed implementation plan into a concise historical record.

## Inputs

Treat the user's current request as the input. If it does not include a plan path, ask for one.

Before finalizing, make sure the implementation is complete and automated verification has passed. If that is uncertain, use `tedflow-validate-plan` first or ask the user whether to validate.

## Archive Rules

- Preserve evidence, decisions, and gotchas that future maintainers need.
- Remove implementation scaffolding, placeholders, code examples, and step-by-step instructions that are now represented in code.
- Keep the archived plan short by default. Expand only for migrations, risky decisions, manual verification evidence, or unresolved follow-ups.
- Do not mark manual verification complete unless the user explicitly confirmed it.
- Keep file paths and command results concrete enough that someone can audit what shipped later.

## Process

1. Read the plan completely.
2. Review validation evidence, git diff, changed files, and conversation context for what actually shipped.
3. Identify completed phases, implemented files, key decisions, gotchas, verification evidence, and unresolved follow-ups.
4. Add a status block at the top of the plan, after YAML frontmatter if present:

```markdown
> **Status:** Completed
> **Completed:** YYYY-MM-DD
> **Summary:** [One sentence describing what was accomplished]
```

Use the current date for `Completed`.

5. Condense each phase to what changed and whether it was verified.
6. Remove code examples and step-by-step "what to write" guidance now that the code exists.
7. Preserve:
   - Phase names and concise shipped-work summaries.
   - File paths that were created or modified.
   - Key architectural decisions and why they were made.
   - Important gotchas or future maintenance notes.
   - Acceptance or success criteria, marked complete where appropriate.
   - Automated verification commands and results.
   - Manual verification items only when the user explicitly confirmed them.
   - Unresolved follow-ups, only when real work remains.
8. Add or update an implementation summary at the end:

```markdown
---

## Implementation Summary

### What Was Built

- [Component/feature]: [brief description]

### Key Files

- `path/to/file.ext` - [purpose]

### Decisions and Notes

- [Decision]: [brief rationale]

### Verification

- [Tests/checks that passed]

### Follow-ups

- [Only unresolved follow-up items, or omit this section.]
```

Omit `Decisions and Notes` or `Follow-ups` when empty.

## Cleanup Guidance

Before:

```markdown
Create the endpoint with the following code:
[large code example]
```

After:

```markdown
Added the endpoint for [behavior].

**Files:** `path/to/endpoint.ts`
**Notes:** Follows the existing router pattern.
```

## Completion

After updating the plan, report:

```markdown
Plan finalized: [plan path]

Changes made:
- Added completion status with today's date.
- Condensed implementation instructions into shipped-work summaries.
- Preserved shipped files, decisions, and verification evidence.
- Removed obsolete code examples and step-by-step guidance.
```
