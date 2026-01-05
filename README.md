# Claude Code Custom Agents

Custom specialized agents for [Claude Code](https://claude.ai/code) CLI.

## Installation

```bash
# Clone to your Claude Code agents directory
git clone https://github.com/MartianDominic/claude-agents.git ~/.claude/agents

# Or if you already have agents, clone elsewhere and copy
git clone https://github.com/MartianDominic/claude-agents.git /tmp/claude-agents
cp /tmp/claude-agents/*.md ~/.claude/agents/
```

## Available Agents

| Agent | Description | Auto-triggers |
|-------|-------------|---------------|
| `database-architect` | Schema design, EF Core, migrations, data modeling | Database schema tasks |
| `database-optimizer` | Query optimization, indexing, N+1 resolution, caching | Performance issues |
| `postgres-pro` | PostgreSQL admin, tuning, replication, backups | PostgreSQL work |
| `flutter-expert` | Flutter 3+, widgets, state management, cross-platform | Flutter/Dart development |
| `ui-visual-validator` | Visual testing, accessibility, design system compliance | UI verification |
| `context-manager` | State synchronization, data retrieval, multi-agent state | Shared context needs |
| `multi-agent-coordinator` | Workflow orchestration, parallel execution, fault tolerance | Complex workflows |

## Usage

Agents are automatically selected by Claude Code when relevant tasks are detected (due to `PROACTIVELY` keyword in descriptions).

You can also invoke them explicitly:
```
Use the flutter-expert agent to review my widget architecture
```

Or list available agents:
```
/agents
```

## Agent Structure

Each agent is a Markdown file with YAML frontmatter:

```markdown
---
name: agent-name
description: Description with PROACTIVELY keyword for auto-selection
tools: Read, Write, Edit, Bash, Glob, Grep
model: sonnet  # or opus, haiku, inherit
---

System prompt content here...
```

## Creating New Agents

1. Create a new `.md` file in this directory
2. Add YAML frontmatter with `name`, `description`, `tools`, and optionally `model`
3. Include `PROACTIVELY` in description for auto-selection
4. Write the system prompt body
5. Restart Claude Code

## Configuration Options

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier (lowercase, hyphens) |
| `description` | Yes | When to use (include PROACTIVELY for auto-use) |
| `tools` | No | Comma-separated tools (inherits all if omitted) |
| `model` | No | `sonnet`, `opus`, `haiku`, or `inherit` (default) |

## License

MIT
