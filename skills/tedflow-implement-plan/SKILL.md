---
name: tedflow-implement-plan
description: Implement an approved coding plan phase by phase with scoped code changes, automated verification, evidence-based checkbox updates, and manual testing gates. Use when the user asks to implement or execute a plan, resume implementation, or complete the next phase. Do not use for plan-only or validation-only requests.
---

# Implement Plan

## Scope

- Make the in-scope local edits, run non-destructive checks, and update plan checkboxes proven by current evidence.
- Preserve unrelated user changes and do not materially expand the approved phase.
- Stop before external writes, destructive actions, or a scope-changing adaptation unless the user authorized them.

## Establish the Active Phase

1. Resolve the plan path from the request or recent conversation context. Ask only when no likely plan is clear or multiple plans match.
2. Read the plan completely and read applicable project guidance.
3. Find the first phase not proven complete by the current code. Use checkboxes as navigation hints, not as proof.
4. Read the files and relevant shared paths or callers needed to implement that phase safely.
5. If resuming partial work, inspect only enough surrounding code and evidence to understand the current state without redoing completed work.

## Implement

- Follow the plan's intended outcome while adapting minor path, line, or code drift to current reality.
- Prefer the smallest semantically equivalent change: reuse existing code, use native capabilities or installed dependencies, delete obsolete code, and add new abstraction only when required.
- Keep edits within the active phase and the surrounding code needed to make it work. Keep tests with the implementation they cover.
- Use existing project patterns, helpers, tests, and build tools. Treat concise plan bullets as requirements, not as substitutes for codebase research.
- Edit generated files, lockfiles, or deletion targets only when the phase requires it, and verify the resulting behavior.
- Ask before proceeding when the plan is materially ambiguous, conflicts with current architecture, or requires a scope-changing adaptation. Report the expected behavior, actual situation, impact, and decision needed.
- Before finishing, review the diff for unnecessary abstraction, scaffolding, dependencies, public API changes, or safety regressions and remove anything not required.
- Never mark human verification complete without user confirmation.

Complete one phase at a time unless the user's request clearly covers multiple phases.

## Verify and Record Evidence

After each phase:

1. Run its listed automated commands. When a command is unavailable, stale, interactive, or broader than needed, run the narrowest non-interactive check that proves the same intent and report the substitution.
2. If no command is listed, infer the narrowest useful test, lint, typecheck, build, or search check from project guidance and acceptance criteria.
3. Fix relevant in-scope failures. Document unrelated failures with evidence and leave them unchanged unless they prevent proving the phase.
4. Update implementation, acceptance, and automated-verification checkboxes only when current code or command results prove them. Recheck affected items when code changed during the current run.
5. Leave manual-verification checkboxes unchecked. Treat `None required.` and malformed `- [ ] None required.` as no manual gate.

If human verification remains, pause with the completed phase, passed commands, exact manual steps, and the next phase. When several requested phases have independent manual checks, they may be batched at the requested stopping point; pause earlier when a later phase depends on the manual result.

When the user confirms a manual check, mark it complete and continue. When they explicitly accept it as pending, leave it unchecked and record that status. When it fails, stop, fix the in-scope issue, and rerun relevant automated checks.

Finish with a concise summary of changes, verification evidence, plan updates, adaptations, and any pending human checks. Ground every progress or completion claim in code inspection or command results from the current run, and label anything unverified.
