# Implementation Plan Template

Read this reference only when `tedflow-create-plan` is ready to write the final plan to `plans/YYYY-MM-DD-description.md`.

## Output Rules

- Default to the lean structure below and expand only when added structure reduces implementation risk.
- Choose phase count by meaningful implementation milestones, not document length.
- Keep research evidence selective. Cite the files and lines that change implementation decisions.
- Put only concrete edits in `Changes`; put observations in `Context`, acceptance criteria, or verification.
- Use literal non-interactive commands in `Automated Verification`. Choose commands that prove the acceptance criteria or likely failure mode.
- Make absence checks unambiguous, for example `! rg -n "forbidden" path`, or express the absence as an acceptance criterion.
- Use imperative, implementation-ready bullets. Include code only when the exact shape is risky or non-obvious.
- Preserve required evidence, verification, trust-boundary handling, security, privacy, audit behavior, accessibility, data-loss protection, and explicit user requirements.
- For skill-package changes, add artifacts only when they support repeatable use. State when each new reference should be read.
- When changing plan structure, checkbox semantics, or manual gates, include compatibility criteria for affected implementation, validation, and finalization workflows.

Before saving, confirm that changes are concrete, acceptance criteria are measurable, commands are runnable, and every included section helps the implementer.

## No-Implementation Recommendation

Use this shape when research shows that implementation is unnecessary:

```markdown
# [Task Name] Recommendation

## Overview

[Why no code change is needed.]

## Evidence

- `[file:line]` - [Existing behavior or capability that satisfies the request.]

## Recommendation

[What to do instead, if anything, and what new information would reopen implementation.]

## Acceptance Criteria

- [ ] [Observable condition proving implementation is unnecessary.]
```

## Implementation Plan

```markdown
# [Feature or Task Name] Implementation Plan

## Overview

[What will change, why, and how success will be visible.]

## Context

- [Current behavior, pattern, or constraint with file:line evidence.]
- [Material dependency, edge case, or assumption.]

## Phase 1: [Meaningful Milestone]

### Changes

- `path/to/file.ext` - [Concrete change.]
- `path/to/file.test.ext` - [Test behavior to add or update.]

### Acceptance Criteria

- [ ] [Observable behavior or implementation outcome.]
- [ ] [Material edge case or compatibility requirement.]

### Automated Verification

- [ ] `[command]`

### Manual Verification

- [ ] [Human verification step.]
```

Repeat the phase block for additional milestones. When automated checks fully cover a phase, write `None required.` under `Manual Verification` without a checkbox.

Add an implementation note only for a non-obvious pause, sequence, or handoff.

## Optional Sections

Add only sections that materially affect implementation:

- `## Implementation Approach` for non-obvious architecture or tradeoffs.
- `## What We're NOT Doing` when exclusions prevent likely scope creep.
- `## Risks and Mitigations` for meaningful failure or regression risk.
- `## Rollout or Migration` for migrations, backfills, flags, deployment order, or compatibility windows.
- `## Testing Strategy` for cross-phase integration or E2E coverage.
- `## References` for external sources not already cited.
