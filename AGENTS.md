# AGENTS.md

This file provides guidance to coding agents working in this repository.

## Overview

Tedflow is an Agent Skills package that provides structured workflows for code exploration, planning, implementation, validation, and finalization.

## Structure

- `skills/` - Portable Agent Skills, each with a required `SKILL.md`.
- `plans/` - Implementation plans created by `tedflow-create-plan`.

## Skills

- `tedflow-create-plan` - Writes developer-readable, implementation-ready plans to `plans/YYYY-MM-DD-description.md`, with detail proportional to the work.
- `tedflow-implement-plan` - Executes the requested phases of an approved plan, removes unnecessary code while preserving required behavior, and verifies results.
- `tedflow-validate-plan` - Checks implementation and verification evidence against the plan and identifies further opportunities to remove code; reports without editing unless asked.
- `tedflow-finalize-plan` - Archives completed plans with completion status, concise summaries, and implementation notes.

## Search Tools

When exploring beyond built-in tools, prefer:

- `fd <pattern>` - Fast filename search.
- `rg "pattern"` - Fast text search.
- `ast-grep --lang <lang> -p '<pattern>'` - AST-aware code search.

For `ast-grep`, `$NAME` matches a single node and `$$$` matches multiple nodes.

## Skill File Format

Each skill lives in a directory whose name matches the `name` field in its `SKILL.md` frontmatter:

```yaml
---
name: workflow-example
description: What this skill does and when to use it.
---
```

When changing a skill or plan format, keep its frontmatter, `agents/openai.yaml`, and affected planning, implementation, validation, and finalization workflows consistent. Keep detailed workflow instructions in the skills rather than duplicating them here.
