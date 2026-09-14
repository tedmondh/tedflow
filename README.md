# Tedflow

Portable planning, implementation, validation, and finalization workflows for coding agents.

Tedflow is distributed as Agent Skills. It works with agents supported by the Vercel `skills` CLI, including Claude Code and Codex.

## Installation

Install the skill package and choose your target agents when prompted:

```bash
npx skills add tedmondh/tedflow
```

Install only one Tedflow skill:

```bash
npx skills add tedmondh/tedflow --skill tedflow-create-plan
```

The `skills` CLI handles agent-specific install locations for project or global installs.

## Skills

### [tedflow-create-plan](skills/tedflow-create-plan/SKILL.md)

Writes developer-readable plans grounded in the codebase, with enough detail for another agent to implement. Plan length follows the complexity of the work, with no word limit. Plans identify opportunities to remove unnecessary code while preserving required behavior and are saved to `plans/YYYY-MM-DD-description.md`.

```text
Use tedflow-create-plan to plan ADP-123.
```

### [tedflow-implement-plan](skills/tedflow-implement-plan/SKILL.md)

Executes the approved plan, or just the requested phase, with behavior-preserving code simplification and verification. Updates progress from evidence and pauses for human checks when needed.

```text
Use tedflow-implement-plan to implement plans/2026-05-14-feature.md.
```

### [tedflow-validate-plan](skills/tedflow-validate-plan/SKILL.md)

Checks the implementation against the plan, reports verification evidence and issues, and looks for additional code that can be removed safely. Reports without editing or finalizing unless explicitly asked.

```text
Use tedflow-validate-plan on plans/2026-05-14-feature.md.
```

### [tedflow-finalize-plan](skills/tedflow-finalize-plan/SKILL.md)

When explicitly requested, condenses a completed plan into a record of delivered behavior, key files, decisions, verification, and unresolved follow-ups. Edits only the plan.

```text
Use tedflow-finalize-plan on plans/2026-05-14-feature.md.
```

## Linear Integration

`tedflow-create-plan` can use Linear ticket IDs such as `ADP-123` when the active agent has a Linear MCP server, connector, plugin, or similar integration available.

If access is unavailable, paste the ticket title, description, and acceptance criteria, or connect a Linear integration through your agent and retry. You can also plan a task directly from a description without Linear.
