# Linear Ticket Handling

Use this reference only when `tedflow-create-plan` receives a Linear-style ticket ID, such as `ADP-123`, and ticket details cannot be fetched automatically or the user asks for Linear setup help.

## Fallback Prompt

If Linear access is unavailable, say:

```markdown
I couldn't fetch the ticket from Linear. This might be because a Linear MCP server, connector, or plugin is not configured for this agent.

Please either paste the ticket title, description, and acceptance criteria here, or configure Linear access and ask me to try again.
```

Then wait for the user's response before researching.

## Claude Code MCP Setup

If the user is in Claude Code and wants MCP setup instructions, provide:

```bash
claude mcp add --transport http linear https://mcp.linear.app/mcp
```

Then tell them to authenticate through Claude Code's MCP flow.

## Codex MCP Setup

If the user is in Codex and wants MCP setup instructions, provide:

```bash
codex mcp add linear --url https://mcp.linear.app/mcp
codex mcp login linear
```

Then tell them to complete the OAuth flow. If their Codex environment provides a Linear connector or plugin, they can use that instead.

## Context to Request

When the ticket details are pasted manually, ask for any missing context that would materially affect planning:

- Relevant files, packages, services, or directories.
- Acceptance criteria not captured in the ticket.
- Technical constraints or rollout requirements.
- Related plans, research notes, incidents, or prior implementations.

Do not proceed to codebase research until the user has provided enough ticket context or confirmed that the ticket details are sufficient.
