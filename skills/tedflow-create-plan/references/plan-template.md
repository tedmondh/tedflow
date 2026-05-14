# Implementation Plan Template

Use this template when `tedflow-create-plan` is ready to write the final plan file.

Write plans to `plans/YYYY-MM-DD-description.md`.

```markdown
# [Feature/Task Name] Implementation Plan

## Overview

[Brief description of what will be implemented and why.]

## Current State Analysis

[What exists now, what is missing, and key constraints discovered.]

## Desired End State

[Specific end state and how to verify it.]

### Key Discoveries

- [Finding with file:line reference]
- [Pattern to follow]
- [Constraint to respect]

## What We're NOT Doing

- [Out-of-scope item]

## Implementation Approach

[High-level strategy and rationale.]

## Phase 1: [Descriptive Name]

### Overview

[Meaningful milestone this phase accomplishes.]

### Changes Required

#### 1. [Component/File Group]

**File:** `path/to/file.ext`
**Changes:** [Summary of required changes.]

#### 2. Unit Tests

**File:** `path/to/file.test.ext`
**Tests:** [Behaviors to test.]

### Success Criteria

#### Automated Verification

- [ ] Unit tests pass: `[command]`
- [ ] Linting passes: `[command]`
- [ ] Type checking passes: `[command if applicable]`

#### Manual Verification

- [ ] [Manual test or acceptance criterion]

**Implementation Note:** After completing this phase and automated verification, pause for manual confirmation before proceeding unless the user explicitly asks to run multiple phases.

---

## Testing Strategy

### Integration/E2E Tests

- [Cross-phase scenarios.]

### Manual Testing Steps

1. [Step]
2. [Step]

## Performance Considerations

[If applicable.]

## Migration Notes

[If applicable.]

## References

- [Relevant source, plan, research note, or file:line reference]
```
