---
name: tedflow-implement-plan
description: Execute or resume an approved coding plan with minimal code, verification, and evidence-backed progress updates. Use for implementation of a plan or phase, not planning or validation alone.
---

# Implement Plan

## Scope

- Make the in-scope local edits, run non-destructive checks, and update plan checkboxes proven by current evidence.
- Preserve unrelated user changes and do not materially expand the approved phase.
- Stop before external writes, destructive actions, or a scope-changing adaptation unless the user authorized them.

## Establish the Active Phase

1. Resolve the plan from the request or conversation context; ask only if the target is unclear.
2. Read the plan and applicable project guidance.
3. Find the first phase not proven complete by the current code. Use checkboxes as navigation hints, not as proof.
4. Inspect relevant files and callers; when resuming, establish current state without redoing completed work.

## Use the Plan

- Use `Overview` to establish the intended outcome and `Context` for shared decisions, assumptions, and constraints. Apply phase-local notes to the affected edits.
- Use `Changes` as implementation entry points and `Acceptance Criteria` as required outcomes. Research local mechanics in the code; do not drop behavior because a concise plan omits pseudocode or exact line numbers.
- Use automated verification for evidence and manual verification for human gates. Honor dependencies, exclusions, compatibility requirements, and rollout or testing instructions wherever they appear, including optional sections in older plans. Check cross-phase requirements before declaring the requested scope complete.
- Treat rationale and references as decision context, not additional deliverables. Flag material conflicts with current code; do not silently ignore them or rewrite the plan into a second task list.
- If the artifact recommends no implementation, verify that conclusion against current code and report the result. Do not invent phases or code changes; explain any mismatch that requires a revised plan.

## Implement

- Minimize code maintained in the affected paths: remove as much unnecessary code as evidence supports, consolidate duplication, and reuse existing or native capabilities before adding code. Preserve required behavior, contracts, safeguards, and meaningful test coverage; do not optimize for line count or expand into unrelated cleanup.
- Keep edits within the active phase and the surrounding code needed to make it work. Keep tests with the implementation they cover.
- Use project patterns and targeted edits. Retain new tests when they protect meaningful behavior or satisfy repository requirements; keep scratch checks temporary.
- Before deleting code, inspect callers, runtime entry points, and compatibility obligations, then verify preserved behavior. A lack of text matches alone does not prove code is unused.
- Resolve routine drift yourself. For material ambiguity or scope changes, explain the decision needed and continue independent authorized work while awaiting input.
- Before finishing, review the diff for further safe deletions, unnecessary abstractions, dependencies, or public API changes. Apply in-scope simplifications and rerun affected checks; report unrelated opportunities separately.

Work phase by phase through the requested scope. A request to implement the plan covers all phases; a request for the next phase covers only that phase. Do not ask again for authorization already given.

## Verify and Record Evidence

After each phase:

1. Run required automated checks. For unavailable, stale, interactive, or unnecessarily broad plan commands, use a non-interactive equivalent and report the substitution. Preserve mandatory repository checks.
2. If no command is listed, infer the narrowest useful test, lint, typecheck, build, or search check from project guidance and acceptance criteria.
3. Fix relevant in-scope failures. Document unrelated failures with evidence and leave them unchanged unless they prevent proving the phase.
4. Update checkboxes only when code or command results prove them. Reuse prior results only when they demonstrably apply to the current code and environment; rerun affected checks after changes. Broaden testing only for failures or unresolved risks.
5. Leave unconfirmed human checks unchecked. Treat `None required.` and malformed `- [ ] None required.` as no manual gate.

Batch independent human checks at the requested stopping point; pause earlier only when subsequent work depends on the result or the user requested a checkpoint. Report the completed phase, passed commands, exact manual steps, and remaining work.

Mark human checks complete only after user confirmation. If explicitly accepted as pending, leave them unchecked and record that status. Fix in-scope failures and rerun affected checks.

Finish with a concise summary of changes, deletions, verification, plan updates, and pending human checks. Distinguish checks run now from reused evidence and label anything unverified.
