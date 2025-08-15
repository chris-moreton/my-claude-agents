# My Claude Agents

A personal collection of custom AI agents and commands for Claude Code to enhance development workflows.

## Overview

This repository contains specialized AI subagents that extend Claude Code's capabilities. Each agent is designed for specific tasks and can be triggered via custom slash commands.

## What Are Claude Code Agents?

Claude Code agents are specialized instruction sets that can:
- Run as separate AI instances with focused capabilities
- Be triggered by custom slash commands (e.g., `/test-runner`, `/code-reviewer`)
- Have access to specific tools (file editing, bash commands, etc.)
- Maintain their own personality and approach to problem-solving

## Project Structure

```
my-claude-agents/
├── agents/           # Subagent definitions (personalities & instructions)
├── commands/         # Slash command triggers for agents
├── settings/         # Configuration files for different setups
├── CLAUDE.md        # Context file for Claude Code sessions
└── README.md        # This file
```

## How It Works

1. **Agents** (`agents/` directory): Markdown files containing specialized instructions and personalities for AI subagents
2. **Commands** (`commands/` directory): Slash command definitions that trigger agents or provide quick workflows
3. **Integration**: Copy to `~/.claude/` to make available in Claude Code

## Setup Instructions

### Quick Setup

```bash
# Clone this repository
git clone git@github.com:chris-moreton/my-claude-agents.git

# Option 1: Symlink (recommended for development)
ln -s $(pwd)/my-claude-agents ~/.claude

# Option 2: Copy files
cp -r my-claude-agents/* ~/.claude/
```

### Creating Your Own Agent

1. Create an agent definition in `agents/your-agent.md`:
```yaml
---
name: your-agent
description: What your agent does
tools: Read, Write, Edit, Bash, Grep
---

Your agent's instructions here...
```

2. Create a command in `commands/your-command.md`:
```yaml
---
description: Trigger description
argument-hint: [what to provide]
---

Command instructions...
```

3. Use in Claude Code: `/your-command [arguments]`

## Available Agents

Currently building a collection of agents for common development tasks:
- Test automation
- Code review
- Documentation generation
- Refactoring assistance
- API development
- Database migrations

## Development Status

This is an active project where we're experimenting with different agent personalities and capabilities to find the most effective workflows.

## Contributing

Feel free to fork and create your own agents! The goal is to build a library of reusable, specialized AI assistants that make development more efficient.

## License

MIT