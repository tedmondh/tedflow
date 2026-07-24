# Minimality Ladder

Read this reference after understanding a planning task that could be over-built. Stop at the first safe option that satisfies the request:

1. Omit speculative work.
2. Reuse an existing helper, pattern, type, component, command, or document.
3. Use the standard library.
4. Use a native language, framework, browser, operating-system, or database feature.
5. Use an already-installed dependency.
6. Delete obsolete code or make a smaller edit.
7. Add the minimum new code that works.

Do not simplify away required validation, error handling, security, privacy, audit behavior, accessibility, data-loss protection, rollback needs, tests, or explicit user requirements.

Reflect the result in the plan by shrinking phases, omitting unnecessary artifacts, identifying exclusions, or recommending no implementation. Do not add a “minimality ladder” section unless the decision materially affects implementation.
