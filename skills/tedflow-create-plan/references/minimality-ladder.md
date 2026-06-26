# Minimality Ladder

Use this reference when planning or implementing code changes that might be over-built.

Apply the ladder after understanding the task and reading the code it touches. For bug fixes, inspect relevant callers and shared paths before choosing where the fix belongs. Stop at the first safe rung that satisfies the requirement:

1. Does this need to exist? If speculative, skip it or mark it out of scope.
2. Does this already exist in the codebase? Reuse the helper, pattern, type, component, command, or document.
3. Does the standard library solve it? Prefer that over custom code.
4. Does the native platform solve it? Prefer browser, OS, database, framework, or language features over new code.
5. Does an already-installed dependency solve it? Use it before adding a new dependency.
6. Can deletion or a smaller edit solve it? Prefer removing obsolete code or narrowing the diff.
7. Only then add the minimum code that works.

Do not simplify away:

- Input validation at trust boundaries.
- Error handling that prevents data loss.
- Security, privacy, audit, or required logging behavior.
- Accessibility basics.
- Real data-loss handling and rollback needs.
- Required tests or verification for non-trivial logic.
- Explicit user requirements.

For planning, reflect the result by shrinking phases, avoiding unnecessary artifacts, adding out-of-scope notes, or recommending no implementation. Do not add a "minimality ladder" section unless the decision materially affects implementation.

For implementation, apply the ladder before editing and again before finishing. The final diff should not add unused abstraction, speculative configuration, unnecessary dependencies, or scaffolding for imagined future work.
