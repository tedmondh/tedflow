---
name: tedflow-validate-plan
description: Validate a coding-plan implementation by comparing the plan with current code, git evidence, tests, acceptance criteria, and residual risk. Use when the user asks to validate, verify, or audit completed plan work. Do not modify implementation or archive the plan unless the request explicitly includes that action.
---

# Validate Plan

## Scope

- Inspect the implementation, run relevant non-destructive checks, and report an evidence-backed verdict.
- Do not edit code, update plan checkboxes, or finalize the plan unless the user explicitly requested that additional action.

## Prepare

1. Resolve the plan path from the request or recent conversation context. Ask only when no likely plan is clear or multiple plans match.
2. Read the plan completely and read applicable project guidance.
3. Gather current evidence from conversation context, git status and diffs, relevant commits, changed files, and tests.

## Validate

Treat plan checkboxes as navigation hints, not proof. For each phase:

1. Identify the planned behavior, files, acceptance criteria, automated checks, and manual checks.
2. Verify the actual code and tests implement the required behavior.
3. Run every relevant automated command in the plan. When a command is missing, stale, or unnecessarily broad, run the narrowest useful substitute and report it.
4. Treat `None required.` as no manual gate and list only human checks that remain unconfirmed.
5. Look for correctness issues, regressions, material deviations, missing coverage, fragile error handling, and maintainability problems that matter to the requested scope.

Be skeptical but proportional. Expand the investigation only when evidence suggests a material problem.

## Report

Lead with one verdict:

- `Finalize` when implementation matches the plan, relevant automated checks pass or have explained irrelevant failures, and manual checks are confirmed, explicitly accepted as pending, or unnecessary.
- `Manual verification needed` when code and automated checks pass but required human checks remain unconfirmed.
- `Fix issues first` when required behavior is missing, the implementation materially deviates, correctness issues remain, or relevant checks fail.

Then include only the sections needed to prove the verdict:

- `Evidence`: phase outcomes with file:line references and command results.
- `Findings`: severity, issue, impact, and a specific fix.
- `Manual Verification`: unchecked human steps only.
- `Notes`: accepted deviations, substituted commands, irrelevant failures, or residual risks.

Omit empty sections. When no blocking issue exists, say so in the verdict instead of adding an empty findings section.

## Handoff

- If the user asked only for validation, recommend the next action without editing or finalizing.
- If the user explicitly asked to validate and finalize, use `tedflow-finalize-plan` only after the `Finalize` criteria are met.
- If the user explicitly asked to validate and fix, make only the requested fixes and rerun the affected validation before recommending finalization.
- Do not finalize while required human verification remains unconfirmed unless the user explicitly accepts it as pending.
