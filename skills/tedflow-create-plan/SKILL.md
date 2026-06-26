---
name: tedflow-create-plan
description: Create right-sized implementation plans for coding tasks through codebase research, clarification questions, phased scope, and verification criteria. Use when the user asks to create or write a plan, plan a feature, break a task into phases, or convert a Linear ticket into a plan.
---

# Workflow Create Plan

Use this skill to create a complete, right-sized implementation plan. Do not implement code changes while using this skill.

## Guardrails

- Write plans only to `plans/YYYY-MM-DD-description.md`.
- Do not write plans to `.context/`, `.claude/`, or agent-private directories.
- Do not auto-approve the plan or continue into implementation.
- Stop after presenting the plan for review.
- The final plan must not contain unresolved open questions.
- The final plan must not contain placeholder text or empty "not applicable" sections.

## Inputs

Treat the user's current request as the input.

If the request includes a Linear-style ticket ID such as `ADP-123` or `ENG-456`:

1. Try to fetch the issue using any available Linear MCP server, connector, plugin, or integration.
2. If fetching succeeds, show the title and description, then ask whether the ticket is sufficient or whether the user wants to add context such as relevant directories, constraints, dependencies, or acceptance criteria.
3. If fetching fails or no Linear integration is available, read `references/linear.md` and follow its fallback/setup guidance.

If there is no useful task input, ask for:

1. The task description.
2. Relevant context, constraints, and requirements.
3. Links or paths to related research, plans, or prior implementations.

After asking for ticket confirmation or missing task input, wait for the user's response before researching.

## Project Guidance

Before planning, read the repo's guidance files when present:

- `AGENTS.md`
- `CLAUDE.md`
- `.claude/CLAUDE.md`
- `.cursor/rules`
- Any equivalent project documentation that describes architecture, tests, build commands, or conventions.

Use the current agent's native guidance first when multiple files overlap.

## Portable Interaction Pattern

For discrete choices, prefer the agent's structured question capability when available. If none exists, ask in chat with numbered options:

```markdown
**Decision Needed: [Header]**
[Question]

1. [Recommended option] - [tradeoff]
2. [Alternative] - [tradeoff]
3. [Alternative] - [tradeoff]

Reply with a number or describe another preference.
```

Use open-ended text questions only when the answer cannot reasonably be expressed as 2-4 choices.

Track progress with the agent's native todo/plan mechanism. If none exists, maintain a short visible Markdown checklist.

## Research Workflow

1. Read all user-mentioned files fully before delegation or synthesis.
2. Review project guidance and identify relevant directories.
3. Research the codebase with `rg`, `fd`, `ast-grep`, file reads, and git commands as appropriate.
4. Use native subagents only when available and allowed. Keep delegated research narrow, read-only, and focused on file:line findings.
5. Verify delegated findings in the main context before using them in the plan.
6. For bug fixes, inspect the shared path and relevant callers before planning a local symptom fix.
7. Cross-check requirements against actual code and identify assumptions, mismatches, edge cases, and scope boundaries.
8. Present the current understanding and ask clarifying questions before writing the plan.

If the user corrects your understanding, verify the correction against code or provided source material before proceeding.

Ask clarifying questions only when the answer would materially change scope, architecture, acceptance criteria, or rollout. For low-risk wording or style choices, state a reasonable assumption in the plan and proceed.

Examples:

- Ask before planning vague requests such as "improve examples", "make it faster", or "make plans better".
- Proceed with an assumption for bounded wording/style tasks when the affected files and desired outcome are clear.
- Ask when the user names a product area, package, or UI surface that cannot be found from the current repo context.

## Planning Rules

- Before finalizing phase shape, read `references/minimality-ladder.md` and apply it internally.
- Default to the shortest plan that would let another coding agent implement safely.
- Choose the plan size before writing:
  - Small: one narrow change, one phase, about 20-60 lines.
  - Medium: related changes across a few files or layers, two to three phases, about 60-120 lines.
  - Large: cross-cutting work, migrations, risky behavior changes, or unclear rollout, three to five phases.
- Use Large only when extra structure reduces implementation risk.
- Omit optional sections unless they contain decisions, constraints, or verification steps the implementer will need.
- Prefer reuse, deletion, standard library, native platform features, and already-installed dependencies over new code, new dependencies, or new artifacts.
- Minimize phases. Each phase should be a meaningful, testable milestone.
- Combine tightly coupled layers into one phase. For example, schema, models, store methods, service logic, API endpoints, and unit tests often belong in one backend phase.
- Put unit tests in the same phase as the code they test.
- Use a separate integration or E2E phase only when it spans multiple earlier phases.
- Separate automated verification from manual verification.
- Include explicit out-of-scope items only when scope creep is likely.
- Include file paths and file:line references where they are known.
- Make acceptance criteria measurable and actionable.
- For refactors or config/default changes, include behavior-preservation or default-behavior acceptance criteria.
- Prefer concise bullets over explanatory paragraphs. Include code examples only when the exact shape is risky or non-obvious.

For skill-package changes:

- Avoid adding examples, references, scripts, or evaluation artifacts unless they directly support repeatable skill use.
- When adding a reference file, state when the skill should read it.
- When changing plan shape, checkbox semantics, or manual verification behavior, include downstream compatibility checks for implement, validate, and finalize workflows.

Before writing the plan, internally check that:

- The chosen size matches the task complexity.
- The minimality ladder did not reveal a smaller safe approach.
- Minimality did not remove required evidence, verification, safety handling, or explicit user requirements.
- `Changes` contains concrete edits, not inspection-only work.
- Acceptance criteria are measurable.
- Automated verification items are literal runnable commands.
- The plan contains no placeholders, filler, or empty optional sections.

Do not include this self-check as a section in the plan.

If the safest result is no code change, write a short recommendation plan instead of forcing phases. Include the evidence, why no implementation is needed, and what new information would change that recommendation.

## Plan Template

When ready to write the final plan, read `references/plan-template.md` and follow that structure.

## Completion

After writing the plan:

1. Tell the user the plan path.
2. Summarize the major phases.
3. Ask them to review the plan.
4. Do not start implementation.
