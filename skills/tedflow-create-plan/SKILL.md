---
name: tedflow-create-plan
description: Create concise, developer-readable implementation plans with enough codebase context and verification for another agent to execute. Use to plan a feature, fix, or Linear ticket; not to execute an existing plan.
---

# Create Plan

## Scope

- Inspect the repository and write the plan to `plans/YYYY-MM-DD-description.md`.
- Do not edit implementation code, approve the plan, or continue into implementation.
- Resolve blocking questions before calling the plan ready; state routine assumptions and omit placeholders or empty sections.

## Establish the Task

Use the user's current request and conversation context as the task input.

For a Linear-style ticket ID such as `ADP-123`, fetch the issue through an available integration. If fetching fails, read [references/linear.md](references/linear.md).

Ask only when missing information would materially change scope, architecture, acceptance criteria, or rollout. Continue independent research while awaiting an answer; otherwise proceed under stated assumptions without a confirmation round.

## Research

1. Inspect user-mentioned files and source artifacts, reading enough surrounding context to understand their requirements and constraints.
2. Read applicable project guidance and identify the relevant code, tests, and conventions.
3. Inspect the current implementation, history, shared paths, and callers needed to understand the change. For bug fixes, trace beyond the local symptom before choosing the fix location.
4. Compare the request with the code and identify material assumptions, mismatches, edge cases, scope boundaries, and rollout concerns.

When the user corrects the task framing, treat the correction as current intent and verify it against the code or supplied source material when possible.

## Design the Plan

Minimize the code that must be maintained within the requested scope. Look first for code that can be deleted or consolidated, then reuse existing code, native capabilities, or installed dependencies before adding new code. Plan to remove as much unnecessary code as the evidence supports while delivering every requested behavior. Identify concrete deletion targets and how to verify behavior preservation. Preserve required contracts, safeguards, and meaningful test coverage; fewer lines alone are not success, and unrelated cleanup stays out of scope.

1. Use the fewest meaningful, testable phases. Keep tests with the behavior they cover; separate integration or E2E work only when it spans phases.
2. Size verification to the change and repository requirements. Add permanent tests for meaningful behavior or regression coverage, not to mirror implementation or preserve scratch checks.
3. Separate automated verification from necessary human verification. Make acceptance criteria observable and commands runnable.
4. Give implementation entry points (paths and relevant symbols) and cite file:line evidence only when it explains a non-obvious decision. Add exclusions only when they prevent likely scope creep.
5. For refactors or default changes, require behavior preservation. For skill-package changes, require compatibility with any affected downstream workflows.
6. If research proves that no implementation is needed, write a short evidence-backed recommendation instead of inventing implementation phases.

When ready to write, use [references/plan-template.md](references/plan-template.md). Write for a developer reviewing the change and an agent continuing without this conversation: preserve decisions, constraints, entry points, and observable outcomes; omit the research transcript and routine coding instructions. Before saving, check that each detail guides an edit, constrains a decision, explains a non-obvious choice, or verifies an outcome. Remove repetition and unused detail.

## Complete

Report the plan path and a concise summary of the phases or recommendation for review. Planning is complete when the plan is ready; implementation requires the user's authorization.
