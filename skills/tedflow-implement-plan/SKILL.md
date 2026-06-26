---
name: tedflow-implement-plan
description: Implement an approved coding plan phase by phase with automated verification, plan checkbox updates, and manual testing checkpoints. Use when the user asks to implement or execute a plan, resume implementation, or complete the next phase.
---

# Workflow Implement Plan

Use this skill to implement an approved plan from `plans/`.

## Inputs

Treat the user's current request as the input. If it does not include a plan path, ask for one.

Example path:

```text
plans/2026-05-14-feature-name.md
```

## Preparation

1. Read the plan completely.
2. Identify the active phase:
   - Prefer the first phase with unchecked implementation, acceptance, or automated verification items.
   - If phases are not checkbox-driven, infer the first phase whose changes are not reflected in the code.
   - If the plan is already partially complete, verify only enough current code to resume safely.
   - Let current code evidence outrank checkbox state when they conflict.
3. Read all files mentioned in the active phase before editing. Read other plan-referenced files when they affect the active phase.
4. Read project guidance when present: `AGENTS.md`, `CLAUDE.md`, `.claude/CLAUDE.md`, `.cursor/rules`, or equivalent docs.
5. For bug fixes, inspect relevant callers and shared paths before choosing a minimal local fix.
6. Track progress with the agent's native todo/plan mechanism. If none exists, maintain a short visible Markdown checklist.

If the user did not provide a plan path, locate the likely plan from recent context when safe. Ask for the path when multiple plans match or no likely plan is clear.

## Implementation Rules

- Follow the plan's intent while adapting to current code reality.
- Before editing a phase, read the Tedflow `minimality-ladder.md` reference when available and apply it internally.
- Complete one phase at a time unless the user explicitly asks to run multiple phases.
- Keep edits scoped to the phase and the surrounding code required to make it work.
- Use existing project patterns, helpers, tests, and build tools.
- Prefer reuse, deletion, standard library, native platform features, and already-installed dependencies over new code, new dependencies, or new artifacts.
- Minimality alternatives must preserve the plan's explicit requirements and acceptance criteria. If the smaller approach skips, replaces, or materially shrinks an approved phase, ask before proceeding unless that work is explicitly optional.
- Reuse, standard library, native platform, or installed-dependency substitutions require semantic equivalence for the required behavior, not just fewer lines.
- Update unit tests in the same phase as the implementation they cover.
- Treat concise plan bullets as requirements, not as permission to skip codebase research.
- For minor code drift, such as line movement or an obvious path typo, adapt and note the adjustment in your phase summary.
- Avoid hand-editing generated files, dependency lockfiles, plan files, or destructive/deletion targets unless the active phase requires it. When required, keep the edit narrow and verify the generated, dependency, or deletion behavior.
- Preserve unrelated user changes in dirty worktrees.
- Do not mark manual verification items complete unless the user confirms them.

Before finishing a phase, review the diff for unnecessary abstractions, speculative configuration, unused scaffolding, avoidable dependencies, deprecated helper reuse, public API removal, or safety regressions. Remove or fix them unless the plan or user explicitly requires them.

Stop and ask when the plan's intent is ambiguous, the requested behavior conflicts with current architecture, or adapting would change scope materially:

```markdown
Issue in Phase [N]:
Expected: [what the plan says]
Found: [actual situation]
Why this matters: [impact]

How should I proceed?
```

## Verification

After each phase:

1. Run the automated checks listed in that phase.
2. If a listed command is unavailable, stale, too broad for the change, targets a missing file, or is interactive, infer the narrowest non-interactive useful check when the verification intent is clear. Report the substitution.
3. If no commands are listed, infer the narrowest useful lint, typecheck, test, build, or search command from project guidance and acceptance criteria.
4. Fix relevant failures before proceeding. If a failure appears unrelated or pre-existing, report the evidence and ask before treating the phase as blocked.
5. Keep a phase evidence ledger internally: planned item, evidence found, command result, checkbox update.
6. Update implementation, acceptance, and automated verification checkboxes only when current evidence proves them. Treat already checked boxes and checked commands as hints, not proof, when code changed during this run.
7. Leave manual verification checkboxes unchecked until the user confirms them. Treat `None required.` and malformed `- [ ] None required.` as no manual gate.

If manual verification remains, pause with:

```markdown
Phase [N] Complete - Ready for Manual Verification

Automated verification passed:
- [command/result]

Please perform the manual verification steps listed in the plan:
- [manual step]

Let me know when manual testing is complete so I can proceed to Phase [N+1].
```

If there are no manual verification steps, continue to the next requested phase or finish with a concise phase summary. If the user explicitly asked to execute multiple phases consecutively, skip intermediate manual pauses and pause after the last requested phase that still needs manual verification.

If the user confirms manual verification passed, mark the relevant manual checkbox complete and continue from the next incomplete phase. If the user reports manual verification failed, do not continue; capture the failure, fix it if it is in scope, and rerun relevant automated checks.

If the user explicitly accepts manual verification as pending, proceed only when they asked to continue despite the pending gate. Keep the manual checkbox unchecked and mention it in the final summary.

When reporting verification, make inverse commands clear. For example, `! rg "forbidden" path` passes because the forbidden text was not found.

## Resuming

If the plan already has checked items, trust them unless something looks inconsistent. Continue from the first unchecked item or first unimplemented phase, and preserve the end goal over mechanical checkbox completion.
