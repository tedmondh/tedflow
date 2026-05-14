# AGENTS.md

This file provides guidance to coding agents working in this repository.

## Overview

Tedflow is an Agent Skills package that provides structured workflows for code exploration, planning, implementation, validation, and finalization.

## Structure

- `skills/` - Portable Agent Skills, each with a required `SKILL.md`.
- `plans/` - Implementation plans created by `tedflow-create-plan`.

## Skills

- `tedflow-create-plan` - Researches requirements, asks clarifying questions, and writes plans to `plans/YYYY-MM-DD-description.md`.
- `tedflow-implement-plan` - Executes approved plans phase by phase with automated verification.
- `tedflow-validate-plan` - Validates implementation against plan specifications and success criteria.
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
