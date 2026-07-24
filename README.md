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

### `tedflow-create-plan`

Creates right-sized implementation plans through codebase research, material clarification, phased scope, and verification criteria.

Example:

```text
Use tedflow-create-plan to plan ADP-123.
```

Output:

```text
plans/YYYY-MM-DD-description.md
```

### `tedflow-implement-plan`

Executes an approved plan phase by phase with automated verification and manual testing checkpoints.

Example:

```text
Use tedflow-implement-plan with plans/2026-05-14-feature.md.
```

### `tedflow-validate-plan`

Validates completed work against a plan through concise evidence review of plan phases, changed files, tests, and acceptance criteria. Validation reports a verdict without editing or finalizing unless the request explicitly includes that action.

Example:

```text
Use tedflow-validate-plan on plans/2026-05-14-feature.md.
```

### `tedflow-finalize-plan`

When explicitly requested, archives a completed plan by adding completion status, condensing implementation instructions, and preserving shipped work, decisions, and verification evidence.

Example:

```text
Use tedflow-finalize-plan on plans/2026-05-14-feature.md.
```

## Linear Integration

`tedflow-create-plan` can use Linear ticket IDs such as `ADP-123` when the active agent has a Linear MCP server, connector, plugin, or similar integration available.

If Linear access is unavailable, the skill will ask you to paste the ticket title, description, and acceptance criteria manually.

Configure Linear access through the integration mechanism supported by the active agent environment. If no Linear integration is available, `tedflow-create-plan` asks for the ticket details manually.

## Repository Structure

```text
skills/
  tedflow-create-plan/
    SKILL.md
    agents/openai.yaml
    references/
      linear.md
      minimality-ladder.md
      plan-template.md
  tedflow-implement-plan/
    SKILL.md
    agents/openai.yaml
  tedflow-validate-plan/
    SKILL.md
    agents/openai.yaml
  tedflow-finalize-plan/
    SKILL.md
    agents/openai.yaml
```

The `SKILL.md` files and their referenced resources are the portable Agent Skills content. Each `agents/openai.yaml` file supplies optional OpenAI interface metadata; other Agent Skills clients can ignore it.

## File Conventions

- Plans: `plans/YYYY-MM-DD-description.md`

## Design Philosophy

- Iterative collaboration: work with users, not in isolation.
- Right-sized thoroughness: read relevant context, verify assumptions, cite concrete files, and avoid filler.
- Clear verification: separate automated checks from manual acceptance criteria.
- Adaptability: follow plan intent while adapting to code reality.
- Explicit boundaries: distinguish planning, implementation, validation, and archival authorization.
