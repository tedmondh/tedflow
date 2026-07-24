---
name: tedflow-create-plan
description: Create right-sized implementation plans for coding tasks by researching the current codebase, resolving material ambiguity, defining phased changes, and specifying measurable verification. Use when the user asks to create or write a coding plan, plan a feature or fix, break work into phases, or turn a Linear ticket into an implementation plan. Do not use to implement an existing plan.
---

# Create Plan

## Scope

- Inspect the repository and write the plan to `plans/YYYY-MM-DD-description.md`.
- Do not edit implementation code, approve the plan, or continue into implementation.
- Finish with no unresolved questions, placeholders, or empty optional sections.

## Establish the Task

Use the user's current request and conversation context as the task input.

For a Linear-style ticket ID such as `ADP-123` or `ENG-456`:

1. Fetch the issue through an available Linear integration.
2. If fetching succeeds, use the ticket and repository context without requiring confirmation when the task is sufficiently defined.
3. If fetching fails, read `references/linear.md` and follow its fallback guidance.

If the task lacks a usable goal, context, constraints, or completion condition, ask only for the information that would materially affect the plan, then wait. Otherwise proceed without a confirmation round.

## Research

1. Read every user-mentioned file or source artifact completely.
2. Read applicable project guidance and identify the relevant code, tests, and conventions.
3. Inspect the current implementation, history, shared paths, and callers needed to understand the change. For bug fixes, trace beyond the local symptom before choosing the fix location.
4. Compare the request with the code and identify material assumptions, mismatches, edge cases, scope boundaries, and rollout concerns.
5. Ask a clarifying question only when the answer would change scope, architecture, acceptance criteria, or rollout. Otherwise state the assumption in the plan.

When the user corrects the task framing, treat the correction as current intent and verify it against the code or supplied source material when possible.

## Design the Plan

1. After understanding the task, read `references/minimality-ladder.md` and choose the smallest safe approach.
2. Use the fewest meaningful, testable phases. Keep unit tests with the code they cover, and use a separate integration or E2E phase only when it spans earlier work.
3. Separate automated verification from human verification. Make acceptance criteria observable and commands runnable.
4. Include file paths and file:line evidence where known. Add explicit exclusions only when they prevent likely scope creep.
5. For refactors or default changes, require behavior preservation. For skill-package changes, require compatibility with any affected downstream workflows.
6. If research proves that no implementation is needed, write a short evidence-backed recommendation instead of inventing implementation phases.

When ready to write, read `references/plan-template.md`. It owns the plan structure and detailed output rules.

## Complete

After writing the plan:

1. Report the plan path.
2. Summarize the phases or recommendation.
3. Ask the user to review it.
4. Stop without implementing.
