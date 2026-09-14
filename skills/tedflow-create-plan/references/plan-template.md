# Implementation Plan Template

Read this reference only when `tedflow-create-plan` is ready to write the final plan to `plans/YYYY-MM-DD-description.md`.

## Output Rules

- Scale detail to the work, with no overall or per-phase word limit. Keep simple changes short; give each phase enough detail to implement its behavior, constraints, dependencies, and verification without this conversation. Shorten by removing repetition and irrelevant material, never by dropping requirements or compressing essential explanations.
- Use plain language, short sentences, and one action or decision per bullet. Explain unfamiliar domain terms. Avoid nested lists, repeated summaries, and descriptions of routine coding mechanics.
- Use one phase when the work is one testable change. Split only for meaningful dependencies or independently verifiable milestones.
- Give each detail one home: intent in `Overview`, shared constraints and non-obvious decisions in optional `Context`, edits in `Changes`, outcomes in `Acceptance Criteria`, and checks in verification. Reference earlier details instead of restating them.
- Keep only the codebase evidence an implementer needs to locate work or understand a decision. Prefer paths and symbols; add line references or external links at the point of use. Omit research logs, file inventories, and rejected alternatives unless their rationale prevents a likely mistake.
- Describe edits precisely enough to preserve the design without prescribing every implementation step. Include code only for an exact contract, algorithm, or syntax that prose would leave ambiguous.
- Use literal non-interactive commands in `Automated Verification`. Choose commands that prove the acceptance criteria or likely failure mode.
- Make absence checks unambiguous, for example `! rg -n "forbidden" path`, or express the absence as an acceptance criterion.
- Include concrete deletion targets and behavior-preservation checks where applicable. Acceptance criteria describe observable results, not a second copy of the edit list; command entries say what they verify when that is not obvious.
- Preserve required evidence, verification, trust-boundary handling, security, privacy, audit behavior, accessibility, data-loss protection, and explicit user requirements.
- For skill-package changes, add artifacts only when they support repeatable use. State when each new reference should be read.
- When changing plan structure, checkbox semantics, or manual gates, include compatibility criteria for affected implementation, validation, and finalization workflows.

Before saving, confirm that another agent can identify the intended behavior, edit locations, constraints, and completion evidence without this conversation. Remove anything that does not help a developer review the approach or an implementer execute it. Do not add a separate handoff checklist to the plan.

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

[Two or three sentences: current problem, intended behavior, and why it matters.]

## Context

- [Only a shared constraint, settled decision, or material assumption needed for implementation; cite its source where useful.]

## Phase 1: [Meaningful Milestone]

### Changes

- `path/to/file.ext` (`symbol`) - [Concrete edit, reuse, or deletion; include non-obvious behavior or constraints.]
- `path/to/file.test.ext` - [Meaningful coverage to add or update, only if needed.]

### Acceptance Criteria

- [ ] [Observable result that demonstrates the change works.]
- [ ] [Material edge case or compatibility requirement.]

### Automated Verification

- [ ] `[command]` — [What it verifies, if not obvious.]

### Manual Verification

- [ ] [Human verification step.]
```

Omit `Context` when there are no shared constraints or decisions to record. Repeat the phase block only for additional milestones. When automated checks fully cover a phase, write `None required.` under `Manual Verification` without a checkbox.

Put phase-specific constraints and sequencing beside the affected change. Include exact contracts, migration order, rollback conditions, or human gates wherever their omission would change the implementation.

## Optional Sections

Prefer a short constraint or rationale beside the relevant change over a separate section. Add `Rollout or Migration` or `Testing Strategy` only when an operational sequence or check spans phases and cannot be expressed clearly there. Assign required actions and checks to the applicable phase or handoff; avoid a second untracked task list. Do not generate an optional section merely because the topic was researched.
