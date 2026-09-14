---
name: tedflow-validate-plan
description: Validate a plan's implementation against code, tests, acceptance criteria, and opportunities to remove unnecessary code. Use to verify or audit plan work; edits and finalization require an explicit request.
---

# Validate Plan

## Scope

- Inspect the implementation, run relevant non-destructive checks, and report an evidence-backed verdict.
- Do not edit code, update plan checkboxes, or finalize the plan unless the user explicitly requested that additional action.

## Prepare

1. Resolve the plan from the request or conversation context; ask only if the target is unclear.
2. Read the plan and applicable project guidance.
3. Gather current evidence from conversation context, git status and diffs, relevant commits, changed files, and tests.

## Validate

Treat plan checkboxes as navigation hints, not proof. For each phase:

1. Identify the planned behavior, files, acceptance criteria, automated checks, and manual checks.
2. Verify the actual code and tests implement the required behavior.
3. Run relevant automated checks, reusing results only when they demonstrably apply to the current code and environment. Report substitutions for missing, stale, or unnecessarily broad commands; preserve mandatory repository checks.
4. Treat `None required.` and malformed `- [ ] None required.` as no manual gate and list only human checks that remain unconfirmed.
5. Look for correctness issues, regressions, material deviations, missing coverage, fragile error handling, and maintainability problems that matter to the requested scope.

Review changed code and affected paths for additional code that can be removed while preserving functionality: redundant branches, wrappers, duplicated logic, obsolete helpers, and unnecessary test scaffolding. For each concrete candidate, cite its location, explain why behavior and contracts would survive, and identify supporting evidence or checks still needed. Consider callers and runtime entry points; missing text references alone do not prove code is unused. Preserve required safeguards and meaningful coverage.

Keep this review bounded to the task. Optional simplifications do not block finalization unless they expose a defect or violate an explicit acceptance criterion. Do not invent deletion candidates or edit code during validation alone. Expand investigation or repeat checks only when changes, failures, or unresolved risks justify it.

## Report

Lead with one verdict:

- `Finalize` when implementation matches the plan, relevant automated checks pass or have explained irrelevant failures, and manual checks are confirmed, explicitly accepted as pending, or unnecessary.
- `Manual verification needed` when code and automated checks pass but required human checks remain unconfirmed.
- `Fix issues first` when required behavior is missing, the implementation materially deviates, correctness issues remain, or relevant checks fail.

Then include only the sections needed to prove the verdict:

- `Evidence`: phase outcomes with file:line references and command results.
- `Findings`: severity, issue, impact, and a specific fix.
- `Simplification`: concrete removal opportunities and verification needed, clearly marked as optional when appropriate. If none are supported, briefly state that the reviewed paths yielded none.
- `Manual Verification`: unchecked human steps only.
- `Notes`: accepted deviations, substituted commands, irrelevant failures, or residual risks.

Omit empty sections. When no blocking issue exists, say so in the verdict instead of adding an empty findings section.

## Handoff

- If the user asked only for validation, recommend the next action without editing or finalizing.
- If the user explicitly asked to validate and finalize, use `tedflow-finalize-plan` only after the `Finalize` criteria are met.
- If the user explicitly asked to validate and fix, make only the requested fixes and rerun the affected validation before recommending finalization.
