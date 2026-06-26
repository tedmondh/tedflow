---
name: tedflow-validate-plan
description: Validate that a coding plan was correctly implemented through concise evidence review of plan phases, git changes, tests, acceptance criteria, and residual risks. Use when the user asks to validate a plan, verify or audit implementation, or check completed work against acceptance or success criteria.
---

# Workflow Validate Plan

Use this skill to validate implementation against an approved plan.

## Inputs

Treat the user's current request as the input. If it does not include a plan path, locate the likely plan from recent context or ask for it.

## Preparation

1. Determine whether you have implementation context in the current conversation.
2. Read the plan completely.
3. Read project guidance when present: `AGENTS.md`, `CLAUDE.md`, `.claude/CLAUDE.md`, `.cursor/rules`, or equivalent docs.
4. Gather implementation evidence from conversation context, git status, git diff, recent commits, and changed files.
5. Use native subagents only when available and allowed. Otherwise inspect directly with `rg`, `fd`, `ast-grep`, file reads, and git commands.

## Validation Workflow

Validate from evidence, not from plan checkboxes alone. Treat checked boxes as hints until code, tests, or user confirmation prove them.

For each phase:

1. Check the phase completion status in the plan.
2. Identify planned files, behaviors, and acceptance or success criteria.
3. Verify actual code matches the planned behavior.
4. Run every automated verification command listed in the plan.
5. If commands are missing, stale, or too broad for the current change, infer the narrowest useful checks from project guidance and report the substitution.
6. Treat `None required.` manual verification as no pending manual gate.
7. Assess manual verification criteria and list only items requiring human confirmation.
8. Look for edge cases, regressions, missing tests, and maintainability issues.

Be skeptical but practical. Focus on correctness, regressions, missing coverage, and mismatches between plan and implementation.

## Report Rules

- Default to the shortest report that proves the recommendation.
- Lead with the recommendation and blocking issues, if any.
- Include evidence with file:line references for code claims and command results for verification claims.
- Do not include "Matches Plan", "Deviations", or "Potential Issues" sections when they would be empty.
- Combine minor phase summaries when all phases pass cleanly.
- Expand only for failures, accepted deviations, unverified criteria, manual testing needs, or meaningful residual risk.

## Validation Report

Return a concise report shaped like:

```markdown
## Validation Report: [Plan Name]

### Verdict

[Finalize / manual verification needed / fixes required.]

### Evidence

- [status] Phase 1: [Name] - [one-line evidence summary with file:line references]
- [status] `[command]` - [result]

### Findings

- [severity] [Issue, impact, and specific fix.]

### Manual Verification

- [ ] [Only unchecked human verification steps.]

### Notes

- [Accepted deviation, substituted command, or residual risk.]
```

Omit `Findings`, `Manual Verification`, or `Notes` when empty. When there are no findings, say `No blocking issues found.` in the verdict rather than creating an empty section.

## Recommendation Rules

- Recommend `Finalize` only when implementation evidence matches the plan, automated verification passes or failures are explicitly irrelevant, and manual verification is confirmed, accepted as pending, or not required.
- Recommend `Manual verification needed` when code and automated checks pass but human verification remains unconfirmed.
- Recommend `Fix issues first` when there are correctness issues, material plan deviations, missing required implementation, or failing relevant checks.

## Finalization Behavior

If the recommendation is `Finalize`:

1. If `tedflow-finalize-plan` is available, use it with the same plan path.
2. If skill-to-skill invocation is unavailable, follow the finalization workflow inline or ask whether to finalize now.

If manual verification is still required and the user has not confirmed or accepted it as pending, do not finalize yet. Report only the remaining manual testing steps and ask for confirmation.

If validation reveals issues:

- Do not finalize.
- Document failures clearly.
- Suggest specific fixes.
- Tell the user validation can be rerun after fixes.

## Evidence Checklist

Always verify:

- Completed phases are actually implemented.
- Acceptance or success criteria are proven, pending manual verification, or called out as incomplete.
- Automated checks pass or failures are explained.
- Code follows existing patterns.
- No obvious regressions were introduced.
- Error handling is robust enough for the scope.
- Documentation was updated when needed.
- Manual testing needs are clear.

Keep this checklist internal unless an item affects the recommendation.
