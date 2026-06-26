# Implementation Plan Template

Use this template when `tedflow-create-plan` is ready to write the final plan file.

Write plans to `plans/YYYY-MM-DD-description.md`.

## Right-Sizing Rules

- Default to the lean template. Expand only when extra structure prevents implementation risk.
- Delete sections that do not add concrete implementation value.
- Keep research evidence compact: cite the most important file paths and file:line references, not every file inspected.
- For Small plans, use one or two context bullets unless a third bullet changes implementation.
- In `Changes`, list only concrete edits. Put inspection-only work in `Context`, `Acceptance Criteria`, or `Automated Verification`.
- In `Automated Verification`, list literal commands the implementer can run. Do not use labels such as "frontmatter sanity check" without the command.
- Commands should prove the acceptance criteria or likely failure mode. Avoid broad searches that can pass because of unrelated existing text.
- For absence checks, use commands whose success condition matches the desired absence, such as `! rg -n "forbidden" path`, or keep the absence requirement in acceptance criteria instead.
- Write imperative, implementation-ready bullets. Avoid long rationale unless it changes how the work should be done.
- Do not include code blocks unless the exact code shape is important.
- Minimality may shrink implementation, but it must not remove required evidence, verification, trust-boundary validation, audit/security/privacy handling, accessibility checks, data-loss handling, or explicit user requirements.
- For skill-package plans, avoid new artifacts unless they support repeatable skill use. Put temporary evaluation outputs in `plans/` only when the user asked for plan/evaluation artifacts.
- When adding a reference file, include the routing rule: when the skill should read it and when normal runs should ignore it.
- For plan-shape, checkbox, or manual-verification changes, include acceptance criteria that downstream implement/validate/finalize workflows still work.

## Plan Sizes

- **Small:** one narrow change, usually one phase, about 20-60 lines.
- **Medium:** related changes across a few files or layers, two to three phases, about 60-120 lines.
- **Large:** cross-cutting work, migrations, risky behavior changes, or unclear rollout, three to five phases.

Use Large only when the plan needs rollout, migration, compatibility, security, performance, or multi-system coordination details.

Before saving the plan, internally verify that the chosen size matches the task, changes are concrete, acceptance criteria are measurable, automated verification uses runnable commands, and optional sections with no value were omitted. Do not include this self-check in the plan.

## No-Op Recommendation Template

Use this instead of phases when research shows no implementation is needed:

```markdown
# [Task Name] Recommendation

## Overview

[One or two sentences explaining why no code change is needed.]

## Evidence

- `[file:line]` - [Existing behavior, helper, native feature, or documentation that already satisfies the request.]

## Recommendation

[Do not implement / reuse existing behavior / mark speculative work out of scope.]

## Acceptance Criteria

- [ ] [Condition proving no implementation is needed.]
- [ ] [Information that would justify reopening the plan.]
```

## Lean Template

```markdown
# [Feature/Task Name] Implementation Plan

## Overview

[One to three sentences describing what will change, why, and how success will be visible.]

## Context

- [Current behavior, pattern to follow, or constraint with file:line reference]
- [Important dependency, edge case, or assumption]

## Phase 1: [Descriptive Name]

### Changes

- `path/to/file.ext` - [Specific change to make.]
- `path/to/file.test.ext` - [Test behavior to add or update.]

### Acceptance Criteria

- [ ] [Observable behavior or implementation outcome.]
- [ ] [Important edge case or compatibility requirement.]

### Automated Verification

- [ ] `[command]`

### Manual Verification

- [ ] [Manual check.]

If automated checks fully cover the change, write `None required.` without a checkbox.

Add an implementation note only when the phase needs a pause, sequencing constraint, or non-obvious handoff. Omit it when manual verification is `None required.`
```

## Optional Sections

Add these only when they materially affect implementation:

- `## Implementation Approach` - for non-obvious architecture, sequencing, or tradeoffs.
- `## What We're NOT Doing` - for explicit out-of-scope items when scope creep is likely.
- `## Risks and Mitigations` - for risky migrations, security-sensitive changes, or user-facing regressions.
- `## Rollout or Migration` - for data migrations, backfills, feature flags, deployment order, or compatibility windows.
- `## Testing Strategy` - for cross-phase integration or E2E coverage that does not fit inside phase verification.
- `## References` - for external tickets, prior plans, docs, or source files not already cited in context.

Use optional sections when the task involves migrations, dependency upgrades, trust-boundary validation, audit/security/privacy handling, accessibility risk, data-loss handling, performance targets, feature flags, user-facing compatibility, manual visual checks, or changes to workflow contracts between skills.

## Multi-Phase Pattern

For Medium and Large plans, repeat the phase block for each meaningful milestone:

```markdown
## Phase N: [Descriptive Name]

### Changes

- `path/to/file.ext` - [Specific change to make.]

### Acceptance Criteria

- [ ] [Observable behavior or implementation outcome.]

### Automated Verification

- [ ] `[command]`

### Manual Verification

- [ ] [Manual check.]

If automated checks fully cover the phase, write `None required.` without a checkbox.
```
